# Setup

[[← Porting guide|Porting-Guide]]

## Repos and branch

- **rs-majula** (this repo). The 647 work happens on `feature/647-support` (PR #16).
- **rs-compiler**: `runec`, the RuneScript compiler and linter. Use the version that matches
  `rs-runec` in `Cargo.lock`.
- **The 647 client**: the Java client, for in-client checks and recordings.

Build and run as the [README](https://github.com/RustCityRS/rs-majula#quick-start) says. The
revision comes from the `REV` environment variable. `.cargo/config.toml` sets it to `647`; use
`REV=289` or `REV=225` to build the older revisions.

## Where things are

| Path | What it holds |
|---|---|
| `content/289/scripts/runescript/` | the 289 content we port from: scripts, configs |
| `content/647/scripts/runescript/` | 647 server scripts and configs (ours) |
| `content/647/scripts/clientscript/`, `globalscript/` | client scripts, and client logic the server reuses |
| `content/647/scripts/globalscript/_unpack/all.*` | cache 786's configs, unpacked. Leave the cache's own keys alone; server-only keys go on these sections (see [RuneScript](Porting-RuneScript)) |
| `content/647/maps/` | map squares: `m` terrain, `l` locs (`level x z: id shape angle`), `n` npc spawns |
| `content/647/pack/*.pack` | name ↔ id registries for every config type |
| `content/647/interfaces/` | interfaces, with named components |
| `docs/` | design notes per feature, and the verification ledger |

## Everyday commands

```sh
REV=647 cargo test -p rs-test --test <suite>          # one headless suite
REV=647 cargo test -p rs-test --no-fail-fast          # every suite
runec lint --source content/647/scripts/runescript --pack content/647/pack
cargo run -p rs-server                                # a world, then log in with the 647 client
```

The full gate list is on [[Testing|Porting-Testing]].

## Reference material

- **Cache 786**: unpacked under `content/647/`. The OpenRS2 archive has the same cache, and the
  CRC gate test checks ours against it.
- **The RuneScape Wiki as of about May 2011**: we run a local MediaWiki copy. Use each page's
  revision date, never the live wiki.
- **The Wayback Machine** for pages and blogs from 2010-11.
- **Dated YouTube recordings**: see [[Recordings|Porting-Recordings]].
- **Void** (a rev-634 server, 2010). Useful for ids and structure, often wrong on small details.
- **289**: the starting point, never the authority on 2011.
