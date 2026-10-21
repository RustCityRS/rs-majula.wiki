# Overview

Moderators and admins get two things: a console account, and a Tailscale connection that reaches the console's port on us-east and nothing else. They never get a shell, a database login, a secret or a deploy step. Only a maintainer touches the machines.

- **Everything goes through the console.** It never hands out database access. It calls each world's admin API, which is signed with a secret only the console and the worlds hold, and both check the role on every request. Hiding a button doesn't stop anyone: the server refuses the request.
- **Every action is audited**, sign-ins included, in an append-only log. On the Audit log page, staff see their own entries and those of staff at or below their level, but not what staff above them did. They see sign-in addresses only for their own entries and staff below them.
- **The steps below are run by a maintainer.** The new staff member never runs a command on a server.

## What each role can do

Pick the lowest role that covers the job. Nobody can act on someone at or above their own level, or see their sessions and logs.

| What | Trial | Moderator | Admin | Maintainer |
| --- | --- | --- | --- | --- |
| Look players up, read chat, reports, timelines, linked accounts, replays, live view | Yes | Yes | Yes | Yes |
| Open and work cases, triage reports | Yes | Yes | Yes | Yes |
| Kick, mute | Mutes up to 48 h | Yes | Yes | Yes |
| Ban, lift mutes and bans, sanction linked accounts, bulk dismiss, decide appeals | No | Yes | Yes | Yes |
| Free a stuck session | Yes | Yes | Yes | Yes |
| Send a stuck player home, issue password reset codes | No | No | Yes | Yes |
| Restore items, roll saves back (one account or a ring) | No | No | Yes, with an open case | Yes |
| Reboot worlds, broadcast, maintenance mode, schedules | No | No | Yes | Yes |
| Hide or remove hiscore entries, change what the economy tracks, edit canned texts | No | No | Yes | Yes |
| Set players' stats and items, move them | No | No | No | Yes |
| Reload scripts, post news, manage staff accounts | No | No | No | Yes |

In the game, the matching staff level gives moderators `::mute`, and admins also `::kick`, `::ban`, `::tele` and `::setvis`. In-game `::mute` doesn't have the console's 48-hour trial limit, since the game only sees level 1.

## Step 1 (maintainer): set their game staff level

The console only takes game staff, so do this first. Have them register their game account on the website and send you the exact name.

| Console role | Game staff level |
| --- | --- |
| Trial or Moderator | 1 (player moderator, still on the hiscores) |
| Admin | 2 (Jagex moderator, off the hiscores) |
| Maintainer | 3, never given to moderators or admins |

On db (`ssh deploy@db`), with their name and level:

```bash
sudo -u postgres psql rs_majula -c "UPDATE players SET staff_mod_level = 1 WHERE lower(display_name) = lower('TheirName');"
```

It should print `UPDATE 1`. If they're logged in, it takes effect at their next login.

## Step 2 (maintainer): create their console account

Do it in the console, not on the server: **Staff**, then **Add account**.

1. Name: their game name. The console asks a world whether that player is staff, so a world must be up. It refuses anyone at level 0.
2. Role: Trial, Moderator or Admin, matching the level from Step 1.
3. Password: a temporary one, 12 or more characters, not containing their name.
4. Confirm with your own password and a fresh authenticator code.

Send the temporary password to them over a private channel, separately from the console address. They change it on the **Account** page at their first sign-in. The authenticator is set up at that sign-in too, so you never see their 2FA secret.

## Step 3 (maintainer): let them reach the console, and only the console

The console is only on the tailnet, at us-east port 8150. Staff join the tailnet as plain members, and the policy lets them reach that one port.

1. Tailscale admin console, **Users**, **Invite users**: their email, role **Member**. Never Admin, Network admin, IT admin or Owner: the existing rules give `autogroup:admin` every port and SSH on both servers.
2. **Access controls**: add them to a staff group, one rule for port 8150, and tests that make Tailscale refuse a policy that lets them reach anything else. Merge this into the existing policy, keeping its other rules:

```json
{
  "groups": {
    "group:staff": ["them@example.com"]
  },
  "acls": [
    // staff: the console on us-east, nothing else
    {"action": "accept", "src": ["group:staff"], "dst": ["tag:world:8150"]}
  ],
  "tests": [
    {
      "src": "them@example.com",
      "accept": ["tag:world:8150"],
      "deny": ["tag:world:22", "tag:world:8280", "tag:world:8180", "tag:db:22", "tag:db:5432", "tag:db:8190"]
    }
  ]
}
```

Don't add `group:staff` to the `ssh` section. Turn on **Device approval** under Settings, so each device they add waits for you.

3. Send them the console address from the deploy, `http://us-east.<tailnet>.ts.net:8150`.

## Their first sign-in (staff member)

1. Accept the Tailscale invite, install Tailscale on the computer you'll moderate from, and sign in with the invited email. Wait for the maintainer to approve the device.
2. Open the console address exactly as you were given it. An IP address or another name fails the sign-in check.
3. Sign in with your game name and the temporary password.
4. Scan the QR code with an authenticator app (Google Authenticator, 1Password, Aegis). From then on, every sign-in asks for its six-digit code.
5. Go to **Account** and change your password.

Five wrong sign-ins lock the account for 15 minutes. Sessions end after 30 minutes idle or 12 hours, and whenever the console restarts. Never share your sign-in: every action is recorded under your name.

## What they never get

If a task seems to need one of these, a maintainer does it.

- SSH or Tailscale SSH to db or us-east, or the `deploy` login.
- A Tailscale role above Member, or any other port on the tailnet.
- A Postgres login of any kind, including `rs_web`. No console page needs one.
- `RS_ADMIN_SECRET`, the website's or database's passwords, or any `/etc/rs-majula` file.
- The worlds' admin APIs (ports 8280 and up, loopback only) or the website's admin API.
- GitHub write access, release builds, the Release Runbook steps, Cloudflare, DigitalOcean or Grafana.
- Game staff level 3, or the Maintainer console role.

## Changes and offboarding (maintainer)

Every change on the Staff page signs that person out everywhere and asks for your password and a fresh code.

| Change | Do |
| --- | --- |
| Trial to Moderator | Staff page, **Role**. The game level stays 1. |
| Moderator to Admin | Set game level 2 (Step 1), then **Role**: Admin. |
| Admin to Moderator | **Role** first, then set game level 1. |
| Forgotten password | **Password**: set a temporary one and send it privately. |
| Lost authenticator | **Reset 2FA**: they scan a new code at their next sign-in. |
| Lost or stolen device | **Disable**, remove the device in Tailscale, then reset both the password and 2FA before you **Enable** again. |

When someone leaves, do all of this the same day, in this order:

1. Console: **Disable** their account. It ends their sessions at once and keeps their name on the audit log. Use **Remove** only for a mistaken account.
2. Tailscale: remove them from `group:staff` and the tests, then remove the user, which removes their devices.
3. Game: on db, set `staff_mod_level = 0` (Step 1's command), then kick them from the console if they're online, since the level changes at their next login.
