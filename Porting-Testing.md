# Testing

[[← Porting guide|Porting-Guide]]

Every change gets a headless test that fails before it and passes after it, and a check in the
real client.

## Headless tests (rs-test)

1. **Pick a suite.** Add a case to `rs-engine/rs-test/tests/<area>.rs`, or start a new file.
2. **Load the shared engine.** `runner::on_loaded_engine(|engine| ...)` gives every test in the
   binary the same loaded world.
   - Take a static `Mutex` at the top of each test so cases in one suite take turns.
   - Call `engine.harness_reset()`.
3. **Set the scene.** Use `harness_login`, set the vars and stats you need, put items in
   inventories, and `harness_telejump` the player to a walkable tile.
4. **Act as the client does.** Send the real client packets (an op on a loc, npc or item) and
   `engine.cycle()` tick by tick.
5. **Assert what 2011 shows**: the exact game message or dialogue text, the item, the var, the
   loc's form. Also check that `engine.script_errors` is empty.
6. **Run it red, then green:**
   `REV=647 cargo test -q -p rs-test --test <suite>`.

### Keep tests deterministic

- **Test the trigger, not the dice.** If a test needs an npc dead, set its life points and
  defence low enough that the first hit lands. If the player must survive, protect them. One run
  in fifty failing is still a failing test.
- **Don't leak state between tests.** A suite shares one engine, so state from earlier tests
  (vars, timers, who is fighting whom) leaks forward.
  - `harness_reset` gives npcs fresh vars.
  - A test that passes alone but fails in the whole suite is leaking state somewhere.

## Gates before every push

```sh
cargo fmt --all --check
REV=647 cargo clippy --workspace --all-targets -- -D warnings -A clippy::nonminimal_bool -A clippy::vec_init_then_push
REV=289 cargo check --workspace
REV=225 cargo check --workspace
REV=289 cargo test -q -p rs-protocol
runec lint --source content/647/scripts/runescript --pack content/647/pack
REV=647 cargo test -p rs-pack --release --no-fail-fast -- --include-ignored   # includes the CRC gate
REV=647 cargo test -q -p rs-protocol --test wire_647
REV=647 cargo test -q -p rs-test --no-fail-fast
```

- **During a step**, run only the suites you touched. Run the full list once per push.
- **CI stops at the first failing test binary.** Reproduce CI failures locally with
  `--no-fail-fast`.
- **The CRC gate's known-difference list is exact.** When a known group starts matching cache
  786, remove it from the list.

## In the client

1. Start a world and log in with the 647 client.
2. **Drive it by action**: an option on a named npc, loc or item, a button by interface and
   component. Hovering the mouse over the screen to find targets is slow and flaky.
3. **Check the state itself**: the inventory, the open interface, the right-click menu, the chat
   lines. A screenshot alone can be stale.
4. Record the run (see [[Media and review|Porting-Media-and-Review]]).
