# Porting guide: 289 content to 647 (2011)

How we bring rs-majula's revision-289 content (2005) to revision 647, built on cache 786
(17 May 2011). The goal is 2011 as players saw it: any dated 2011 recording of a quest, skill or
interface should match what our server does, line for line and frame for frame.

The guide is written for two readers. People should be able to follow each page as a short list
of steps. AI coding agents should be able to take one page, or one piece of content, and finish
it end to end without re-learning what we already know.

## The loop, for each piece of content

1. **Sync.** Fetch, and rebase onto `feature/647-support` (PR #16).
2. **Research.** Gather every dated source for the content and decode each 2011 recording of it
   into a list of states. See [[Sources|Porting-Sources]] and [[Recordings|Porting-Recordings]].
3. **Port.** Bring 289's scripts over line for line. Apply only the 2011 changes a source proves,
   each with a comment naming the source. See [[RuneScript|Porting-RuneScript]].
4. **Test headless.** Write a test that fails before the change and passes after. See
   [[Testing|Porting-Testing]].
5. **Check it in the client.** Record it with sound, side by side with the 2011 recording. See
   [[Media and review|Porting-Media-and-Review]].
6. **Commit, gate, push.** One item per commit, every gate green. See
   [[Git and PRs|Porting-Git-and-PRs]].
7. **Write down what you learned**, so nobody has to find it out again.

## Pages

| Page | What it covers |
|---|---|
| [Setup](Porting-Setup) | the repos, the content layout, and building, running and testing |
| [Sources](Porting-Sources) | which evidence wins, how to date it, how to cite it |
| [Recordings](Porting-Recordings) | finding every 2010-11 recording and turning it into a state matrix |
| [RuneScript](Porting-RuneScript) | porting scripts and configs, plus the traps that cost us time |
| [Testing](Porting-Testing) | headless tests, the gate commands, in-client checks |
| [Media and review](Porting-Media-and-Review) | recording our client, side-by-sides, the review notes |
| [Git and PRs](Porting-Git-and-PRs) | branch, commits, pushes, regressions |
| [Working with AI agents](Porting-AI-Agents) | briefing an agent, keeping it cheap, what to write back |

## Ground rules

- **2011 is the target.** Every difference from 289 cites a dated source. If no source shows
  something, it stays as 289 had it, and the comment says so.
- **Accurate every time.** Read the line that proves a claim before stating it. Keep three kinds
  of claim apart:
  - shown by the cache or the client;
  - from Void (rev 634) only;
  - unknown.
- **Other revisions don't change.** 225-289 behaviour stays exactly as upstream has it. 647
  changes sit behind `#[cfg(since_647)]`.
- **Everything is tested**: headless, and in the client.
- **Never invent behaviour the original lacked**, however reasonable it looks.
