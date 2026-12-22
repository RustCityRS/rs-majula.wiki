`rs-web` is the game's website: registration, news, the world list that opens each world's
web client, and the archived pages from 2004 and 2005. It uses the game's database, with the
same `--db-*` flags, `RS_DB_*` variables and defaults.

```bash
docker compose up -d
cargo run -p rs-web   # http://localhost:8000
```

> [!IMPORTANT]
> The website and the game must share one `RS_PEPPER`, or passwords made on the site won't
> work in game.

Like the game server, debug builds set up the database when they start. Release builds only
check it, and `rs-web migrate` applies any changes.

### Settings

| Flag                               | Default                                             | What it does                                                                                                                                                                                                                                                                      |
|------------------------------------|-----------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--port`                           | `8000`                                              | The public port.                                                                                                                                                                                                                                                                  |
| `--root`                           | `rs-web`                                            | Where the templates, `public/` and `worlds.json` are.                                                                                                                                                                                                                             |
| `--public-host`                    | `localhost`                                         | The site's hostname, for links it gives out.                                                                                                                                                                                                                                      |
| `--https`                          | `false`                                             | Set when the site is served over HTTPS.                                                                                                                                                                                                                                           |
| `--real-ip-header`                 | unset                                               | The header a proxy puts the visitor's address in (e.g. `cf-connecting-ip`), so per-address limits see the visitor, not the proxy. Only set it when the proxy is the only way in, or visitors can fake their address. In a list such as `x-forwarded-for`, the last entry is used. |
| `--metrics-host`, `--metrics-port` | `127.0.0.1`, `8160`                                 | Prometheus metrics (requests, response times, registrations), away from the public port. Port `0` turns them off.                                                                                                                                                                 |
| `--admin-host`, `--admin-port`     | `127.0.0.1`, `8190`                                 | The private admin API the staff console uses for news and messages. Port `0` turns it off.                                                                                                                                                                                        |
| `--media-dir`                      | `rs-web/media` in debug builds (`RS_WEB_MEDIA_DIR`) | Where news images and videos go. Release builds without it take no uploads.                                                                                                                                                                                                       |
| `--log-format`                     | `text`                                              | `json` writes JSON lines for journald and Loki. `deploy/grafana/web.alloy` ships those and the metrics.                                                                                                                                                                           |
| `--theme`                          | `auto` (`RS_WEB_THEME`)                             | `auto` gives the site Jagex's 2004 winter look from 7 December to 5 January (snow on the logo and title boxes, snowflakes behind them, holly on every page's frame) and the plain look otherwise. `christmas` or `plain` keeps one look all year.                                 |

### How it works

- **Worlds.** `rs-web/worlds.json` lists the worlds on the world list. Each `address` is that
  world's HTTP port: `8070 + node_id`, so `8080` for world 1.
- **Player counts are live.** Each world writes a heartbeat to the `world_status` table about
  every 10 seconds. A world shows as OFFLINE once its heartbeat is 30 seconds old. World `N`
  is node `N + 9`.
- **Templates** use [minijinja](https://docs.rs/minijinja).
    - `templates/pages/` is served by URL, so `/faq/billing` shows `pages/faq/billing.html`.
    - `templates/views/` is rendered by handlers with data.
    - `templates/layout/` holds the shared pieces.
    - `templates/since_289/` holds the pages that look different from revision 289 on. A 289+
      build looks there first.

  Debug builds pick up template edits without a restart.
- **News** is written in Markdown and stored along with its HTML. Images, GIFs and videos (PNG, JPEG, GIF, WebP, MP4,
  WebM, up to 50 MB, checked by their content) come in through the
  admin API. They're saved in `--media-dir` under their content's hash and served at
  `/news/media/` with a year-long cache. Keep that folder outside the release folder and back
  it up, because it isn't in the database.
- **The Message Centre** (`/messages`) is where players read messages staff send them from the
  console. It's one way: players can't reply, and never see which staff member wrote. The site
  sets no cookies, so after one sign-in each page carries a token in a hidden form field. The
  token lasts 30 minutes from the last click, and a restart signs everyone out.
- **Shutting down.** Ctrl+C or SIGTERM stops new connections and lets open requests finish.

### Keeping bot farms out

- One address can make **3 accounts an hour and 5 a day**, and check **30 usernames a
  minute**. An IPv6 address counts together with the rest of its /64.
- The last step of registration has a
  [Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/) check. It's on when
  `RS_TURNSTILE_SITE_KEY` and `RS_TURNSTILE_SECRET` are set, with the keys from a Turnstile
  widget in the Cloudflare dashboard that lists the site's hostname. The widget stays hidden
  unless Cloudflare wants a click.

To try the check locally, use Cloudflare's test keys:

```bash
RS_TURNSTILE_SITE_KEY=1x00000000000000000000AA RS_TURNSTILE_SECRET=1x0000000000000000000000000000000AA cargo run -p rs-web
```

| Test key                                     | Behaviour                  |
|----------------------------------------------|----------------------------|
| Site key `1x00000000000000000000AA`          | Shows the box, then passes |
| Site key `1x00000000000000000000BB`          | Passes without showing it  |
| Site key `3x00000000000000000000FF`          | Always asks for a click    |
| Secret `2x0000000000000000000000000000000AA` | Fails every check          |
