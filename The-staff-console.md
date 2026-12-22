`rs-console` runs every world from one web page, and works on phones too. It talks to each
world's private admin API, never straight to the database, and only game staff get accounts.

### First-time setup

```bash
cargo world1                                                    # a world, with its admin API on 8280
cargo run -p rs-console -- user add <name> --role maintainer   # asks for a password (12+ characters)
cargo run -p rs-console                                         # http://127.0.0.1:8150
```

`<name>` has to be a player with staff level 1 or higher, and `user add` asks a world to check.
Then open http://127.0.0.1:8150, sign in, and scan the QR code with an authenticator app. From
then on, every sign-in asks for its six-digit code. Debug builds share the secret `rs_admin`
with debug worlds, so there's nothing else to set.

### Roles

Roles follow the game's staff levels. Each one can do everything the one above it can.

| Role         | Level | Can                                                                                                                                                                  |
|--------------|-------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `trial`      | 1     | Kick, and mute for up to 2 days. No bans, lifting sanctions, deciding appeals, bulk dismissing, or sanctioning linked accounts.                                      |
| `moderator`  | 1     | Kick, mute and ban, look players up, read chat logs, free stuck sessions. Can't change anyone's account.                                                             |
| `admin`      | 2     | Reboot, broadcast, maintenance mode, send players home, reset passwords, restore items, roll back saves, change the hiscores and what the economy tracks, post news. |
| `maintainer` | 3     | Manage staff accounts, change players' stats and items, reload scripts, shut down and start worlds.                                                                  |

Nobody can moderate staff at or above their own level, or see the recordings, chat, timeline,
addresses or other logs of staff above them.

Manage accounts on the Staff page, or with
`rs-console user list|add|passwd|role|reset-2fa|disable|enable|remove`. Changing a password,
role or authenticator signs that account out everywhere.

### What it can do

**Worlds**

- Reboot with a countdown (staggered if you like, with a reason players see), cancel a reboot,
  and broadcast.
- **Maintenance mode** closes a world to new logins. Players already on stay, staff can still
  log in, and a restart opens it again.
- Maintainers can **shut a world down** so it stays off, and start it again.
- **Schedule** reboots and broadcasts for later, once or on repeat. If the console was down
  and a job is more than 5 minutes late, it's skipped, and the audit log says so.
- **Controls** are kill switches for trading, the duel arena, dropping, picking up, shops,
  banking, or a script by name. There's also a lockdown for accounts younger than a set age (staff are exempt). They
  stay on until turned off, and come back on any world that restarts.

**Players**

- Look anyone up, then kick, mute or ban. **Sanction templates** pick the length from a ladder,
  e.g. macroing is 2 days, then 2 weeks, then permanent.
- **Timeline:** logins, activity and wealth logs, chat, moderation, abuse reports and sessions,
  newest first.
- **Linked accounts:** every address they logged in from (kept 180 days) and the accounts that
  share one, with a button to ban them all. Moderators see addresses as labels like
  `addr-3f9a1c`. Admins see the real ones, and that's audited.
- **Devices:** each browser or client install they used, numbered D1, D2 and so on, with the
  addresses it was used from.
- **Link flags** warn about things like logins from a banned account's browser, headless
  browsers, or one browser shared by 4 or more accounts. The **ban chain** follows shared
  browsers and addresses up to 3 links out and bans them together.
- **Staff notes** (which can put a player on the watchlist), **progress charts** (XP, wealth
  and when they play) and **chat logs**, public and private, with a live mode. Reading chat is
  audited.

**Player support**

- **Session** shows why someone can't log in, and **Free session** releases a stuck one. It
  never lets go of a player who's online or whose newest save isn't in the database.
- **Send home** (admins) sends a player to Lumbridge or the start of Tutorial Island.
- **Reset password** (admins) gives a one-time code the player uses at `/recover` on the
  website within 3 days. Only its hash is stored.
- **Restore items** and **earlier saves** (admins). Saves are kept at logout, every hour, and
  before every staff change, for 30 days. You can compare, restore or roll back. Both need an
  open case, and a rollback can be undone.

**Moderation center**

- **Cases:** one per player being looked into, worked on by as many staff as needed. A case
  holds its evidence (copied in, so it outlives pruning), comments with images and videos, a
  status and a priority. It shows who else has it open.
- **Triage:** abuse reports and flagged sessions that aren't in a case yet. Open a case, add to
  one, or dismiss.
- **Detections:** the console opens cases by itself for anti-cheat scores of 50 or more,
  possible ban evasion, players reported 3 times in a day, and staff lifting sanctions on
  accounts linked to their own. New ones show up as a toast and a count in the menu and the
  tab title.
- **Appeals:** players appeal a ban or mute on the website (`/appeal`), and each appeal becomes
  a case within 30 seconds (this needs `--web-url`). Whoever gave the sanction can't decide it.
- **Staff activity** (admins): each staff member's actions and response times over 7, 30 or
  90 days, for coaching trial moderators.
- **Conflicts:** cases and notes about a staff member are hidden from them and from staff at or
  below their level. Staff can't look up their own account, and can only comment on accounts
  linked to theirs. Maintainers aren't held to this, but are detected and audited like anyone
  else.

**Replays and Investigate**

- **Replays:** every session is recorded and scored by anti-cheat checks. Watch any of them in
  the game's own client, with the player's mouse, at up to 8x speed, next to a timeline of what
  they did. A session that's still going can be watched live, a few seconds behind. Watching is
  audited. See [Session replays and anti-cheat](#session-replays-and-anti-cheat).
- **Investigate:** a live map of every online player (click one to watch, kick, mute or ban),
  the most flagged players, ban evasion, and likely bot farms grouped by shared addresses,
  sign-up times, names, click rhythm and hours played.

**Economy**

- Worlds log every item that passes between players (trades, stakes, drops, pickups), valued at
  the cache's prices.
- **Circulation** counts coins and tracked rares across every save every 15 minutes and charts
  them. A jump past an item's threshold (5% by default) raises an alert, which is often the
  first sign of a dupe.
- **Who owns**, **item trace** (where a stack came from, up to 6 holders back) and **trade
  graph** (which shows rings and mules).
- **Ring rollback** (admins) rolls a whole dupe ring back to before one moment, in one go.
- **Hiscores:** staff level 2 and up and banned players are never ranked. Admins can hide an
  account or remove some of its entries.

**Maintainer tools**

- **Script reload** recompiles one world's scripts and swaps them in without a restart. Check
  first: if they don't compile, nothing changes. It covers scripts only. Configs, maps and
  interfaces still need a restart.
- **Staff:** add accounts, change roles and passwords, reset 2FA, and sign people out
  everywhere. Each change needs your password and a fresh code. Click a name for their profile:
  sessions, numbers, audit entries, sanctions, cases and sign-ins.
- **Stats and items:** set stats, give or take items, and move players, online or offline. All
  audited.
- **News** (admins too): the website's news in Markdown, with images and videos, through its
  admin API (`--web-url`, `RS_ADMIN_WEB_URL`).

**Getting around:** Ctrl+K (or `/`) searches players, cases, recordings, audit entries, pages
and actions. Pins, saved filters, CSV export (audited) and your time zone follow your account.

### How it works

- **The admin API.** Each world serves one on `8270 + node_id` (`--admin-port`). Requests are
  signed with `RS_ADMIN_SECRET`, which the console and every world share. Mutes and bans go
  through a world exactly like `::mute` and `::ban`. Any online world answers lookups from the
  game database.
- **`rs-console/worlds.json`** lists the worlds and their private admin API `url`s. Unlike
  `rs-web/worlds.json`, it isn't public. A world's `client` is its public web address, which
  replays need, and its `unit` is its systemd unit, which the Start button needs.
- **Security.** Sessions live in memory, so a restart signs everyone out. They end after 30
  minutes idle or 12 hours at most. Cookies are `HttpOnly` and `SameSite=Strict`, every change
  needs a CSRF token and passes an Origin check, and there's a strict CSP. 5 failed sign-ins
  lock an account for 15 minutes.
- **The audit log.** The Audit log page, its export, search and Staff activity hide what staff
  above you did. They show addresses only for your own entries and those of staff below you.
  Maintainers see everything.
- **Keep it private.** It listens on `127.0.0.1` by default. On a tailnet, serve it with
  `tailscale serve --bg --https=8150 http://127.0.0.1:8150` and start it with
  `--https true --origin https://<host>.<tailnet>.ts.net:8150`. Keep each world's admin API
  private too (`--admin-host`).

**Data** lives in `rs-console/data/`. `RS_ADMIN_DATA` or `--data-dir` moves it. Back up the
whole folder.

| File                                                                                                   | Holds                                                                                                     |
|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `users.json`                                                                                           | Accounts, with argon2 password hashes and TOTP secrets                                                    |
| `audit.jsonl`                                                                                          | Everything done, sign-ins included. Only ever added to.                                                   |
| `cases.jsonl`                                                                                          | Every change to a case. Only ever added to, and cases are rebuilt from it at startup.                     |
| `offences.jsonl`                                                                                       | Sanctions given by template, which the template ladders count. Trimmed to the newest 20,000 now and then. |
| `media/`                                                                                               | Images and videos posted on cases, shown only to signed-in staff                                          |
| `notes.jsonl`, `prefs.json`, `controls.json`, `schedule.json`, `economy.json`, `economy-samples.jsonl` | Staff notes, account preferences, kill switches, scheduled jobs and economy tracking                      |
