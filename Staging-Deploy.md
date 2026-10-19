# Overview

To try local changes on the staging servers (db and us-east), build your working tree as it is, uncommitted, under the version already running, `v0.1.13`, and swap it in. Players are testers, so everything restarts at once.

## How it differs from a real release

Same folders, same `current` symlink, same services; only where the build comes from and how carefully it rolls out change.

|  | Real release | Staging deploy |
| --- | --- | --- |
| Source | `main`, CI green | Your working tree, uncommitted changes included |
| Name | Version bump, e.g. `v0.1.14` | The running version, `v0.1.13`, rebuilt; the build it replaces is kept as `v0.1.13.prev` |
| Ether | Rebuilt on db every time | Copied from the running build unless `rs-ether/` changed |
| Worlds | One at a time, players kept online | All four at once |
| Afterwards | Kept for rollback | `v0.1.13.prev` deleted when done |

The database is shared with whatever runs on these servers, so migrations are the one thing that can't be thrown away (see Changes that need more).

## 1. Build and ship from your PC

In Git Bash at the repo root, on whatever branch you're on. The Docker build reads the files on disk, so uncommitted edits go in as they are:

```bash
V=v0.1.13
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/src" -w /src \
  -e REV=289 -e RUSTFLAGS="-C target-cpu=x86-64-v3" -e CARGO_TARGET_DIR=/src/target/linux \
  rust:1 cargo build --release -p rs-server -p rs-web

rm -rf pkg && mkdir -p pkg/content pkg/public pkg/web
cp target/linux/release/rs-server target/linux/release/rs-web pkg/
cp -r .keys pkg/ && cp -r content/289 pkg/content/ && cp -r public/289 pkg/public/ && cp -r deploy/grafana pkg/ && cp deploy/rotate-rsa.py pkg/
cp -r rs-web/templates rs-web/public rs-web/worlds.json pkg/web/
tar -czf rs-majula-$V.tar.gz -C pkg .
for h in db us-east; do scp rs-majula-$V.tar.gz deploy@$h:~; done
```

Later builds reuse `target/linux`, so only the first one is slow.

## 2. Unpack and swap in

Set `V=v0.1.13` in each SSH session. The new build unpacks next to the running one as `v0.1.13.new`, then the two swap names: `current` keeps pointing at `releases/v0.1.13`, and running worlds carry on from the old files (now `v0.1.13.prev`) until step 3 restarts them. Each deploy replaces the last `.prev`, so you can always go back one build.

On **us-east**, the ether release is copied from the running build:

```bash
V=v0.1.13; R=/opt/rs-majula/releases/$V
sudo rm -rf $R.new && sudo mkdir -p $R.new
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R.new
sudo chmod +x $R.new/rs-server $R.new/rs-web
sudo cp -a $R/rs-ether $R.new/
sudo sh -c "cd $R.new && python3 rotate-rsa.py"     # new login key; patches public/289/client.js to match
sudo chown -R rs:rs $R.new
sudo rm -rf $R.prev && sudo mv $R $R.prev && sudo mv $R.new $R
sudo ln -sfn $R /opt/rs-majula/current
[ -d /etc/alloy ] && sudo cp $R/grafana/config.alloy /etc/alloy/config.alloy && sudo systemctl reload alloy
```

On **db**:

```bash
V=v0.1.13; R=/opt/rs-majula/releases/$V
sudo rm -rf $R.new && sudo mkdir -p $R.new
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R.new
sudo chmod +x $R.new/rs-server $R.new/rs-web
sudo cp /etc/rs-majula/worlds.json $R.new/web/worlds.json
sudo chown -R rs:rs $R.new
sudo rm -rf $R.prev && sudo mv $R $R.prev && sudo mv $R.new $R
sudo ln -sfn $R /opt/rs-majula/current
```

## 3. Restart everything and check

On **db**:
```bash
sudo systemctl restart rs-web
```

On **us-east**, restart all four worlds together and wait until each one ticks again:

```bash
sudo systemctl restart 'rs-world@*'
for n in 10 11 12 13; do
  timeout 300 bash -c "until curl -sf http://127.0.0.1:$((8170+n))/metrics | grep -q '^rs_ticks_total [1-9]'; do sleep 2; done" \
    && echo "world $n up" || echo "world $n not up: journalctl -u rs-world@$n -n 50"
done
journalctl -u 'rs-world@*' --since -5min -o cat | grep -E '"level":"(ERROR|WARN)"'
```

Then log in on `https://rustcity.org` and try the change. Follow one world's log live with `journalctl -u rs-world@10 -f -o cat`, or watch the Grafana dashboard.

## Quick loop: only rs-server changed

When the change is only Rust code in the world server (no content, website or ether changes), ship just the binary: us-east copies its running release and swaps the binary in, and db is left alone.

On your PC:

```bash
V=v0.1.13
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/src" -w /src \
  -e REV=289 -e RUSTFLAGS="-C target-cpu=x86-64-v3" -e CARGO_TARGET_DIR=/src/target/linux \
  rust:1 cargo build --release -p rs-server
scp target/linux/release/rs-server deploy@us-east:~/rs-server-$V
```

On **us-east**:

```bash
V=v0.1.13; R=/opt/rs-majula/releases/$V
sudo rm -rf $R.new && sudo cp -a $R $R.new
sudo install -o rs -g rs -m 755 ~/rs-server-$V $R.new/rs-server
sudo rm -rf $R.prev && sudo mv $R $R.prev && sudo mv $R.new $R
sudo systemctl restart 'rs-world@*'
```

Then run the wait loop from step 3. Content changes (`content/289`) need the full steps 1 to 3, because the worlds build the game cache from them at startup.

## Changes that need more

**Ether** (`git status --short rs-ether` lists anything): build it on db as a real release does, then put it in the new folder instead of copying. From your PC: `tar -czf rs-ether-src.tar.gz --exclude=_build --exclude=deps rs-ether && scp rs-ether-src.tar.gz deploy@db:~`. On db:

```bash
rm -rf ~/rs-ether && tar -xzf ~/rs-ether-src.tar.gz -C ~
cd ~/rs-ether && MIX_ENV=prod mix deps.get && MIX_ENV=prod mix release --overwrite
tar -czf ~/rs-ether-$V.tar.gz -C _build/prod/rel rs_ether
```

Relay it with `scp deploy@db:~/rs-ether-$V.tar.gz . && scp rs-ether-$V.tar.gz deploy@us-east:~`, then in step 2 on us-east replace the `cp -a ... rs-ether` line with:

```bash
sudo mkdir -p $R.new/rs-ether && sudo tar -xzf ~/rs-ether-$V.tar.gz -C $R.new/rs-ether --strip-components=1
```

**Migrations** (a new file in `rs-db/migrations`): apply it on us-east after step 2, before step 3:

```bash
sudo systemd-run --pipe --wait -p User=rs -p WorkingDirectory=/opt/rs-majula/releases/$V \
  -p EnvironmentFile=/etc/rs-majula/common.env /opt/rs-majula/releases/$V/rs-server migrate
```

This is the one change that sticks. The database records each migration's checksum, so editing a migration after applying it makes every build refuse to start. To redo one, undo its schema changes by hand on db, then forget it: `sudo -u postgres psql rs_majula -c "DELETE FROM _sqlx_migrations WHERE version = <N>;"` (`N` = the number at the front of its file name).

**Unit and env files** (`/etc/systemd/system/rs-world@.service`, `/etc/rs-majula/*.env`, and on db `/etc/rs-majula/worlds.json`) aren't in the package. Edit them on the server, run `sudo systemctl daemon-reload` after a unit change, and write down what you changed so you can put it back.

## Go back and clean up

**Back to the build before this one**: swap the names back and restart, on whichever servers you changed:

```bash
R=/opt/rs-majula/releases/v0.1.13
sudo rm -rf $R.bad && sudo mv $R $R.bad && sudo mv $R.prev $R
sudo systemctl restart 'rs-world@*'                # us-east
sudo systemctl restart rs-web                      # db
```

**Back to a real release**: follow the rs-majula Release Runbook; it unpacks a versioned folder and switches to it the same way.

**Clean up** when you're done testing, on both servers. The running `v0.1.13` stays:

```bash
R=/opt/rs-majula/releases/v0.1.13
sudo rm -rf $R.prev $R.bad $R.new
rm -f ~/rs-server-v0.1.13
```
