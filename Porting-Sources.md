# Sources

[[← Porting guide|Porting-Guide]]

## Which evidence wins

1. **Cache 786**: configs, maps, interfaces, client scripts. It *is* May 2011.
2. **The May 2011 wiki**: the page revision nearest 17 May 2011.
3. **Wayback Machine** snapshots, around the same date.
4. **Dated recordings** from 2010-11, frame by frame.
5. **Dev blogs and forum posts** from the time.
6. **Void (rev 634)**: often wrong on punctuation, menu structure and choice titles. Check
   every Void line against a recording, character by character.
7. **289**: what we port from, not proof of 2011.

**Exception: dialogue text.** Dated 2011 recordings come first, then Void, then 289. The wiki often
paraphrases, or keeps an older version of a line. Example: the April 2011 wiki's "It smells vile"
line for eating the tutorial's drugged meat appears in no recording, while six recordings show
2011's actual lines.

When two sources disagree, the higher one wins. When nothing shows a detail, it stays as 289 had
it, and the comment says no source was found.

## Steps for each claim

1. **Find it.** Look in the cache first, then work down the list.
2. **Date it.** Write the date of the cache, the wiki revision, the snapshot or the recording.
3. **Read the actual line** (config key, script line, video frame) before writing the claim down.
4. **Cite it** in the comment above the change. For example:
   - `// 2011's: the 2011 wiki's Stake page gives it no weight.`
   - `// Void's, unconfirmed: ...`
5. **Sort the claims** in notes and commit messages into three kinds:
   - shown by the cache or the client;
   - from Void only;
   - unknown.

## Dating recordings

- **Upload date is not recording date.** Date the footage by what is on screen. Examples:
  - The Task System (24 November 2010) completes tasks with "You have completed the Task '...'".
    Older footage says "completed an easy task in the Lumbridge and Draynor area".
  - A quest scroll's reward lines show which version of the quest you are watching.
- **Content changes during 2010-11.** Use the build that matches cache 786. Example, the tutorial:
  - Recordings up to mid-December 2010 show an older build, with step guides in the chatbox and
    an advisor button.
  - From late December 2010 it uses the Task System panel, which the cache holds.
  - By late August 2011 new players skip the cellar entirely.

## Quick lookups

- **Wayback:** `http://archive.org/wayback/available?url=<url>&timestamp=20110517`. It only
  works for exact URLs; encode `'` as `%27`.
- **The local wiki:** query MediaWiki's API for a page, or for the pages using a template.
