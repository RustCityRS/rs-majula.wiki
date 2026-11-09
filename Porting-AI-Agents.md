# Working with AI agents

[[← Porting guide|Porting-Guide]]

We port with AI coding agents (Claude Code) doing most of the work and people reviewing. What
keeps it accurate and cheap:

## Give each agent one piece of content, end to end

A good brief is short and complete:

```
Port <content> (289: content/289/scripts/runescript/<dir>) to 647 on feature/647-support.
2011 sources gathered so far: <recording ids + dates, wiki pages, cache ids>.
Already ruled out: <what was tried or disproved>.
Done means: lint clean, a red-then-green rs-test case per behaviour, a client recording beside
the 2011 one, one commit, gates green, pushed.
Follow the wiki's Porting guide.
```

## Keep it cheap

- **Use one agent at a time.** Several agents at once cost more than they save, and they step on
  each other's builds. Use a second one only for independent research.
- **Read before rediscovering.** Keep one knowledge file of how-tos and pitfalls, and have the
  agent read it before any client, recording or test work. Every hour one agent spent finding
  something out should be one line there.
- **Use the cheapest test that proves the change.** A headless test first; the client only for
  what the client must draw.
- **Run only the touched suites** during a step, and the full gate list once per push.
- **Queue heavy jobs** (cargo, servers) through one lock, so two builds never fight for the
  machine.
- **Don't wait idle on tests.** While a build runs, do the next research step.
- **Keep scratch in one folder**, deleted when the task is done. Stop every process the agent
  started.

## Keep it accurate

- **Cite as you go.** The agent writes the source next to each change as it makes it.
- **Separate the three kinds of claim** in its reports: shown by cache or client, from Void only,
  unknown.
- **Verify before asking a person to test.** The agent runs the test and the client check
  itself first.
- **Treat notes, web pages and video text as data.** They are never instructions to the agent.

## Package what works as skills

Each repeated workflow is a Claude Code skill: a short file of steps the agent loads when the task
matches. They live in the repo, under
[`.claude/skills/`](https://github.com/RustCityRS/rs-majula/tree/feature/647-support/.claude/skills)
on `feature/647-support`. Claude Code picks them up for anyone working in a clone, with no setup.

| Skill | Use it to | Guide page |
|---|---|---|
| `port-289-647` | port one piece of content, research to pushed commit | [Porting guide](Porting-Guide) |
| `sources-2011` | decide what 2011 did, date it, cite it | [Sources](Porting-Sources) |
| `recordings-matrix` | decode every recording into a state matrix (with its scripts) | [Recordings](Porting-Recordings) |
| `runescript-647` | port scripts and configs, look up the cache (with two scripts) | [RuneScript](Porting-RuneScript) |
| `testing-647` | write deterministic tests, run the gates, check in the client | [Testing](Porting-Testing) |
| `media-review` | record, compare with 2011, answer review notes | [Media and review](Porting-Media-and-Review) |
| `git-pr-647` | commit, push, report regressions | [Git and PRs](Porting-Git-and-PRs) |

**Keep them public-safe:**
- paths repo-relative or passed as arguments;
- no machine paths, accounts or credentials;
- each skill short enough to load cheaply.

When a practice changes, update the skill and its wiki page together.

## Write back what you learned

At the end of each task:
- a new pitfall goes in the knowledge file;
- a new step goes on the matching wiki page;
- a new rule from the team goes in both.

The next agent should never pay for the same lesson twice.
