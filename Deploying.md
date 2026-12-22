The setup is one website, many worlds and one shared Postgres. Each world runs its own ether
node, and the nodes join into one cluster for cross-world social features.

1. **Secrets come from the environment.** Set `RS_DB_PASS`, `RS_PEPPER`, `RS_COOKIE` and
   `RS_ADMIN_SECRET`. The website needs the first two and the staff console only the last.
   Release builds won't start without them. Flags work too, but anyone who can list processes
   can read those. Give the website `RS_TURNSTILE_SITE_KEY` and `RS_TURNSTILE_SECRET` as well,
   or registration has no bot check.

2. **Build ether once.** In `rs-ether/`, run `MIX_ENV=prod mix deps.get` and then
   `MIX_ENV=prod mix release`. Point each world at the result with
   `RS_ETHER_RELEASE=rs-ether/_build/prod/rel/rs_ether`. The world's host doesn't need Elixir
   installed, just a matching OS.

3. **Migrate as a separate step**, before rolling out new binaries: `rs-server migrate` (the
   game's tables, then ether's). Release servers never migrate by themselves. They check the
   schema and keep logins offline until it's current. They're fine with changes from a *newer*
   build, so old worlds keep running during a rollout, as long as each migration is backward
   compatible.

4. **Patch every release you deploy.** The repo's `.keys/classic/private.pem` is public. Copy
   `deploy/web/patch.py` to the server, and in each unpacked release, before starting the world, run
   `python3 /path/to/patch.py` (it needs `openssl`).
    - It writes a new key and patches `public/<rev>/client.js` to match. Run it on the server
      only, and never commit or upload the key.

5. **Name nodes by hosts they can reach.** Give each world `--node-host` (its private IP or
   hostname) and every world the same `--cluster` list, e.g.
   `world10@10.0.0.5,world11@10.0.0.6`.

6. **Keep the cluster private.** Anyone with the cookie who can reach a node can run code on
   it. Firewall EPMD (`4369`) and the distribution ports to the private network. To pin those
   ports, give the world process
   `ERL_AFLAGS="-kernel inet_dist_listen_min 9100 inet_dist_listen_max 9110"`, and the sidecar
   inherits it.

7. **Put TLS on a reverse proxy.** The web client connects back to its page's own host over
   `ws` or `wss`, so terminate TLS for the website and for each world's HTTP port. Behind a
   proxy every connection seems to come from the proxy, so:
    - have the proxy put the player's address in a header (nginx:
      `proxy_set_header X-Real-IP $remote_addr;`),
    - start the world with `--real-ip-header x-real-ip`,
    - and listen only where the proxy can reach it (e.g. `--host 127.0.0.1`).

8. **Run one staff console, privately.**
    - Put `rs-console` on a host that can reach every world's admin API over the private network (on the worlds' own
      host, they can stay on `127.0.0.1`). Give it the same
      `RS_ADMIN_SECRET`, and `RS_ADMIN_DATA` on a disk that persists.
    - List the worlds' private admin URLs in a worlds file passed with `--worlds`. For replays,
      give each world its public `client` address (e.g. `https://w1.example.com`), which the
      console's browser loads `/replay` from.
    - Serve it over HTTPS on the private network only (e.g. `tailscale serve --bg 8150`), and
      start it with `--https true --origin https://<that host>`. Never expose it, or any admin
      API, to the internet.
    - Create the first account with `rs-console user add <name> --role maintainer`, run in the
      console's environment with its `--worlds`. The worlds must be up, since it asks one whether
      the name is game staff.
    - Worlds come back after a console reboot only if their service manager restarts them (systemd `Restart=always`).
    - To post world actions to a Discord channel (reboots, shutdowns, starts, cancelled reboots,
      broadcasts, maintenance, scheduled jobs, kill switches and lockdowns), make a webhook in the
      channel's settings (Integrations, then Webhooks) and give its URL as
      `RS_ADMIN_DISCORD_WEBHOOK`. Each action is one message, however many worlds it covered.
      The URL lets anyone post to the channel, so keep it as secret as `RS_ADMIN_SECRET`.
    - For news, give `rs-web` the same `RS_ADMIN_SECRET` and an admin port the console can reach
      privately (`--admin-host`, `--admin-port`), and point the console at it with
      `RS_ADMIN_WEB_URL`. Give the website a `--media-dir` outside the release folder for news
      images and videos, and let its database login insert, update and delete `news_posts`.

9. **Keep recordings out of routine backups.** Session recordings are big and short-lived, so
   dump with `pg_dump --exclude-table-data=replay_chunks`.

10. **Give the website's database login what it needs.** If the website runs as its own
    restricted database role, `/appeal`, `/recover`, `/recover/request`, `/account` and
    `/messages` (and the console's Messages page, through the admin API) need these grants on
    top of news, hiscores and registration:

    ```sql
    GRANT SELECT (id, display_name, password_hash, muted_until, banned_until, reset_code_hash, reset_code_until) ON players TO rs_web;
    GRANT UPDATE (password_hash, reset_code_hash, reset_code_until) ON players TO rs_web;
    GRANT SELECT, INSERT, UPDATE ON appeals TO rs_web;
    GRANT SELECT, INSERT, UPDATE ON recovery_requests TO rs_web;
    GRANT SELECT (id, moderator_id, target_id, action, hours, reason, created_at) ON moderation_logs TO rs_web;
    GRANT SELECT, INSERT, DELETE ON login_failures TO rs_web;
    GRANT SELECT, INSERT, UPDATE (read_at) ON staff_messages TO rs_web;
    -- the account page (/account)
    GRANT SELECT, DELETE ON players TO rs_web;
    GRANT SELECT ON account_details, login_logs, player_saves, save_history, hiscores, chat_logs, session_logs, wealth_events, snapshots TO rs_web;
    GRANT SELECT (id, player_id, node_id, started_at, ended_at, duration_ms) ON replays TO rs_web;
    GRANT SELECT (node_id) ON moderation_logs TO rs_web;
    GRANT SELECT, DELETE ON friends, ignores TO rs_web;
    -- a player's hiscores ranks (/hiscorepersonal, /index_lite.ws)
    GRANT SELECT ON hiscores_removed TO rs_web;
    ```