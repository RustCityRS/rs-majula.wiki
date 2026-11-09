# Git and PRs

[[← Porting guide|Porting-Guide]]

## Steps

1. **Sync before you start, and again before you push:**
   ```sh
   git fetch origin
   git rebase origin/feature/647-support
   ```
   Others push to the branch too.
2. **One item per commit.** One quest, one shop, one fix.
3. **Write the message plainly.**
   - Subject: `feat: ...`, `fix: ...` or `test: ...`, naming what the game does now. For example,
     `feat: Elvarg fights on her own skeleton and gives her head, as 2011's`.
   - Body: what changed, why 2011 needs it, and the sources (cache ids, wiki page and date,
     recording id and second).
   - No co-author or tool attribution lines.
4. **Leave other revisions alone.**
   - 647 engine or protocol changes go behind `#[cfg(since_647)]`, with the old path under
     `#[cfg(before_647)]` exactly as upstream has it.
   - When in doubt, diff against `origin/main`.
5. **Run the gates** on [[Testing|Porting-Testing]].
   - Config or pack changes also need the CRC gate.
   - Every gate must be green, or failing only where the base fails too: run the same test on
     the base commit to show it.
6. **Push** to `feature/647-support`.

## When someone else's push breaks a test

Fix it, or find who owns the fix. Then comment on the PR, tagging the author, with:
- **the cause**: which commit, and why it breaks the test;
- **the fix**: the commit, or what is needed;
- **who owns it**.

Keep it short and factual.

## Don'ts

- Don't push without the gates.
- Don't rewrite shared history.
- Don't commit scratch files, downloaded videos or derived cache output.
