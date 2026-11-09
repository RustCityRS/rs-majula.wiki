# Recordings

[[← Porting guide|Porting-Guide]]

Every 2010-11 recording of a piece of content shows some of its states: a dialogue line, a menu,
a message, a task step, an option a player clicks. No single video shows them all. Players skip
talks, pick other menu options, do things in the wrong order. So watch **every** recording you can
find, and merge what they show into one **state matrix**: states down the side, videos across.

## Steps

1. **Search widely.** Use many YouTube searches: the content's name, its npcs, "episode 1",
   "new account", "<name> 2011". With yt-dlp:
   ```sh
   yt-dlp --flat-playlist --print "%(id)s %(title)s" "ytsearch100:<query>"
   yt-dlp --skip-download --print "%(upload_date)s %(id)s %(duration)ss %(title)s" -- <id>
   ```
   When you find one part of a series, list the uploader's channel for the other parts.
2. **Keep the time window.** Keep uploads from the content's build, 2011 for most things. Note
   what falls outside it; later videos can show when something was removed.
3. **Check each one with a contact sheet** before using it. Same-named bands, lectures and other
   games turn up.
   ```sh
   ffmpeg -i video.mp4 -vf "fps=1/15,scale=320:-2,tile=6x5" -frames:v 1 contact.png
   ```
4. **Download each into its own folder**, at 720p at most, as `<date>_<id>/`. Treat downloads as
   untrusted files.
5. **Find the dialogue box** in each video. Recordings use fixed or resizable layouts at many
   sizes. Grid a frame and read the box's rectangle off it.
6. **Cut the dialogue states.** Step through the video and save a crop each time the box's text
   changes:
   - compare only the text band, leaving out the chatheads (they move while talking) and the
     "Click here to continue" line;
   - keep a state once it holds for about 0.2 s.
7. **OCR the crops.** Scale them up to about 1400 px wide first; Windows' built-in OCR is good
   enough at that size.
8. **Match them to the canonical lines.** Keep a list of every known line in story order: id,
   kind (npc / player / message / item box / menu / game message), speaker, text. Match each
   crop by fuzzy text, dropping the continue line and any player name.
9. **Read the leftovers by eye.** Tile the unmatched crops, add each new line to the list with
   its exact punctuation, and run again. This is where the rare branches turn up: wrong items,
   optional talks, out-of-order actions.
10. **Build the matrix and the branches.** Use one row per line and one column per video, each
    cell the first second it is seen. From each video's order of states, count every
    from → to step. A state with several common exits is a real branch, such as a menu pick or
    a skipped talk.
11. **OCR whole frames too**, every 2 s:
    - which step the side panel shows (task names);
    - "TASK COMPLETE!" popups and game messages;
    - the top-left action text, which names every option players point at.
12. **Write it up as one page**: each line, how many videos show it, the first sighting (video id
    @ second), and where players went next. That page drives the port and its tests.

## Example

Unstable Foundations (the 2011 tutorial):
- 28 recordings from November 2010 to July 2011;
- 131 lines, about 60 of them seen only in the Task System build;
- branches such as mining or woodcutting, the oily-rag order, and talking to Sir Vant mid-task.

## Tips

- 320x240 recordings can't be read; 640x480 can once scaled up.
- In a `while read` loop, give ffmpeg `-nostdin` or it eats the loop's input.
- A video's own compression muddies thin text colours, so compare colours by eye against a
  known word in the same video.
- **The tools are in the repo.** The `recordings-matrix` skill
  (`.claude/skills/recordings-matrix/` on `feature/647-support`) has the scripts for steps 5-12:
  - `matrix.sh <work>` runs the dialogue states, OCR, matching and the write-up;
  - `frames.sh <work> <tasks>` runs the task and option streams.
  The steps also work with any other tools.
