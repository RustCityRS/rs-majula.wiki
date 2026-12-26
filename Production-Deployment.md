## Contents

- [Overview](#overview): what runs where, with the network diagram
- [Step 1: Buy the domain](#step-1-buy-the-domain): Porkbun, with DNS on Cloudflare
- [Step 2: Rent two Linux servers](#step-2-rent-two-linux-servers): netcup or DigitalOcean, first login, ufw, Tailscale rules (2a-2e)
- [Step 3: Set up the database](#step-3-set-up-the-database): Postgres 17 on db, nightly backups (3a)
- [Step 4: Run the worlds headless on Linux](#step-4-run-the-worlds-headless-on-linux): build, install, configure, staff console, Grafana (4a-4i)
- [Step 5: Connect the worlds to each other](#step-5-connect-the-worlds-to-each-other): the ether mesh and the end-to-end check
- [Step 6: Website, DNS records and TLS](#step-6-website-dns-records-and-tls): certificate, website, nginx, DNS, Cloudflare hardening (6a-6e)
- [Step 7: Game relay (edge)](#step-7-game-relay-edge): the OVH relay for the worlds, its firewall and the rollback (7a-7i)
- [Product deployment plan](#product-deployment-plan): the four launch phases
- [Operations](#operations): release process, monitoring, security notes
- [Costs](#costs)

## Overview

Production is 1 domain, 3 Linux servers and 4 worlds: db runs Postgres and the website, us-east runs worlds 1-4 (worlds 1-2 members, worlds 3-4 free-to-play), and edge relays game traffic to us-east. The two code fixes this needed (`--members false` and real client IPs behind a proxy) are done.

```mermaid
flowchart TD
    players["Players<br/>browser web client"]
    staff["Staff PC<br/>on the tailnet"]

    subgraph cloudflare["Cloudflare"]
        dns["DNS for rustcity.org<br/>w1-w4: DNS only, point at edge<br/>rustcity.org, www: proxied"]
        proxy["Proxy: website only<br/>TLS, HSTS, rate limit on DB pages<br/>Authenticated Origin Pulls to db"]
    end

    subgraph ovh["OVHcloud, Vint Hill VA"]
        filter["Anti-DDoS + Edge Network Firewall<br/>lets in 80, 443 and Tailscale only"]
        edge["edge (VPS-1)<br/>nginx: TLS, sets X-Real-IP<br/>holds no game data, replaceable"]
    end

    subgraph netcup["netcup"]
        db["db<br/>nginx :443, Cloudflare only to rs-web<br/>Postgres 17 :5432, tailnet only<br/>nightly backups to Cloudflare R2"]
        useast["us-east (Manassas VA)<br/>nginx :80, edge only to worlds 1-4<br/>staff console :8150, tailnet only"]
    end

    players -- "website: rustcity.org, www" --> proxy
    proxy -- "HTTPS, origin pull certificate" --> db
    players == "game: wss://w1-w4, DNS only" ==> filter
    filter ==> edge
    edge -. "Tailscale, about 3 ms" .-> useast
    useast -. "Tailscale: 5432, 8190" .-> db
    staff -. "Tailscale SSH" .-> netcup
```

The worlds' traffic goes through edge and on to us-east over Tailscale; the website goes through Cloudflare's proxy to db.

Players reach the website through Cloudflare and the worlds through edge, an OVH relay (Step 7), both on port 443. nginx on each box hands traffic to the local process, and everything server-to-server (database, ether mesh, edge to us-east) stays on the private Tailscale network.

## Step 1: Buy the domain

Buy a `.org` at [Porkbun](https://porkbun.com) and point its DNS at a free Cloudflare account. Porkbun's free WHOIS privacy lists its own privacy company instead of you, so your name, address and state stay out of public lookups. Cloudflare Registrar would show your state (its public records only redact the rest). Cloudflare's free proxy then hides your server IPs, which matters because private servers attract DDoS attacks. `rustcity.org` is the domain used throughout this plan.

1. Create a Porkbun account and turn on two-factor auth.
2. Search your name and buy the `.org`. At checkout, confirm **WHOIS Privacy** is enabled (free, on by default), leave the **Organization** field blank, and turn on **auto-renew**.
3. Create a Cloudflare account at dash.cloudflare.com with two-factor auth. Choose **Add a site**, enter the domain, pick the **Free** plan, and note the two nameservers it gives you.
4. In Porkbun, open **Domain Management** for the domain. If **DNSSEC** is on, turn it off first, or the domain can stop resolving during the switch. Then replace the **Authoritative Nameservers** with Cloudflare's two.
5. Wait for Cloudflare's "site is active" email, usually within an hour and at most 48 hours. Then turn on **DNSSEC** in Cloudflare and paste the DS record it shows into Porkbun's DNSSEC settings.
6. In Cloudflare under **SSL/TLS**, set mode to **Full (strict)**, turn on **Always Use HTTPS**, and set **Minimum TLS Version** to 1.2.
7. Check the public record at `lookup.icann.org`: it should show Porkbun's privacy service, not your name or state.
8. Don't add DNS records yet. You need server IPs first (Step 6 lists every record).

The names you will create:

| Hostname | Points at | Cloudflare proxy | Serves |
| --- | --- | --- | --- |
| `rustcity.org`, `www` | db | On (orange cloud) | Website, registration, world select |
| `w1` to `w4.rustcity.org` | edge (Step 7) | Off (DNS only) | Worlds 1-4: web client page + its WebSocket |

Cloudflare's free proxy only carries HTTP, HTTPS and WebSocket on standard ports, and it closes WebSockets when it restarts its servers, so the worlds go through edge instead. Step 6 first points `w1`-`w4` at us-east through the proxy; Step 7 moves them to edge. The stock desktop Java client connects over raw TCP on port 43594+ and isn't supported: it keeps the repo's RSA key, so it can't log in (see Security notes).

## Step 2: Rent two Linux servers

Rent two servers from DigitalOcean (2a) or netcup (2b): db for the database and website, us-east for the four worlds.

**Both servers must run Ubuntu 24.04 LTS** (the 24.04.5 image on netcup). Every command in this plan assumes it. Ubuntu 22.04's nginx is too old for 6c's `ssl_reject_handshake`, and 26.04 is untested. Check each box before going on. It must print `Ubuntu 24.04`:

```bash
grep PRETTY_NAME /etc/os-release
```

### 2a. DigitalOcean

Two Ubuntu 24.04 Droplets, both in US East:

| Server | Region | Plan | Runs |
| --- | --- | --- | --- |
| db | New York (`nyc1`) | Basic, 2 vCPU, 4 GB ($24) | Postgres 17, rs-web, nginx |
| us-east | Atlanta (`atl1`) | 4 vCPU, 4 GB | Worlds 1-4 (nodes 10-13), staff console, ether release builds, nginx |

Each world runs a single-threaded game loop on a fixed tick, so four worlds on four vCPUs gives each loop a core. Dedicated vCPUs (CPU-Optimized) avoid tick stalls from noisy neighbours; consider moving us-east to one if worlds lag. The database needs little, well under 1 GB of RAM. db is too small for the optimized Rust release build, so Step 4 builds on your PC. Skip DigitalOcean's Managed Database add-on: it requires TLS, which `rs-db` doesn't support.

Create each Droplet in the DigitalOcean dashboard (**Create → Droplets**): **Ubuntu 24.04 (LTS) x64**, the region and plan above, your SSH key, hostname `db` / `us-east`, **IPv4 + IPv6** on, **Monitoring** and **Backups** (weekly) ticked, tag `rs`.

#### Firewall (DigitalOcean Cloud Firewall, applied to the `rs` tag)

Do this after 2c, once ssh deploy@db works over Tailscale, because it blocks public SSH. Create it under **Networking → Firewalls**, apply it to the tag `rs` so both Droplets get it, and add only these inbound rules. Outbound can stay open.

| Port | From | Why |
| --- | --- | --- |
| 443/tcp | [Cloudflare IP ranges](https://www.cloudflare.com/ips/) only | HTTPS + WebSocket through the proxy |
| 41641/udp | Anywhere | Tailscale direct connections |
| Everything else | Blocked | SSH, Postgres (5432), EPMD (4369), ether (9100-9110) and world ports (8080-8087) are reached only over Tailscale or localhost |

Locking 443 to Cloudflare's ranges means nobody can find and attack your real server IPs directly. Keep a DigitalOcean web console session handy the first time you close SSH to the internet: if Tailscale isn't up yet, the console is your way back in.

### 2b. netcup

Two netcup root servers (RS), which have dedicated cores. us-east is an RS 1000 G12.5 (AMD EPYC 9645, 4 dedicated cores). Pick netcup's US site (Manassas, Virginia) for US players; a European site adds about 100 ms.

| Server | Product | Runs |
| --- | --- | --- |
| db | netcup RS, Ubuntu 24.04.5 | Postgres 17, rs-web, nginx |
| us-east | RS 1000 G12.5, 4 dedicated cores, Ubuntu 24.04.5 | Worlds 1-4 (nodes 10-13), staff console, ether release builds, nginx |

netcup has no tag-based cloud firewall, no automatic server backups and no object storage. So ufw (2d) is the only firewall, and the nightly backups (Step 3, and the staff console's in Step 4) also carry the news uploads and the console data. Leave the firewall in the Server Control Panel (SCP, `servercontrolpanel.de`, Server → Firewall) at netcup's defaults. They only block outgoing mail ports, which nothing here uses.

**Install the OS with your SSH key.** First check how each server boots, over `ssh root@<server-ip>` or the SCP's console (Server → Screen):

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

Then in the SCP, under Media → Images, install **Ubuntu 24.04.5 UEFI amd64** or **Ubuntu 24.04.5 BIOS amd64** to match. An image for the other firmware may not boot. Use the plain image, not cloudimg, openclaw or 26.04.

1. In Git Bash on your PC, print your public key with `cat ~/.ssh/id_ed25519.pub`. If there is none, make one with `ssh-keygen -t ed25519` (Enter at every question).
2. Paste that whole line into the install dialog's SSH key field. Choose root if it asks which user to set up, save any root password it shows in your password manager, and leave SSH password authentication off.
3. When the install finishes (watch it in Server → Screen), clear the old host key on your PC with `ssh-keygen -R <server-ip>`.

If you lock yourself out later, the SCP's Server → Screen console still gets you in with the root password.

### 2c. First login and hardening (both providers)

Then do all of this on db, and again on us-east, from your PC:

```bash
ssh root@<server-ip>
```

```bash
# name the box, set the clock to UTC (netcup images come on Berlin time), check the OS says Ubuntu 24.04
hostnamectl set-hostname db        # us-east on the worlds server
timedatectl set-timezone Etc/UTC
grep PRETTY_NAME /etc/os-release

# make your login user (press Enter through the name/room/phone questions)
adduser --gecos "" deploy && usermod -aG sudo deploy
cp -r ~/.ssh /home/deploy/ && chown -R deploy:deploy /home/deploy/.ssh
```

In a **second** terminal, check `ssh deploy@<server-ip>` works before going on. Then, back as root:

```bash
# no root login, no passwords over SSH
printf 'PermitRootLogin no\nPasswordAuthentication no\n' > /etc/ssh/sshd_config.d/00-hardening.conf
sshd -t && systemctl restart ssh
sshd -T | grep -E 'permitrootlogin|passwordauthentication'   # both should say "no"

# updates + automatic security updates
apt update && apt full-upgrade -y && apt install -y unattended-upgrades fail2ban curl wget gpg python3 nano

# the user that owns and runs the game files
useradd --system --create-home --home-dir /opt/rs-majula rs

# private network between your servers and your PC
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --ssh --hostname=db   # --hostname=us-east on the worlds server; opens a login link to approve
tailscale ip -4             # this box's 100.x address
```

**Then on your Windows PC** (the server block above only sets up the server): install [Tailscale for Windows](https://tailscale.com/download/windows), sign in with the same account, then in Command Prompt:

```
tailscale status          # must list db and us-east
ssh deploy@db
```

Once that works for both servers, close public SSH. On DigitalOcean, delete the default SSH (port 22) firewall rule; on netcup, the ufw block below closes it. From then on you reach the servers only through Tailscale.

### 2d. Firewall on each server (ufw)

On netcup this is the only firewall. On DigitalOcean it repeats the cloud firewall's rules on the box itself, so a mistake there doesn't open anything. Run it on db and on us-east, over Tailscale (`ssh deploy@db`): it allows the Tailscale interface first, so your session survives `enable`.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0
sudo ufw allow 41641/udp
for ip in $(curl -fsS https://www.cloudflare.com/ips-v4) $(curl -fsS https://www.cloudflare.com/ips-v6); do
  sudo ufw allow proto tcp from $ip to any port 443 comment cloudflare
done
sudo ufw --force enable
sudo ufw status | head -5
```

Then from your PC, check public SSH is closed. Each line should time out:

```bash
ssh -o ConnectTimeout=5 deploy@<db-public-ip>
ssh -o ConnectTimeout=5 deploy@<us-east-public-ip>
```

### 2e. Tailscale access rules

By default every device on your tailnet reaches every port on both servers, so one compromised laptop could reach Postgres. In the Tailscale admin console, under **Machines**, give db the tag `tag:db` and us-east `tag:world` (⋯ → **Edit ACL tags**). Then replace **Access controls** with:

```json
{
  "tagOwners": {
    "tag:db":    ["autogroup:admin"],
    "tag:world": ["autogroup:admin"]
  },
  "acls": [
    // you: everything on both servers (SSH, Postgres, metrics)
    {"action": "accept", "src": ["autogroup:admin"], "dst": ["tag:db:*", "tag:world:*"]},
    // us-east: Postgres on db, and the website's admin API (the console posts news)
    {"action": "accept", "src": ["tag:world"], "dst": ["tag:db:5432", "tag:db:8190"]}
  ],
  // Tailscale SSH needs its own rule: without it, every SSH session is refused
  "ssh": [
    {"action": "accept", "src": ["autogroup:admin"], "dst": ["tag:db", "tag:world"], "users": ["deploy"]}
  ]
}
```

Test `ssh deploy@db` and `ssh deploy@us-east` from your PC, and that a world logs in, before closing the console. Tagged machines no longer expire their keys, which is what you want for servers.

## Step 3: Set up the database

Run one Postgres 17 on db, reachable only over Tailscale. All 4 worlds and the website share it. Self-hosting is the right call here: `rs-db` builds `sqlx` without a TLS feature, so it can't talk to a managed database over the public internet safely; a private Tailscale link does the encryption instead.

On db (`ssh deploy@db`):

```bash
# Postgres 17 from the official repo
sudo apt install -y postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh -y
sudo apt install -y postgresql-17

# the four shared secrets: save all four in a password manager
openssl rand -hex 32   # RS_DB_PASS
openssl rand -hex 32   # RS_PEPPER  (website and every world must match)
openssl rand -hex 32   # RS_COOKIE  (every world must match)
openssl rand -hex 32   # RS_ADMIN_SECRET  (staff console and every world must match)

# database + login (paste RS_DB_PASS in place of <RS_DB_PASS>)
sudo -u postgres psql -c "CREATE ROLE rs_majula LOGIN PASSWORD '<RS_DB_PASS>';"
sudo -u postgres psql -c "CREATE DATABASE rs_majula OWNER rs_majula;"

# accept connections from the Tailscale network only (ufw blocks 5432 from the internet)
sudo sed -i "s/^#\?listen_addresses.*/listen_addresses = '*'/" /etc/postgresql/17/main/postgresql.conf
echo "host rs_majula rs_majula 100.64.0.0/10 scram-sha-256" | sudo tee -a /etc/postgresql/17/main/pg_hba.conf
sudo systemctl restart postgresql
```

The schema is applied later from us-east, once the server is installed (end of Step 4).

### 3a. Backups

Nightly dump to a Cloudflare R2 bucket, kept 14 days on the box and 30 days off it. First, in the Cloudflare dashboard: **R2 → Create bucket**, private, named `rustcity-backups`, then **R2 → Manage API tokens → Create token** with Object Read & Write on that bucket only. Note the Access Key ID, the Secret and your account ID.

netcup has no object storage, so the backups go to the Cloudflare R2 bucket: rclone reaches it from any server. Any other S3-compatible store works too, with a different `rclone.conf`.

On db:

```bash
sudo apt install -y rclone
sudo mkdir -p /root/.config/rclone /var/backups
sudo tee /root/.config/rclone/rclone.conf >/dev/null <<'EOF'
[r2]
type = s3
provider = Cloudflare
access_key_id = <KEY_ID>
secret_access_key = <SECRET>
endpoint = https://<ACCOUNT_ID>.r2.cloudflarestorage.com
acl = private
no_check_bucket = true
EOF
sudo chmod 600 /root/.config/rclone/rclone.conf

sudo tee /usr/local/bin/pg-backup.sh >/dev/null <<'EOF'
#!/bin/sh
set -e
f=/var/backups/rs_majula-$(date +%F).dump
runuser -u postgres -- pg_dump -Fc --exclude-table-data=replay_chunks rs_majula > "$f"
rclone copy "$f" r2:rustcity-backups/daily/
rclone delete --min-age 30d r2:rustcity-backups/daily/
# news uploads: no server backups cover them on netcup
[ -d /var/lib/rs-web/media ] && rclone copy /var/lib/rs-web/media r2:rustcity-backups/media/
find /var/backups -name 'rs_majula-*.dump' -mtime +14 -delete
touch /var/backups/.last-success
EOF
sudo chmod 700 /usr/local/bin/pg-backup.sh

sudo tee /etc/systemd/system/pg-backup.service >/dev/null <<'EOF'
[Service]
Type=oneshot
ExecStart=/usr/local/bin/pg-backup.sh
EOF
sudo tee /etc/systemd/system/pg-backup.timer >/dev/null <<'EOF'
[Timer]
OnCalendar=*-*-* 04:00:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now pg-backup.timer

# run one now and check it landed
sudo systemctl start pg-backup.service && sudo rclone ls r2:rustcity-backups/daily/
```

Test a restore (before launch, then monthly):

```bash
sudo -u postgres createdb restore_test
sudo -u postgres pg_restore -d restore_test /var/backups/rs_majula-$(date +%F).dump
sudo -u postgres psql restore_test -c 'SELECT count(*) FROM players;'
sudo -u postgres dropdb restore_test
```

On DigitalOcean, the Droplet backups (ticked when creating db) are the last resort. netcup has none, which is why the script also copies the news uploads, and Step 4 backs up the staff console. Point-in-time recovery with [pgBackRest](https://pgbackrest.org/) is a phase-2 addition.

## Step 4: Run the worlds headless on Linux

Each world is one `rs-server` process run by systemd with `--no-tui`, logging to the journal; all four on us-east. World `N` is node `N + 9`, and every port is derived from the node id.

| World | Node | Type | HTTP (local) | Metrics (local) | Admin API (local) | Game TCP | JAGGRAB |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 10 | Members | 8080 | 8180 | 8280 | 43594 | 43710 |
| 2 | 11 | Members | 8081 | 8181 | 8281 | 43595 | 43711 |
| 3 | 12 | Free-to-play | 8082 | 8182 | 8282 | 43596 | 43712 |
| 4 | 13 | Free-to-play | 8083 | 8183 | 8283 | 43597 | 43713 |

JAGGRAB is pinned to `43700 + node` on purpose. Its default is game port + 1, which is the next world's game port, so two worlds on one box would fight over it.

### 4a. Code status

- **Fixed:** `--members` was a flag that could only be `true`, so free-to-play worlds couldn't start. It now takes a value: `--members false`.
- **Fixed:** the world server applied its per-IP limits (2 game, 16 HTTP connections in release) to the raw socket address, so behind nginx every player looked like `127.0.0.1` and a world would admit 2 players total. New option `--real-ip-header x-real-ip` reads the client IP that nginx forwards and uses it for the HTTP limit, the game-connection limit and login rate limiting. Tested locally: 6 WebSockets with one forwarded IP hit the limit, 6 with distinct IPs were all admitted.
- **Added:** `--log-format json`, `--no-log-file` and a Prometheus `/metrics` endpoint on `127.0.0.1:8170 + node` (tick time, players, connections, memory), plus `deploy/grafana` (Alloy config, dashboard, alert queries). Tested end to end with Alloy, Prometheus and Loki, including the journal pickup of `rs-world@<node>` units under systemd. The world unit's flags need it, or `rs-server` refuses to start.
- **Added:** the website serves Prometheus metrics on `127.0.0.1:8160` (requests by route and status, response times, registrations), takes `--log-format json`, and finishes open requests on SIGTERM. `deploy/grafana/web.alloy` ships it from db, and the dashboard has a Website row.
- **Added:** the staff console (`rs-console`) and a private admin API on every world (`127.0.0.1`, port `8270 + node`). Requests are HMAC-signed with `RS_ADMIN_SECRET`, and release worlds refuse to start without it, so `common.env` needs it.

All of these are on `main`.

### 4b. Build on your PC

In Git Bash, from the repo root. The repo's `crates/rs-web/worlds.json` stays your local dev list; production uses its own copy on db (Step 6b).

```bash
V=v0.1.13    # any name for this release
MSYS_NO_PATHCONV=1 docker run --rm -v "$(pwd -W):/src" -w /src \
  -e REV=289 -e RUSTFLAGS="-C target-cpu=x86-64-v3" -e CARGO_TARGET_DIR=/src/target/linux \
  rust:1 cargo build --release -p rs-server -p rs-web -p rs-console

# package: binaries + game assets + website files
rm -rf pkg && mkdir -p pkg/content pkg/public pkg/web
cp target/linux/release/rs-server target/linux/release/rs-web target/linux/release/rs-console pkg/
cp -r .keys pkg/ && cp -r content/289 pkg/content/ && cp -r public/289 public/mapview.js pkg/public/ && cp -r deploy/grafana pkg/ && cp deploy/web/patch.py pkg/
cp -r crates/rs-web/templates crates/rs-web/public crates/rs-web/worlds.json pkg/web/
tar -czf rs-majula-$V.tar.gz -C pkg .

# ether source, built on us-east next
tar -czf rs-ether-src.tar.gz --exclude=_build --exclude=deps rs-ether

for h in db us-east; do scp rs-majula-$V.tar.gz deploy@$h:~; done
scp rs-ether-src.tar.gz deploy@us-east:~
```

The portable `x86-64-v3` CPU target replaces `.cargo/config.toml`'s `target-cpu=native`, so one build runs on db and us-east.

### 4c. Build the ether release, on us-east

An Erlang release only runs on a system at least as new as the one it was built on, so build it on us-east, the box that runs it. One built elsewhere can fail with "GLIBC\_2.43 not found", and then the worlds log "Ether connect failed" and never open their web ports. `rs-ether` needs Elixir 1.15+, newer than Ubuntu's apt package, so it comes from [mise](https://mise.jdx.dev/).

```bash
# once: Erlang + Elixir (compiling Erlang takes ~15 minutes)
sudo apt install -y build-essential autoconf libssl-dev libncurses-dev unzip
curl https://mise.run | sh
echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc && source ~/.bashrc
mise use -g erlang@27 elixir@1.17
mix local.hex --force && mix local.rebar --force

# every release
V=v0.1.13
rm -rf ~/rs-ether && tar -xzf ~/rs-ether-src.tar.gz -C ~
cd ~/rs-ether && MIX_ENV=prod mix deps.get && MIX_ENV=prod mix release --overwrite
ldd _build/prod/rel/rs_ether/erts-*/bin/beam.smp 2>&1 | grep -i 'not found'   # must print nothing
tar -czf ~/rs-ether-$V.tar.gz -C _build/prod/rel rs_ether
cd ~
```

The tarball stays on us-east, where the install below unpacks it.

### 4d. Install the release, on db and us-east

On **us-east**:

```bash
V=v0.1.13; R=/opt/rs-majula/releases/$V
sudo mkdir -p $R/rs-ether
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R
sudo chmod +x $R/rs-server $R/rs-web $R/rs-console     # Windows-made tarballs lose the executable flag
sudo tar -xzf ~/rs-ether-$V.tar.gz -C $R/rs-ether --strip-components=1
sudo sh -c "cd $R && python3 patch.py"     # new login key + a login id per browser; patches public/289/client.js
sudo chown -R rs:rs $R && sudo ln -sfn $R /opt/rs-majula/current
```

On **db** (the `cp` line only once Step 6b has created the world list):

```bash
V=v0.1.13; R=/opt/rs-majula/releases/$V
sudo mkdir -p $R
sudo tar -xzf ~/rs-majula-$V.tar.gz -C $R
sudo chmod +x $R/rs-server $R/rs-web
sudo cp /etc/rs-majula/worlds.json $R/web/worlds.json
sudo chown -R rs:rs $R && sudo ln -sfn $R /opt/rs-majula/current
```

### 4e. Configure and start the worlds, on us-east

Shared settings. Paste your four secrets from Step 3 in place of the `<...>` values; the Tailscale addresses fill themselves in:

```bash
sudo mkdir -p /etc/rs-majula
U=$(tailscale ip -4)
sudo tee /etc/rs-majula/common.env >/dev/null <<EOF
RS_DB_HOST=$(tailscale ip -4 db)
RS_DB_NAME=rs_majula
RS_DB_USER=rs_majula
RS_DB_PASS=<RS_DB_PASS>
RS_PEPPER=<RS_PEPPER>
RS_COOKIE=<RS_COOKIE>
RS_ADMIN_SECRET=<RS_ADMIN_SECRET>
RS_NODE_HOST=$U
RS_CLUSTER_HOSTS=world10@$U,world11@$U,world12@$U,world13@$U
RS_ETHER_RELEASE=/opt/rs-majula/current/rs-ether
ERL_AFLAGS=-kernel inet_dist_listen_min 9100 inet_dist_listen_max 9110
EOF
sudo cat /etc/rs-majula/common.env   # check every 100.x address is filled in
```

One file per world (members flag + JAGGRAB port):

```bash
for n in 10 11; do printf 'MEMBERS=true\nJAGGRAB_PORT=%s\n' $((43700+n)) | sudo tee /etc/rs-majula/world-$n.env; done
for n in 12 13; do printf 'MEMBERS=false\nJAGGRAB_PORT=%s\n' $((43700+n)) | sudo tee /etc/rs-majula/world-$n.env; done
sudo chmod 600 /etc/rs-majula/*.env
```

The service, one template for all eight worlds:

```bash
sudo tee /etc/systemd/system/rs-world@.service >/dev/null <<'EOF'
[Unit]
Description=rs-majula world node %i
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
User=rs
WorkingDirectory=/opt/rs-majula/current
EnvironmentFile=/etc/rs-majula/common.env
EnvironmentFile=/etc/rs-majula/world-%i.env
ExecStart=/opt/rs-majula/current/rs-server --no-tui --host 127.0.0.1 --node-id %i --members ${MEMBERS} --jaggrab-port ${JAGGRAB_PORT} --real-ip-header x-real-ip --site-origin "https://rustcity.org https://www.rustcity.org" --log-format json --no-log-file
KillSignal=SIGINT
TimeoutStopSec=90
Restart=always
RestartSec=5
RestartPreventExitStatus=3
SuccessExitStatus=3
LimitNOFILE=65535
LimitRTPRIO=49

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
```

`KillSignal=SIGINT` triggers the graceful shutdown (every player saved). `--host 127.0.0.1` keeps world ports off the internet, so nginx is the only way in; that is also what makes trusting `X-Real-IP` safe.

`LimitRTPRIO=49` lets each world's game tick thread take realtime priority (`SCHED_FIFO` 49), ahead of every normal thread on the box, including the other worlds' password checks. Without it the world still starts, at normal priority, and logs a warning. Don't use `CPUSchedulingPolicy=fifo` instead: it makes every thread in the world realtime.

`--log-format json --no-log-file` sends each world's log only to the journal, one JSON line per event, which Alloy ships to Grafana Cloud (below). The four worlds share a working directory, so a log file there would collide. Each world also serves metrics on `127.0.0.1`, port `8170 + node` (the table above), which the firewall never exposes.

Create the database tables, **once, on us-east only** (and again for any release with new migrations):

```bash
sudo systemd-run --pipe --wait -p User=rs -p WorkingDirectory=/opt/rs-majula/current \
  -p EnvironmentFile=/etc/rs-majula/common.env /opt/rs-majula/current/rs-server migrate
```

Start and watch:

```bash
sudo systemctl enable --now rs-world@10 rs-world@11 rs-world@12 rs-world@13
systemctl status 'rs-world@*' --no-pager
ps -eLo tid,cls,rtprio,comm | grep engine   # expect FF 49 engine, once per world
sudo journalctl -u rs-world@10 -f      # Ctrl+C stops watching, not the world
```

### 4f. Staff console, on us-east

The staff console (`rs-console`) reboots, broadcasts, kicks, mutes and bans across all 4 worlds from one page, phones included. It runs next to the worlds and calls their admin APIs on `127.0.0.1` (the table above). It is served only on the tailnet, at `https://us-east.<tailnet>.ts.net:8150`, and never through nginx or Cloudflare.

In the Tailscale admin console, **DNS**: turn on MagicDNS and, for the console's HTTPS, **HTTPS Certificates** (once). Then on us-east, pasting `RS_ADMIN_SECRET` from Step 3:

```bash
sudo tee /etc/rs-majula/admin-worlds.json >/dev/null <<'EOF'
[
  { "id": 1, "node": 10, "region": "US East", "url": "http://127.0.0.1:8280", "client": "https://w1.rustcity.org", "unit": "rs-world@10" },
  { "id": 2, "node": 11, "region": "US East", "url": "http://127.0.0.1:8281", "client": "https://w2.rustcity.org", "unit": "rs-world@11" },
  { "id": 3, "node": 12, "region": "US East", "url": "http://127.0.0.1:8282", "client": "https://w3.rustcity.org", "unit": "rs-world@12" },
  { "id": 4, "node": 13, "region": "US East", "url": "http://127.0.0.1:8283", "client": "https://w4.rustcity.org", "unit": "rs-world@13" }
]
EOF
H=$(tailscale status --json | python3 -c 'import json,sys; print(json.load(sys.stdin)["Self"]["DNSName"].rstrip("."))')
sudo tee /etc/rs-majula/admin.env >/dev/null <<EOF
RS_ADMIN_SECRET=<RS_ADMIN_SECRET>
RS_ADMIN_ORIGIN=https://$H:8150
RS_ADMIN_DATA=/var/lib/rs-admin
EOF
sudo chmod 600 /etc/rs-majula/admin.env

sudo tee /etc/systemd/system/rs-console.service >/dev/null <<'EOF'
[Unit]
Description=rs-majula staff console
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
User=rs
WorkingDirectory=/opt/rs-majula/current
EnvironmentFile=/etc/rs-majula/admin.env
StateDirectory=rs-admin
StateDirectoryMode=0700
ExecStart=/opt/rs-majula/current/rs-console --worlds /etc/rs-majula/admin-worlds.json --https true --log-format json
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now rs-console
sudo tailscale serve --bg --https=8150 http://127.0.0.1:8150     # HTTPS on the tailnet; the certificate comes on the first visit

# your account (asks for a password, 12+ characters). Must be your in-game name, and that
# player must already have staff level 1+; a world has to be up to check it.
sudo systemd-run --pty --quiet --collect -p User=rs -p EnvironmentFile=/etc/rs-majula/admin.env \
  /opt/rs-majula/current/rs-console --worlds /etc/rs-majula/admin-worlds.json user add <YourName> --role maintainer
echo "https://$H:8150"
```

Open that address on a device signed in to the tailnet, sign in, and scan the QR code with an authenticator app. Every sign-in after that asks for its six-digit code.

- Roles follow the game's staff levels. `trial` and `moderator` (1) kick, mute and ban, look players up and free stuck sessions, but change nobody's account. `admin` (2) can also reboot, broadcast, send stuck players home, reset passwords, restore items, roll saves back and change the hiscores. `maintainer` (3) can do everything, including managing staff accounts, changing players' stats and items, posting news and reloading scripts. Add staff the same way. Each one needs a tailnet invite plus an access rule to `tag:world:8150`, since only admins reach us-east today.
- Manage accounts with `rs-console user list | passwd | role <name> <role> | reset-2fa | disable | enable | remove` (same `sudo -u rs env ...` prefix). No restart is needed.
- A reboot from the console counts down in game, saves everyone, and exits the world. `Restart=always` then brings it back within 5 seconds.
- `/var/lib/rs-admin` holds the accounts, cases and their clips, the economy's circulation counts and the audit log (`audit.jsonl`), and the nightly console backup below copies it off the box (on DigitalOcean the Droplet backups cover it too). `journalctl -u rs-console -f` shows it live. Sessions are kept in memory, so restarting the console signs everyone out.

The account commands run as `rs` with the console's own `admin.env` (its `RS_ADMIN_DATA` folder and `RS_ADMIN_SECRET`) and worlds file, because `user add` asks a world whether the name is game staff. Without them, the account is written somewhere the console never reads, or can't be checked. To shorten them:

```bash
echo "alias rsa='sudo systemd-run --pty --quiet --collect -p User=rs -p EnvironmentFile=/etc/rs-majula/admin.env /opt/rs-majula/current/rs-console --worlds /etc/rs-majula/admin-worlds.json'" >> ~/.bashrc && source ~/.bashrc
rsa user add <Name> --role moderator
rsa user list
```

The console is served over HTTPS: `tailscale serve` gets a Let's Encrypt certificate for the box's `ts.net` name on the first visit. If that order fails, close every console tab before trying again. Each page load retries, and Let's Encrypt allows only 5 failures an hour.

**Console backup.** `/var/lib/rs-admin` isn't in the database dump, and on netcup no server backup covers it, so copy it nightly to the same bucket. On us-east, first paste db's rclone settings (`sudo cat /root/.config/rclone/rclone.conf` on db) into the same file. The backup holds staff password hashes and 2FA secrets, so keep the bucket private:

```bash
sudo apt install -y rclone
sudo mkdir -p /root/.config/rclone /var/backups
sudo nano /root/.config/rclone/rclone.conf     # paste, then Ctrl+O, Enter, Ctrl+X
sudo chmod 600 /root/.config/rclone/rclone.conf
sudo tee /usr/local/bin/admin-backup.sh >/dev/null <<'EOF'
#!/bin/sh
set -e
f=/var/backups/rs-admin-$(date +%F).tar.gz
tar -czf "$f" -C /var/lib rs-admin
rclone copy "$f" r2:rustcity-backups/admin/
rclone delete --min-age 30d r2:rustcity-backups/admin/
find /var/backups -name 'rs-admin-*.tar.gz' -mtime +14 -delete
EOF
sudo chmod 700 /usr/local/bin/admin-backup.sh
sudo tee /etc/systemd/system/admin-backup.service >/dev/null <<'EOF'
[Service]
Type=oneshot
ExecStart=/usr/local/bin/admin-backup.sh
EOF
sudo tee /etc/systemd/system/admin-backup.timer >/dev/null <<'EOF'
[Timer]
OnCalendar=*-*-* 04:15:00
Persistent=true

[Install]
WantedBy=timers.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now admin-backup.timer
sudo systemctl start admin-backup.service && sudo rclone ls r2:rustcity-backups/admin/
```

**Replays.** Each world records every session for 7 days (`RS_REPLAY_DAYS` in the world env to change it, `0` to stop), a few KB per minute of play, into `replays` / `replay_chunks` on db; the nightly dump above leaves `replay_chunks` out. The console plays them on each world's public `/replay` page, which is why the worlds file lists a `client` address per world.

### 4g. Maintainer tools and news

Maintainers get two more things in the console: **Stats and items** on each player's page (set stats, give or take items in the backpack or bank, move them), and a **News** page that posts to the website: written in Markdown, with images, GIFs and videos (up to 50 MB each) uploaded alongside. The worlds handle the first with nothing to set up: a logged-in player is changed live, a logged-out one through their save under a brief session claim, so they can't log in mid-change. News goes through `rs-web`'s own admin API, signed with the same `RS_ADMIN_SECRET`, which needs setting up once.

On **db**, let the website's login write news (skip the `GRANT`s if you set up `rs_web` after this section was added), then give `rs-web` the secret and its admin port. It listens on all interfaces, but ufw only lets tailnet traffic in, and the Tailscale rule above only lets us-east reach port 8190:

```bash
sudo -u postgres psql rs_majula <<'SQL'
GRANT INSERT, UPDATE, DELETE ON news_posts TO rs_web;
GRANT USAGE ON SEQUENCE news_posts_id_seq TO rs_web;
SQL
echo 'RS_ADMIN_SECRET=<RS_ADMIN_SECRET>' | sudo tee -a /etc/rs-majula/web.env >/dev/null
sudo sed -i 's#--log-format json$#--log-format json --admin-host 0.0.0.0 --admin-port 8190#' /etc/systemd/system/rs-web.service
# news images and videos: kept in /var/lib/rs-web/media, outside the release folder a deploy replaces
sudo sed -i 's#--admin-port 8190$#--admin-port 8190 --media-dir /var/lib/rs-web/media#' /etc/systemd/system/rs-web.service
grep -q '^StateDirectory=rs-web' /etc/systemd/system/rs-web.service || sudo sed -i 's#^EnvironmentFile=/etc/rs-majula/web.env$#&\nStateDirectory=rs-web#' /etc/systemd/system/rs-web.service
sudo systemctl daemon-reload && sudo systemctl restart rs-web
journalctl -u rs-web -n 20 --no-pager | grep -i 'admin api'   # expect "Admin API available at: http://0.0.0.0:8190"
echo "RS_ADMIN_WEB_URL=http://$(tailscale ip -4):8190"        # copy this line for us-east
```

In the Tailscale **Access controls**, make sure the `tag:world` rule includes `tag:db:8190` (the policy above already has it).

On **us-east**, paste the line the last command printed:

```bash
echo 'RS_ADMIN_WEB_URL=http://<db tailnet IP>:8190' | sudo tee -a /etc/rs-majula/admin.env >/dev/null
sudo systemctl restart rs-console
```

Uploads live only on db's disk in `/var/lib/rs-web/media`, not in the database dump. The nightly backup copies them to the bucket's media/ folder (Step 3).

Without the secret, `rs-web` keeps running with its admin API off and logs a warning. Without `RS_ADMIN_WEB_URL`, the console's News page says it can't reach the website.

### 4h. Shutting down and starting worlds

Maintainers can shut a world down from the console's **Worlds** page and turn it back on with **Start**. A shutdown counts down in game, saves everyone, then exits with code 3, which systemd is told not to restart. **Start** runs `systemctl start` for the world's unit, which a polkit rule allows the `rs` user for world units only. A fresh setup gets the exit code from the service file above and each world's `unit` from `admin-worlds.json`. Every us-east still needs the polkit rule, new or old, so run this once on **us-east**:

```bash
# systemd leaves a world off when it exits with code 3
sudo mkdir -p /etc/systemd/system/rs-world@.service.d
sudo tee /etc/systemd/system/rs-world@.service.d/stay-down.conf >/dev/null <<'EOF'
[Service]
RestartPreventExitStatus=3
SuccessExitStatus=3
EOF
sudo systemctl daemon-reload

# let the console's user (rs) start world units, and nothing else
sudo tee /etc/polkit-1/rules.d/50-rs-admin-worlds.rules >/dev/null <<'EOF'
polkit.addRule(function (action, subject) {
    if (action.id == "org.freedesktop.systemd1.manage-units" && subject.user == "rs" &&
        /^rs-world@[0-9]+\.service$/.test(action.lookup("unit")) && action.lookup("verb") == "start") {
        return polkit.Result.YES;
    }
});
EOF
sudo -u rs systemctl start --no-ask-password rs-world@10   # prints nothing: world 10 is already running

# give every world in the console's worlds file its unit (rs-world@<node>)
sudo python3 - <<'EOF'
import json
p = '/etc/rs-majula/admin-worlds.json'
worlds = json.load(open(p))
for w in worlds:
    w['unit'] = f"rs-world@{w['node']}"
json.dump(worlds, open(p, 'w'), indent=2)
EOF
grep -c '"unit"' /etc/rs-majula/admin-worlds.json   # expect 4, one per world

# the console reads the file only when it starts
sudo systemctl restart rs-console
```

The `grep` count must equal the number of worlds before the restart: a world without a `unit` shows "can't be started from the console" when you press **Start**. If the test line prints "Access denied", polkit is too old for `.rules` files (`pkaction --version` below 0.106).

A shut-down world comes back when the server itself reboots, since every enabled world starts at boot. To keep one off through a reboot, also run `sudo systemctl disable rs-world@N`, and `enable` it again once it's back. Worlds still on a build from before shutdowns ignore them and just reboot.

### 4i. Grafana Cloud on us-east and db

Grafana Alloy on us-east ships every `rs-world@<node>` journal and the worlds' metrics, plus the host's CPU, RAM and disk, to Grafana Cloud's free tier. Its config comes in the release as `grafana/config.alloy` and already lists worlds 10 to 13.

On grafana.com, open your stack: **Prometheus → Details** gives the remote write URL and username, **Loki → Details** the URL and username, and **Access Policies** makes a token with `metrics:write` and `logs:write`. Then on us-east:

```bash
sudo mkdir -p /etc/apt/keyrings
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update && sudo apt-get install -y alloy
sudo cp /opt/rs-majula/current/grafana/config.alloy /etc/alloy/config.alloy
sudo tee -a /etc/default/alloy >/dev/null <<'EOF'
GRAFANA_PROM_URL=<Prometheus remote write URL, ending /api/prom/push>
GRAFANA_PROM_USER=<Prometheus username>
GRAFANA_LOKI_URL=<Loki URL>/loki/api/v1/push
GRAFANA_LOKI_USER=<Loki username>
GRAFANA_CLOUD_TOKEN=<token>
EOF
sudo chmod 640 /etc/default/alloy
sudo systemctl enable alloy && sudo systemctl restart alloy
journalctl -u alloy -f      # no level=error lines after a minute
```

On **db**, run the same block with one change: its `cp` line copies `web.alloy` instead, which ships the `rs-web.service` journal, the website's metrics on `127.0.0.1:8160` (requests, response times, registrations) and the host. The `/etc/default/alloy` values are the same.

```bash
sudo cp /opt/rs-majula/current/grafana/web.alloy /etc/alloy/config.alloy
```

In Grafana, **Dashboards → New → Import** and upload `deploy/grafana/dashboard.json` from the repo, then pick the stack's Prometheus and Loki data sources at the top. It shows each world's tick time, players, connections and memory, both hosts, the logs, and a Website row (requests, response times, registrations and the website's logs). To update it later, import the new file again and choose to overwrite. The alerts are in Monitoring.

## Step 5: Connect the worlds to each other

The worlds share data two ways: the database on db (accounts, saves, session ownership, the heartbeat the website reads), reached over Tailscale; and an ether cluster of the 4 world nodes on us-east, which carries friends and private messages. **Login is gated on ether:** a world whose sidecar is down reports "login server offline".

- **Database (db):** accounts, saves, session ownership (`players.online_node` stops two worlds holding the same player), per-IP login failures, and each world's heartbeat in `world_status`, which the website reads for player counts.
- **Ether cluster:** each world spawns its own `rs-ether` sidecar from the release (`RS_ETHER_RELEASE`), named `world<node>@<RS_NODE_HOST>`. The sidecars mesh using `RS_CLUSTER_HOSTS` and the shared `RS_COOKIE`, and carry cross-world social features (friends, private messages). **Login is gated on ether:** a world whose sidecar is down reports "login server offline".

What has to be true for the mesh to form:

1. `RS_CLUSTER_HOSTS` lists all 4 nodes at us-east's Tailscale address, and `RS_NODE_HOST` is that same address (Step 4 fills both in).
2. `RS_COOKIE` is the same for all 4. Anyone holding it who can reach a node can run code on it, so treat it like a root password.
3. EPMD (4369) and ports 9100-9110 stay off the internet: the firewall only opens 443.

Check, from your PC:

```bash
ssh -t deploy@us-east "sudo journalctl -u 'rs-world@*' --since '10 min ago' | grep -i ether"
```

Check it end to end before opening the doors: register two accounts on the website, log one into world 1 and one into world 3, add each other as friends, and send a private message both ways. Then log out of world 1, log into world 2, and confirm the world-hop delay and that the save carried over.

## Step 6: Website, DNS records and TLS

nginx on db and us-east terminates HTTPS with one Cloudflare Origin Certificate and forwards to the local process: `rs-web` on db, and each world's HTTP port on us-east. The browser loads a world's page from `https://wN.rustcity.org`, and the web client then opens `wss://` back to that same host, so each world needs its own HTTPS name.

### 6a. Certificate (once)

In Cloudflare: **SSL/TLS → Origin Server → Create Certificate**, hostnames `rustcity.org` and `*.rustcity.org`, validity 15 years. Keep the page open: it shows the certificate and private key once. Then run this on **db**, and again on **us-east** (same certificate and key on both):

```bash
sudo apt install -y nginx
sudo rm -f /etc/nginx/sites-enabled/default
sudo mkdir -p /etc/ssl/cloudflare
sudo nano /etc/ssl/cloudflare/origin.pem   # paste the certificate, then Ctrl+O, Enter, Ctrl+X
sudo nano /etc/ssl/cloudflare/origin.key   # paste the private key, same keys to save
sudo chmod 600 /etc/ssl/cloudflare/origin.key

# Cloudflare's client certificate, so nginx only answers requests that came through Cloudflare
sudo curl -fsSo /etc/ssl/cloudflare/origin-pull-ca.pem https://developers.cloudflare.com/ssl/static/authenticated_origin_pull_ca.pem
```

Then in Cloudflare turn on **SSL/TLS → Origin Server → Authenticated Origin Pulls**. Cloudflare then presents that certificate on every request, and nginx refuses any request without it (6c). Turn it on before nginx's `ssl_verify_client on` goes live, or every request is refused.

### 6b. Website on db

The production world list lives on db at `/etc/rs-majula/worlds.json`, outside the repo, and every install copies it into the release (Step 4). `portOffset` is only used by the desktop client. On db:

```bash
sudo mkdir -p /etc/rs-majula
sudo tee /etc/rs-majula/worlds.json >/dev/null <<'EOF'
[
  { "id": 1, "region": "United States", "address": "https://w1.rustcity.org", "members": true,  "portOffset": 0 },
  { "id": 2, "region": "United States", "address": "https://w2.rustcity.org", "members": true,  "portOffset": 1 },
  { "id": 3, "region": "United States", "address": "https://w3.rustcity.org", "members": false, "portOffset": 2 },
  { "id": 4, "region": "United States", "address": "https://w4.rustcity.org", "members": false, "portOffset": 3 }
]
EOF
sudo cp /etc/rs-majula/worlds.json /opt/rs-majula/current/web/worlds.json
```

The website gets its own database login, `rs_web`. It reads news, hiscores and world status, registers players, files appeals and redeems password reset codes. For the last two it reads password hashes, sanctions and the moderation log entry behind a sanction, but it can't read saves, chat or anything else. On db, after the schema exists (Step 4's migrate):

```bash
openssl rand -hex 32   # RS_WEB_DB_PASS: save it with the other secrets
sudo -u postgres psql rs_majula <<'SQL'
CREATE ROLE rs_web LOGIN PASSWORD '<RS_WEB_DB_PASS>';
GRANT CONNECT ON DATABASE rs_majula TO rs_web;
GRANT USAGE ON SCHEMA public TO rs_web;
GRANT SELECT ON news_categories, news_posts, world_status, ranked_hiscores, _sqlx_migrations TO rs_web;
GRANT SELECT (name_hash, created_at, registration_ip) ON players TO rs_web;
GRANT INSERT (name_hash, display_name, password_hash, staff_mod_level, registration_ip) ON players TO rs_web;
-- news posted from the staff console
GRANT INSERT, UPDATE, DELETE ON news_posts TO rs_web;
GRANT USAGE ON SEQUENCE news_posts_id_seq TO rs_web;
-- appeals (/appeal) and password reset codes (/recover)
GRANT SELECT (id, display_name, password_hash, muted_until, banned_until, reset_code_hash, reset_code_until) ON players TO rs_web;
GRANT UPDATE (password_hash, reset_code_hash, reset_code_until) ON players TO rs_web;
GRANT SELECT, INSERT, UPDATE ON appeals TO rs_web;
GRANT SELECT (id, moderator_id, target_id, action, hours, reason, created_at) ON moderation_logs TO rs_web;
GRANT SELECT, INSERT, DELETE ON login_failures TO rs_web;
GRANT SELECT, INSERT, UPDATE ON recovery_requests TO rs_web;
-- the account page (/account) and the Message Centre (/messages)
GRANT SELECT, DELETE ON players TO rs_web;
GRANT SELECT ON login_logs, player_saves, save_history, hiscores, chat_logs, session_logs, wealth_events, snapshots TO rs_web;
GRANT SELECT (id, player_id, node_id, started_at, ended_at, duration_ms) ON replays TO rs_web;
GRANT SELECT (node_id) ON moderation_logs TO rs_web;
GRANT SELECT, INSERT, UPDATE (read_at) ON staff_messages TO rs_web;
GRANT SELECT, DELETE ON friends, ignores TO rs_web;
-- a player's hiscores ranks (/hiscorepersonal, /index_lite.ws)
GRANT SELECT ON hiscores_removed TO rs_web;
SQL
```

Migrations still run as `rs_majula` through `rs-server migrate`, so `rs-web migrate` won't work with this login. If a later migration adds a table the website reads, grant it the same way. On a running setup, update `web.env` below and `sudo systemctl restart rs-web`.

**On a website set up before appeals and password recovery**, add their grants once, on db. Until then `/appeal` and `/recover` fail with a database error. Grants are kept across restarts and releases:

```bash
sudo -u postgres psql rs_majula <<'SQL'
GRANT SELECT (id, display_name, password_hash, muted_until, banned_until, reset_code_hash, reset_code_until) ON players TO rs_web;
GRANT UPDATE (password_hash, reset_code_hash, reset_code_until) ON players TO rs_web;
GRANT SELECT, INSERT, UPDATE ON appeals TO rs_web;
GRANT SELECT (id, moderator_id, target_id, action, hours, reason, created_at) ON moderation_logs TO rs_web;
GRANT SELECT, INSERT ON login_failures TO rs_web;
SQL
```

**On a website set up before the account page and Message Centre**, add these grants once, on db. Until then, logging in on `/messages`, `/account`, `/appeal` or `/recover` fails with a server error, and so does looking up a player on the hiscores:

```bash
sudo -u postgres psql rs_majula <<'SQL'
GRANT DELETE ON login_failures TO rs_web;
GRANT SELECT, INSERT, UPDATE ON recovery_requests TO rs_web;
GRANT SELECT, DELETE ON players TO rs_web;
GRANT SELECT ON login_logs, player_saves, save_history, hiscores, chat_logs, session_logs, wealth_events, snapshots TO rs_web;
GRANT SELECT (id, player_id, node_id, started_at, ended_at, duration_ms) ON replays TO rs_web;
GRANT SELECT (node_id) ON moderation_logs TO rs_web;
GRANT SELECT, INSERT, UPDATE (read_at) ON staff_messages TO rs_web;
GRANT SELECT, DELETE ON friends, ignores TO rs_web;
GRANT SELECT ON hiscores_removed TO rs_web;
SQL
```

**Registration check keys.** In Cloudflare: **Turnstile → Add widget**, hostnames `rustcity.org` and `www.rustcity.org`, mode **Managed**, pre-clearance off. Copy its site key and secret key into `web.env` below. Without them `/create` has no person check; with only one, `rs-web` won't start.

On db, after the tables exist (the migrate step in Step 4). `RS_PEPPER` must match the worlds, or passwords made on the site won't work in game:

```bash
sudo mkdir -p /etc/rs-majula
sudo tee /etc/rs-majula/web.env >/dev/null <<'EOF'
RS_DB_HOST=localhost
RS_DB_NAME=rs_majula
RS_DB_USER=rs_web
RS_DB_PASS=<RS_WEB_DB_PASS>
RS_PEPPER=<RS_PEPPER>
RS_TURNSTILE_SITE_KEY=<Turnstile site key>
RS_TURNSTILE_SECRET=<Turnstile secret key>
EOF
sudo chmod 600 /etc/rs-majula/web.env

sudo tee /etc/systemd/system/rs-web.service >/dev/null <<'EOF'
[Unit]
Description=rs-majula website
After=network-online.target postgresql.service

[Service]
User=rs
WorkingDirectory=/opt/rs-majula/current
EnvironmentFile=/etc/rs-majula/web.env
ExecStart=/opt/rs-majula/current/rs-web --host 127.0.0.1 --port 8000 --root web --public-host rustcity.org --https true --real-ip-header cf-connecting-ip --log-format json
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload && sudo systemctl enable --now rs-web
curl -sI http://127.0.0.1:8000 | head -1   # expect HTTP/1.1 200
```

Trusting `cf-connecting-ip` is safe only because the firewall lets nothing but Cloudflare reach port 443.

`--log-format json` sends the website's log to the journal as one JSON line per event, which Alloy on db ships to Grafana Cloud (Step 4). The website also serves metrics on `127.0.0.1:8160`, which the firewall never exposes. `systemctl restart rs-web` lets open requests finish before it stops.

### 6c. nginx

On **both** servers, first refuse every hostname nginx doesn't serve. Another Cloudflare account pointed at your IP sends its own hostname, so it gets no TLS handshake at all:

```bash
sudo tee /etc/nginx/sites-available/default-reject.conf >/dev/null <<'EOF'
server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    ssl_reject_handshake on;
}
EOF
sudo ln -sf /etc/nginx/sites-available/default-reject.conf /etc/nginx/sites-enabled/
```

On db:

```bash
sudo tee /etc/nginx/sites-available/rustcity.conf >/dev/null <<'EOF'
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name rustcity.org www.rustcity.org;
    ssl_certificate     /etc/ssl/cloudflare/origin.pem;
    ssl_certificate_key /etc/ssl/cloudflare/origin.key;
    # only requests that came through Cloudflare (Authenticated Origin Pulls, 6a)
    ssl_client_certificate /etc/ssl/cloudflare/origin-pull-ca.pem;
    ssl_verify_client on;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/rustcity.conf /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

On us-east, one site per world. World `w` listens on local port `8079 + w`:

```bash
W="1 2 3 4"
echo 'map $http_upgrade $connection_upgrade { default upgrade; "" close; }' | sudo tee /etc/nginx/conf.d/websocket.conf
for w in $W; do
sudo tee /etc/nginx/sites-available/w$w.conf >/dev/null <<EOF
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name w$w.rustcity.org;
    ssl_certificate     /etc/ssl/cloudflare/origin.pem;
    ssl_certificate_key /etc/ssl/cloudflare/origin.key;
    ssl_client_certificate /etc/ssl/cloudflare/origin-pull-ca.pem;
    ssl_verify_client on;

    location / {
        proxy_pass http://127.0.0.1:$((8079 + w));
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection \$connection_upgrade;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$http_cf_connecting_ip;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/w$w.conf /etc/nginx/sites-enabled/
done
sudo nginx -t && sudo systemctl reload nginx
```

### 6d. DNS records (Cloudflare → DNS → Records)

In **Cloudflare** (not your server host): **DNS → Records → Add record**, once per row, each with **Proxied** on. Only A records are needed; Cloudflare serves IPv6 to visitors itself. Each IPv4 is the public `ipv4` of the server, from the netcup SCP or next to the Droplet in the DigitalOcean dashboard (not the `100.x` Tailscale address).

| Type | Name | IPv4 address |
| --- | --- | --- |
| A | `@` | db's public IPv4 |
| A | `www` | db's public IPv4 |
| A | `w1` | us-east's public IPv4 |
| A | `w2` | us-east's public IPv4 |
| A | `w3` | us-east's public IPv4 |
| A | `w4` | us-east's public IPv4 |

Step 7 later points `w1`-`w4` at edge with Proxied off. These proxied records are also the rollback if edge goes down (7i).

Check from your PC:

```bash
curl -sI https://rustcity.org | head -1          # HTTP/2 200
curl -sI https://w1.rustcity.org | head -1       # HTTP/2 302 (redirect to the client page)
```

Then open <https://rustcity.org>: the world select should list 4 worlds, online once each has sent a heartbeat.

### 6e. Cloudflare hardening

Three Cloudflare settings cover what nginx can't: HTTPS only, HSTS, and a rate limit on the website's database pages. On a setup that's already running, do 6a's Authenticated Origin Pulls toggle and certificate download first, then 6c's nginx blocks, so no request is refused along the way.

1. **SSL/TLS → Edge Certificates:** turn on **Always Use HTTPS**, set **Minimum TLS Version** to 1.2, and enable **HTTP Strict Transport Security (HSTS)** with Max Age 6 months, "Apply HSTS policy to subdomains" on, "No-Sniff header" on and Preload off. Browsers remember HSTS for the whole Max Age, so turn it on only once every hostname works over HTTPS.
2. **Security → WAF → Rate limiting rules → Create rule:** name it `website`, choose **Edit expression** and paste the expression below. Count by IP, allow **30 requests per 10 seconds**, action **Block** for 10 seconds. It covers only the pages that query Postgres, since normal pages load dozens of images, and leaves the `w1`-`w4` worlds alone because the game downloads its cache in a burst.

```
(http.host in {"rustcity.org" "www.rustcity.org"} and (starts_with(http.request.uri.path, "/hiscore") or starts_with(http.request.uri.path, "/index_lite") or starts_with(http.request.uri.path, "/news") or starts_with(http.request.uri.path, "/create")))
```

## Step 7: Game relay (edge)

Game traffic skips Cloudflare: `w1`-`w4` point at edge, an OVH VPS-1 in Vint Hill VA that terminates TLS and forwards to us-east over Tailscale. Cloudflare's proxy closes WebSockets when it restarts its servers; edge doesn't, and its IP is the only one players see.

### 7a. Order the VPS

On us.ovhcloud.com: **VPS → VPS-1** (2 vCores, 4 GB, unlimited traffic), location **US-East (Vint Hill)**, image **Ubuntu 24.04**. OVH emails a login link and a temporary password for the user `ubuntu`. From your PC:

```bash
ssh ubuntu@<edge-ip>   # asks you to change the temporary password, then disconnects
ssh ubuntu@<edge-ip>   # log back in with the new password
sudo -i                # become root for 7b
```

### 7b. Harden and join Tailscale

On edge, as root. If apt says a reboot is required, reboot, log back in as `ubuntu` and `sudo -i` before going on.

```bash
hostnamectl set-hostname edge
timedatectl set-timezone Etc/UTC
grep PRETTY_NAME /etc/os-release   # must say Ubuntu 24.04

apt update && apt full-upgrade -y && apt install -y unattended-upgrades curl nano

adduser --gecos "" deploy && usermod -aG sudo deploy   # pick a password; sudo asks for it

curl -fsSL https://tailscale.com/install.sh | sh
tailscale up --ssh --hostname=edge   # opens a login link to approve
```

In the Tailscale admin console: **Machines** → edge → ⋯ → **Edit ACL tags** → `tag:edge`. Then in **Access controls**, make three additions:

- `tagOwners`: copy the `"tag:world":` line and rename the copy to `"tag:edge":`, same owners.
- `acls`: add `{"action": "accept", "src": ["tag:edge"], "dst": ["tag:world:80"]}`, so edge reaches only the worlds' nginx on us-east.
- `ssh`: add `"tag:edge"` to the `dst` list of the rule that already lists `"tag:world"`.

From your PC, `ssh deploy@edge` must work before going on. Then on edge, as deploy, close public SSH and set the firewall:

```bash
printf 'PermitRootLogin no\nPasswordAuthentication no\n' | sudo tee /etc/ssh/sshd_config.d/00-hardening.conf >/dev/null
sudo sshd -t && sudo systemctl restart ssh

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on tailscale0
sudo ufw allow 41641/udp
sudo ufw allow 80,443/tcp
sudo ufw --force enable
sudo ufw status
```

From your PC, `ssh -o ConnectTimeout=5 ubuntu@<edge-ip>` should now time out.

### 7c. Certificate

edge uses a Let's Encrypt certificate, issued through Cloudflare's DNS API, so it exists before any record points at edge and renews on its own. In Cloudflare: **My Profile → API Tokens → Create Token → Edit zone DNS → Use template**, Zone Resources: Include → Specific zone → `rustcity.org`. On edge, with that token:

```bash
sudo apt install -y nginx certbot python3-certbot-dns-cloudflare
sudo mkdir -p /etc/letsencrypt
echo 'dns_cloudflare_api_token = <TOKEN>' | sudo tee /etc/letsencrypt/cloudflare.ini >/dev/null
sudo chmod 600 /etc/letsencrypt/cloudflare.ini
sudo certbot certonly --cert-name worlds --dns-cloudflare --dns-cloudflare-credentials /etc/letsencrypt/cloudflare.ini \
  -d w1.rustcity.org -d w2.rustcity.org -d w3.rustcity.org -d w4.rustcity.org \
  --agree-tos -m contact@rustcity.org --non-interactive --deploy-hook "systemctl reload nginx"
```

### 7d. nginx on edge

nginx on edge terminates TLS, puts the player's address in `X-Real-IP` and keeps its connections to us-east open between requests. Each player holds 2 connections, so the worker limit goes up from Ubuntu's 768. On edge:

```bash
sudo tee /etc/nginx/conf.d/00-limits.conf >/dev/null <<'EOF'
# New WebSockets per address: 10 at once, then 1 a second. Other requests: 60 at once, then 10 a second.
map $http_upgrade $ws_addr { default $binary_remote_addr; "" ""; }
limit_req_zone $ws_addr zone=wsnew:10m rate=1r/s;
limit_req_zone $binary_remote_addr zone=req:10m rate=10r/s;
limit_req_status 429;
client_header_timeout 10s;
EOF
sudo tee /etc/nginx/conf.d/edge.conf >/dev/null <<'EOF'
map $http_upgrade $connection_upgrade { default upgrade; "" ""; }
limit_conn_zone $binary_remote_addr zone=perip:10m;

upstream useast {
    server USEAST_TS:80;
    keepalive 32;
}

server {
    listen 80 default_server;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}

server {
    listen 443 ssl;
    server_name w1.rustcity.org w2.rustcity.org w3.rustcity.org w4.rustcity.org;
    ssl_certificate     /etc/letsencrypt/live/worlds/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/worlds/privkey.pem;
    limit_conn perip 32;
    limit_req zone=wsnew burst=10 nodelay;
    limit_req zone=req burst=60 nodelay;

    location / {
        proxy_pass http://useast;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
    }
}
EOF
sudo rm -f /etc/nginx/sites-enabled/default
sudo sed -i "s/USEAST_TS/$(tailscale ip -4 us-east)/" /etc/nginx/conf.d/edge.conf
sudo sed -i 's/worker_connections 768;/worker_connections 8192;/' /etc/nginx/nginx.conf
sudo sed -i '/^worker_processes/a worker_rlimit_nofile 20000;' /etc/nginx/nginx.conf
grep -E 'worker_(connections|rlimit)' /etc/nginx/nginx.conf   # expect 8192 and 20000
sudo nginx -t && sudo systemctl reload nginx
```

A game WebSocket still gets its own connection (`Connection: upgrade`); only page and cache requests share the kept-open ones. Each request carries its own `X-Real-IP`, so players' addresses never mix.

OVH's filter only stops packet floods, so `00-limits.conf` limits how fast each address can connect. A login opens 2 WebSockets, so players stay well under the limits; anything over them gets `429`. The world's own per-address limits (2 game connections, 5 wrong passwords a minute) still apply behind edge, because it gets the player's address from `X-Real-IP`.

### 7e. us-east: vhosts for edge

On us-east, one port-80 vhost per world that answers only edge. Port 80 is open on the tailnet only (ufw), and the worlds already read `X-Real-IP` (`--real-ip-header x-real-ip`):

```bash
EDGE=$(tailscale ip -4 edge)
for w in 1 2 3 4; do
sudo tee /etc/nginx/sites-available/w$w-edge.conf >/dev/null <<EOF
server {
    listen 80;
    server_name w$w.rustcity.org;
    allow $EDGE;
    deny all;

    location / {
        proxy_pass http://127.0.0.1:$((8079 + w));
        proxy_http_version 1.1;
        proxy_set_header Upgrade \$http_upgrade;
        proxy_set_header Connection \$connection_upgrade;
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$http_x_real_ip;
        proxy_read_timeout 1h;
        proxy_send_timeout 1h;
    }
}
EOF
sudo ln -sf /etc/nginx/sites-available/w$w-edge.conf /etc/nginx/sites-enabled/
done
grep -H allow /etc/nginx/sites-available/w*-edge.conf   # expect 1 allow line per file, edge's address
grep -E 'worker_(connections|rlimit)' /etc/nginx/nginx.conf
```

us-east's nginx carries the same 2 connections per player. If the last grep shows `worker_connections 768;` and no `worker_rlimit_nofile`, run 7d's two `worker` sed lines here too. Then:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Step 6's port-443 vhosts and ufw rules stay as they are: they serve the worlds through Cloudflare if edge is ever down (7i).

### 7f. Test before DNS

On edge, the Tailscale hop and the world behind it:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: w1.rustcity.org' http://$(tailscale ip -4 us-east)/   # expect 302
tailscale ping us-east                                                                                 # expect "via <ip>:41641", not "via DERP"
```

From your PC, the whole path through edge for all 4 worlds:

```bash
for w in 1 2 3 4; do curl -s -o /dev/null -w "w$w %{http_code}\n" --resolve w$w.rustcity.org:443:<edge-ip> https://w$w.rustcity.org/; done   # expect 302 four times
```

The worlds answer only GET, so `curl -I` (a HEAD request) gets 400 even when everything works.

The connection limit, from your PC. curl sends no real WebSocket key, so the world drops these (`502`) until the limit turns them away (`429`). Wait 10 seconds before logging in.

```bash
for i in $(seq 15); do curl -s -o /dev/null -w '%{http_code} ' --resolve w1.rustcity.org:443:<edge-ip> -H 'Connection: Upgrade' -H 'Upgrade: websocket' https://w1.rustcity.org/; done; echo   # expect 502s, then 429s near the end
```

### 7g. DNS: point the worlds at edge

In Cloudflare → **DNS → Records**, for each of `w1`-`w4`: **Edit** → IPv4 address = edge's public IPv4 → Proxy status off (**DNS only**, grey cloud) → TTL **1 min** → **Save**. Delete any AAAA records for those names. `@` and `www` stay Proxied.

The 1-minute TTL means a later change, such as the rollback in 7i, reaches players within about a minute. Log in on a world and check the staff console's login log shows your own address.

### 7h. OVH Edge Network Firewall

OVH's anti-DDoS steps in once it detects an attack; this firewall drops everything else at OVH's edge all the time. It is stateless and IPv4-only, and checks rules from priority 0 up, stopping at the first match. First, on edge, pin time sync to one server and look up the values the rules need:

```bash
sudo sed -i 's/^#\?NTP=.*/NTP=216.239.35.0/' /etc/systemd/timesyncd.conf
sudo systemctl restart systemd-timesyncd
sysctl net.ipv4.ip_local_port_range   # expect 32768 60999: where replies to edge's own connections arrive
sysctl net.ipv4.tcp_syncookies        # expect 1: Linux SYN cookies on
resolvectl dns                        # the IPv4 DNS servers on the public link; ignore tailscale0
```

Then in the OVH control panel: **Network → Public IP Addresses** → ⁝ next to edge's IP → **Configure Edge Network Firewall**. Blank cells stay blank, and Fragments stays unchecked on every rule:

| Priority | Mode | Protocol | Source IP | Source port | Destination port | TCP status |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Authorise | TCP |  |  | 32768-60999 | ESTABLISHED |
| 1 | Authorise | TCP |  |  | 443 | None |
| 2 | Authorise | TCP |  |  | 80 | None |
| 3 | Authorise | UDP |  |  | 41641 |  |
| 4 | Authorise | UDP | first DNS server from `resolvectl` | 53 |  |  |
| 5 | Authorise | UDP | 216.239.35.0 | 123 |  |  |
| 6 | Authorise | UDP |  | 3478 |  |  |
| 7 | Authorise | ICMP |  |  |  |  |
| 8 | Authorise | UDP | second DNS server, if there is one | 53 |  |  |
| 19 | Refuse | IPv4 |  |  |  |  |

Rule 0 lets in replies to edge's own connections (apt, certbot, Tailscale); rules 4-6 and 8 let in replies to DNS, time sync and Tailscale's connection checks. DNS and time sync are pinned to their servers so amplification floods from ports 53 and 123 are dropped. OVH can't SYN-proxy: SYN floods are handled by its anti-DDoS once detected and by Linux SYN cookies on edge.

Turn the firewall **on**, then on edge:

```bash
sudo apt update                                          # must finish without errors
tailscale ping us-east                                   # expect "via <ip>:41641", not "via DERP"
timedatectl timesync-status | grep -E 'Server|Offset'   # expect 216.239.35.0 and an offset of a few ms
```

### 7i. If edge goes down

edge holds no game data, so losing it costs nothing but the route. To put the worlds back on Cloudflare: in Cloudflare → **DNS → Records**, set each of `w1`-`w4` back to us-east's public IPv4 with **Proxied** on. Step 6's port-443 vhosts on us-east serve them as before, and players follow within about a minute.

An uptime check on `https://w1.rustcity.org/` (Grafana or UptimeRobot) alerts you when edge stops answering. A replacement relay is 7a-7h on a new box, then 7g pointing at its IP.

## Product deployment plan

Launch in four gated phases. No dates are set yet; each phase ends only when its gate passes.

1. Fix the code blockers.
2. Stand up the infrastructure.
3. Run a closed beta on all 4 worlds.
4. Open registration.

Phase 1 is all code work on your machine; nothing needs buying until its gate passes.

## Operations

Routine work once everything is live: shipping releases, watching health, and the security rules that stay in force.

### Release process (every update after launch)

1. Merge to `main` and wait for CI to pass on rev 289. Pick a release name, e.g. `V=v0.1.14`.
2. Run Step 4's **Build on your PC** (4b), **Build the ether release** (4c) and **Install the release** (4d) blocks with the new `V`, but leave out the final `ln -sfn` so nothing switches yet.
3. If the release adds migrations, apply them first, on us-east. Old worlds keep running on the new schema, so every migration must be backward compatible:

   ```bash
   sudo systemd-run --pipe --wait -p User=rs -p WorkingDirectory=/opt/rs-majula/releases/$V \
     -p EnvironmentFile=/etc/rs-majula/common.env /opt/rs-majula/releases/$V/rs-server migrate
   ```
4. Switch db and us-east to the new release (the first line on both):

   ```bash
   sudo ln -sfn /opt/rs-majula/releases/$V /opt/rs-majula/current
   sudo cp /opt/rs-majula/current/grafana/config.alloy /etc/alloy/config.alloy && sudo systemctl reload alloy     # us-east only
   sudo cp /opt/rs-majula/current/grafana/web.alloy /etc/alloy/config.alloy && sudo systemctl reload alloy        # db only
   sudo systemctl restart rs-web     # db only
   sudo systemctl restart rs-console   # us-east only (signs staff out of the console)
   ```
5. Restart the worlds onto it, one at a time so a members and a free world stay up. Either use the staff console (Worlds, tick the world, Reboot, 5 min; the Stagger option spaces several worlds apart), or log in as staff and type `::slowreboot 300` (players get a 5-minute countdown, then systemd restarts the world), or from the shell (no countdown, everyone saved and logged out):

   ```bash
   sudo systemctl restart rs-world@10
   ```
6. Watch until all 4 show online on the world select:

   ```bash
   systemctl status 'rs-world@*' --no-pager
   journalctl -u 'rs-world@*' -f
   ```

**Rollback:** point `current` back at the previous release and restart. Migrations are additive, so the schema needs no rollback. Restore the database (Step 3) only for data corruption.

```bash
ls /opt/rs-majula/releases                                   # pick the previous one
sudo ln -sfn /opt/rs-majula/releases/<previous> /opt/rs-majula/current
sudo systemctl restart 'rs-world@*' rs-console                # us-east
sudo systemctl restart rs-web                               # db
```

### Monitoring

| What | How | Alert when |
| --- | --- | --- |
| Website and each world page | External uptime checker on <https://rustcity.org> and `w1` to `w4` | Down for 2 minutes |
| World and website liveness | Grafana alert on `up{job=~"rs-server\|rs-web"}` | Below 1 for 2 minutes |
| Tick lag | Grafana alert on `increase(rs_tick_overruns_total[5m])` (ticks over 600ms) | Over 5 |
| Errors | Grafana alert on the Loki query `sum(count_over_time({job=~"rs-server\|rs-web", level="ERROR"}[5m]))` | Over 0 |
| Crashes | `journalctl` + systemd restart counter (`systemctl show rs-world@10 -p NRestarts`) | Restart count rises |
| Host CPU, RAM, disk | Alloy host metrics on the Grafana dashboard, for us-east and db | Disk over 80%, a world core pinned at 100% |
| Backups | The backup timer writes a success marker; check its age | No fresh backup for 26 hours |

Cap log size so logs can't fill the disk, and check a world's health by hand (the first three lines on db and on us-east; the rest where marked):

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
printf '[Journal]\nSystemMaxUse=2G\n' | sudo tee /etc/systemd/journald.conf.d/size.conf
sudo systemctl restart systemd-journald

# health checks
systemctl show rs-world@10 -p NRestarts                     # crash count
ls -l /var/backups/.last-success                            # db: last good backup
sudo -u postgres psql rs_majula -c "SELECT node_id, players, updated_at FROM world_status ORDER BY node_id;"   # db
```

### Security notes

- The repo's `.keys/classic/private.pem` is public, so us-east's install runs `patch.py` on every release: it writes a fresh 1024-bit key and patches that release's `public/289/client.js` to match. The key never leaves the server, so never copy it off or commit it. The desktop Java client keeps the repo key and can't log in. It also gives each browser its own login id, which the staff console uses to link accounts played from the same browser.
- Release builds turn off auto-register and its free staff level. Register your account on the website, then give it staff level 3 (maintainer; 1 is moderator, 2 is admin) on db:

  ```bash
  sudo -u postgres psql rs_majula -c "UPDATE players SET staff_mod_level = 3 WHERE lower(display_name) = lower('YourName');"
  ```
- The website sends `nosniff`, a referrer policy and `frame-ancestors 'self'`, so no other site can frame its pages. Each world's client page can only be framed by the website (`--site-origin`), and its WebSockets only accept pages that world served, so a copy of the client on another site can't connect.
- Once a month, compare [Cloudflare's IP ranges](https://www.cloudflare.com/ips/) with the ufw rules (and DigitalOcean's cloud firewall 443 rule, if you use it). If Cloudflare added a range, re-run the ufw loop on both servers, which skips the rules it already has, and on DigitalOcean add it to the cloud firewall too.
- The staff console and the worlds' admin APIs are never on the internet: the console is reachable only over the tailnet, and the admin APIs only on `127.0.0.1`. Console accounts are separate from game accounts, need an authenticator app, and lock for 15 minutes after 5 wrong passwords.
- Never pass secrets as flags. The env files are mode 600 and root-owned.

## Costs

On DigitalOcean, expect about $235 a month plus roughly $10-15 a year for the domain. Server and backup prices are from [DigitalOcean's pricing page](https://www.digitalocean.com/pricing/droplets) as of today; the domain and Spaces figures are approximate, from memory.

| Item | Cost |
| --- | --- |
| `.org` domain at Porkbun (WHOIS privacy included) | \\\~$10-15 / year |
| Cloudflare DNS, proxy, origin certificate | Free |
| db (Basic, 2 vCPU, 4 GB) | $24 / month |
| us-east (4 vCPU, 4 GB, Atlanta) | Your plan's price (see the Droplet page) |
| Weekly Droplet backups | 20% of each Droplet's price |
| DigitalOcean Spaces for database dumps | \\\~$5 / month |
| Tailscale (personal plan) | Free |
| Grafana Cloud (free tier: metrics, logs, alerts) | Free |

On netcup, the two root servers' monthly prices (in netcup's customer panel) replace the db, us-east and Droplet backup rows. netcup has no server backups to pay for, and the R2 bucket for the nightly backups is free up to 10 GB.

The game relay (Step 7) adds an OVH VPS-1: about $4.54/month at OVH's US list price, which assumes 12 months paid upfront.
