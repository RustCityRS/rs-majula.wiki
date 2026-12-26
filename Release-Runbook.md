# Overview

A full release puts the latest `main` on both servers, db (database, ether, website) and us-east (worlds 10 to 13), with no downtime: worlds restart one at a time.

## Before you start

Every release needs these four things true first:

- [ ] The code is merged to `main` and CI passes on rev 289. Build from a clean checkout: `git checkout main && git pull`.
- [ ] A release name, one higher than the last, e.g. `V=v0.1.14`. Set the same `V` in every terminal and SSH session below.
- [ ] Any new migration in `crates/rs-db/migrations` is backward compatible: worlds still on the old release run against the new schema until they restart.
- [ ] Anything outside the package (systemd units, `/etc/rs-majula/*.env`, nginx) that the release needs is noted, and gets applied before step 4.

**First release with the console named `rs-console` (once):** in step 4 on us-east, run this in place of `sudo systemctl restart rs-console`. It swaps the console's systemd unit, lets older releases still be rolled back to, and fixes the `rsa` alias. The data folder, `admin.env` and `admin-worlds.json` stay as they are:

```bash
for r in /opt/rs-majula/releases/*; do [ -e $r/rs-admin ] && [ ! -e $r/rs-console ] && sudo ln -s rs-admin $r/rs-console; done
sudo systemctl disable --now rs-admin
sudo sed 's|current/rs-admin |current/rs-console |' /etc/systemd/system/rs-admin.service | sudo tee /etc/systemd/system/rs-console.service >/dev/null
sudo rm /etc/systemd/system/rs-admin.service
sudo systemctl daemon-reload && sudo systemctl enable --now rs-console
systemctl is-active rs-console     # expect active
sed -i 's|current/rs-admin |current/rs-console |' ~/.bashrc && source ~/.bashrc
```

**First release with the staff console only:** before step 4, add `RS_ADMIN_SECRET=<RS_ADMIN_SECRET>` (`openssl rand -hex 32`, saved with the other secrets) to `/etc/rs-majula/common.env` on us-east. Then set up the console as in the Production Deployment Plan, Step 4, "Staff console, on us-east". Without the secret, the new worlds refuse to start.

**First release with maintainer tools and news (once):** after the release is installed on both servers, do the Production Deployment Plan, Step 4, "Maintainer tools and news" once. It gives `rs-web` the console secret, its admin port and a folder for news images and videos, grants the website's database login the news writes, and points the console at it. Player stats and items need nothing extra: they work once the worlds run the new release.

**First release with appeals, password recovery and the economy tools only:**

- Step 4's migrations run up to `0018_hiscores_pmods`. Worlds still on the old release keep running on them.
- Right after the switch on db, add the website's appeal and recovery grants once: Production Deployment Plan, Step 6b, "On a website set up before appeals and password recovery". Until then `/appeal` and `/recover` fail with a database error.
- Appeals and news need the console to reach the website's admin API. If `grep RS_ADMIN_WEB_URL /etc/rs-majula/admin.env` on us-east prints nothing, do the Production Deployment Plan, Step 4, "Maintainer tools and news" once. Until then the console says it "isn't set up to reach the website (--web-url)" and takes in no appeals.
- Replays, live spectating and the Investigate map need each world's public address (`client`) in the console's worlds file. If `grep -c client /etc/rs-majula/admin-worlds.json` on us-east prints 0, add them with the block below. Until then the map says "No online world has a public address".
- Each world logs trades, stakes, drops and pickups once it runs the new release, and the console counts the tracked items every 15 minutes into `/var/lib/rs-admin`. Nothing to set up for those.
- The console's top role is now `maintainer` (was `developer`). Existing accounts carry over, and `--role developer` still works.
- Tell staff: Send home is admin-only now, and moderators change nobody's account. Player moderators (staff level 1) are ranked on the hiscores again; admins and maintainers (2 and up) aren't.

On us-east, give each world in the console's worlds file its public address, then restart the console (it signs staff out):

```bash
sudo python3 - <<'EOF'
import json
p = '/etc/rs-majula/admin-worlds.json'
worlds = json.load(open(p))
for w in worlds:
    w.setdefault('client', f"https://w{w['id']}.rustcity.org")
json.dump(worlds, open(p, 'w'), indent=2)
EOF
cat /etc/rs-majula/admin-worlds.json
sudo systemctl restart rs-console
```

A release packaged before 2026-10-21 has no `public/mapview.js`, so the website's World Map and the console's live map are blank (`curl -sI https://w1.rustcity.org/mapview.js` prints 404). Add it to the release the worlds run, then reboot each world from the console:

```bash
# on your PC, in the repo
scp public/mapview.js deploy@us-east:~

# on us-east
R=$(sudo readlink /proc/$(systemctl show -p MainPID --value rs-world@10)/cwd); echo $R
sudo install -o rs -g rs -m 644 ~/mapview.js $R/public/mapview.js
```

`db` and `us-east` below are the Tailscale names, reached as `ssh deploy@db` and `ssh deploy@us-east`.

## 1. Build on your PC

In Git Bash at the repo root, build Linux binaries in Docker, package them with the game content, website files and Grafana config, and copy the package to both servers:

```bash
V=v0.1.14
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/src" -w /src \
  -e REV=289 -e RUSTFLAGS="-C target-cpu=x86-64-v3" -e CARGO_TARGET_DIR=/src/target/linux \
  rust:1 cargo build --release -p rs-server -p rs-web -p rs-console

rm -rf pkg && mkdir -p pkg/content pkg/public pkg/web
cp target/linux/release/rs-server target/linux/release/rs-web target/linux/release/rs-console pkg/
cp -r .keys pkg/ && cp -r content/289 pkg/content/ && cp -r public/289 public/mapview.js pkg/public/ && cp -r deploy/grafana pkg/ && cp deploy/web/patch.py pkg/
cp -r crates/rs-web/templates crates/rs-web/public crates/rs-web/worlds.json pkg/web/
tar -czf rs-majula-$V.tar.gz -C pkg .
tar -czf rs-ether-src.tar.gz --exclude=_build --exclude=deps rs-ether

for h in db us-east; do scp rs-majula-$V.tar.gz deploy@$h:~; done
scp rs-ether-src.tar.gz deploy@db:~
```

## 2. Build the ether release on db

Ether ships as an Erlang release built on db, which has Erlang and Elixir installed. On db:

```bash
V=v0.1.14
rm -rf ~/rs-ether && tar -xzf ~/rs-ether-src.tar.gz -C ~
cd ~/rs-ether && MIX_ENV=prod mix deps.get && MIX_ENV=prod mix release --overwrite
tar -czf ~/rs-ether-$V.tar.gz -C _build/prod/rel rs_ether
```

Then on your PC, relay it to us-east, where the worlds run it:

```bash
scp -3 deploy@db:~/rs-ether-$V.tar.gz .
scp rs-ether-$V.tar.gz deploy@us-east:~
```

## 3. Unpack on both servers

Each release gets its own folder under `/opt/rs-majula/releases`; nothing running changes until step 4 points `current` at it.

On **us-east**:

```bash
V=v0.1.14; R=/opt/rs-majula/releases/$V
sudo mkdir -p $R/rs-ether
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R
sudo chmod +x $R/rs-server $R/rs-web $R/rs-console     # Windows-made tarballs lose the executable flag
sudo tar -xzf ~/rs-ether-$V.tar.gz -C $R/rs-ether --strip-components=1
sudo sh -c "cd $R && python3 patch.py"     # new login key + a login id per browser; patches public/289/client.js
sudo chown -R rs:rs $R
```

On **db** (it keeps the production `worlds.json` outside the package):

```bash
V=v0.1.14; R=/opt/rs-majula/releases/$V
sudo mkdir -p $R
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R
sudo chmod +x $R/rs-server $R/rs-web
sudo cp /etc/rs-majula/worlds.json $R/web/worlds.json
sudo chown -R rs:rs $R
```

## 4. Migrate, switch, restart

Migrations go first, then both servers switch to the new release, then the worlds restart one at a time so a members and a free world are always up.

**Migrations** (only if the release adds any), on us-east. Running worlds keep working on the new schema:

```bash
sudo systemd-run --pipe --wait -p User=rs -p WorkingDirectory=/opt/rs-majula/releases/$V \
  -p EnvironmentFile=/etc/rs-majula/common.env /opt/rs-majula/releases/$V/rs-server migrate
```

**Switch.** On db, the website restarts onto the new release straight away:

```bash
sudo ln -sfn /opt/rs-majula/releases/$V /opt/rs-majula/current
sudo systemctl restart rs-web
```

On us-east, running worlds stay on the old release until they restart. The Grafana config is reloaded in case it changed, and the staff console restarts onto the new release, which signs staff out:

```bash
sudo ln -sfn /opt/rs-majula/releases/$V /opt/rs-majula/current
sudo cp /opt/rs-majula/current/grafana/config.alloy /etc/alloy/config.alloy && sudo systemctl reload alloy
sudo systemctl restart rs-console
```

**Restart the worlds**, on us-east, in the order 10, 12, 11, 13 (members, free, members, free). Each restart saves and logs out that world's players; the loop waits for the world to tick again before moving on, and stops if one doesn't come back within 5 minutes:

```bash
for n in 10 12 11 13; do
  sudo systemctl restart rs-world@$n
  timeout 300 bash -c "until curl -sf http://127.0.0.1:$((8170+n))/metrics | grep -q '^rs_ticks_total [1-9]'; do sleep 2; done" \
    && echo "world $n is back" || { echo "world $n did not come back: check journalctl -u rs-world@$n"; break; }
done
```

To give players a countdown instead, use the staff console: on **Worlds**, tick worlds 1 and 3, then **Reboot** with 5 min. When they're back, do worlds 2 and 4. Each world counts down, saves everyone, and systemd restarts it. Typing `::slowreboot 300` in game on each world does the same thing.

## 5. Check it worked

The release is done when all of these hold:

- [ ] `[https://rustcity.org](https://rustcity.org)` world select shows all 4 worlds online, members and free labelled right.
- [ ] Both servers point at the new release: `readlink /opt/rs-majula/current` ends in `$V`.
- [ ] On us-east, every world restarted since the switch and logged no errors:

```bash
systemctl status 'rs-world@*' --no-pager | grep -E 'rs-world@|Active:'
journalctl -u 'rs-world@*' --since -15min -o cat | grep -E '"level":"(ERROR|WARN)"'
```

- [ ] Grafana's rs-majula dashboard shows 4 worlds up, tick times back to normal, and nothing new under Warnings and errors.
- [ ] You can log in to one members and one free world and walk around. This also proves the release's new login key: if every login fails, check that step 3's patch line ran.
- [ ] The staff console at `http://us-east.<tailnet>.ts.net:8150` shows all 4 worlds online.

## Hotfix a script without a restart

A broken script (a dupe, a stuck quest step) can be fixed on a running world: the console recompiles that world's scripts and swaps them in, with nobody logged out. It covers scripts only; config, map and interface changes still need a release. Only maintainers can do it, one world at a time, and every check and reload goes in the audit log.

1. On us-east, find the release folder the world started from and edit the script there. A world keeps running from that folder until it restarts, even after `current` moves on, and worlds started from the same release share it:

```bash
n=10
R=$(sudo readlink /proc/$(systemctl show -p MainPID --value rs-world@$n)/cwd); echo $R
sudo -u rs nano $R/content/289/scripts/<area>/<file>.rs2
```

2. In the staff console, on **Worlds**, tick that one world, then **Reload scripts**. Give a reason and press **Check**: nothing changes unless every script compiles, and any errors are listed. Then press **Reload**. Scripts already running finish on the old code.
3. Reload every other world the fix is for, the same way. Each world swaps its scripts separately, even when they share a folder.
4. Commit the same fix to `main`. The edit lives only in that release folder: a world restarted onto the same release keeps it, but the next release doesn't have it.

## Rollback

Point `current` back at the previous release and restart; old releases stay on disk for this. Migrations are not undone, which is why they must be backward compatible.

On **us-east** (restarts every world at once, quickest when something is broken):

```bash
ls /opt/rs-majula/releases                         # pick the previous one
sudo ln -sfn /opt/rs-majula/releases/<previous> /opt/rs-majula/current
sudo systemctl restart 'rs-world@*' rs-console
```

On **db**:

```bash
sudo ln -sfn /opt/rs-majula/releases/<previous> /opt/rs-majula/current
sudo systemctl restart rs-web
```
