### Recording

Every world records each player's session. That's every packet sent to them (without the
ISAAC cipher) and every packet their client sends back.

- **How long:** `--replay-days` sets how many days recordings are kept (7 by default). `0`
  records nothing and runs no checks.
- **Where:** in the `replays` and `replay_chunks` tables, pruned once older than the setting.
- **How big:** a few kilobytes per minute of play. Chunks are compressed with zstd by a task
  with its own database connection, so saves never wait on it. Older chunks stored before zstd
  use deflate, and still play.
- **Limits:** a recording (and its checks) ends after 20 days of one session, and chunks are
  dropped once 32 MB of them are waiting to be stored.

### Watching

**The player.** A world serves `/replay`: its own client page and `client.js`, with `replay.js`
loaded first. The console shows it in a frame and hands it the recording. The script pretends to
be the world. It fakes the game connection, answers the login handshake, and pins `Math.random`
while the client picks its ISAAC seeds, so it can cipher the recorded packets the same way. It
logs the client in on the client's own game loop, as a click on the title screen would. It also
runs the page on a virtual clock, so pause, speed and fast-forward drive the client's own game
loop. Maps and models load from the world as usual: the client's update server connection goes
through to it.

A recording plays on a world of the revision it was recorded on, and the clients aren't changed
at all. The client hands over its applet as `window.lazarusApplet`; whatever else the script
needs (its login, game loop step, scene state, camera, minimap, title flames, drawing step,
connection timeout) it finds in the client's code by pattern.

**Seeking.** Fast-forward runs the client's game loop one 20ms tick per step, many steps at a
time, and skips drawing except just before a recorded click (the client builds its menus while
drawing). One tick per step matters: the client decides how many ticks to run from how long its
last steps took, and anything else leaves walking and the camera behind the recording. A seek
ends up the same as playing that stretch normally.

Every minute, the world records a **keyframe**: everything a freshly logged-in client needs to
show what the player saw. That's the map and what's on it, inventories, the players and NPCs in
view, the latest of each packet that sets lasting state (interface text, varps, stats), and
recent chat. Going back, or more than 15 seconds forward, logs the client out with the game's
own logout packet and back in from the nearest keyframe, then fast-forwards from there. Nothing
reloads.

Replays play sound effects but no music, which on the fast clock would only start and stop.

**Buffering.** While it plays, the page keeps a frame of the game every half second. A second,
hidden, silent copy of the replay (the **scout**, at `/replay?scout=1`) sits under the replay
and sweeps the whole recording, coarse first and then down to a frame every 5 seconds (wider on
long sessions, at most about 600). It has to stay on screen, because Chrome runs a hidden one
only once a second. Frames are kept up to 160 MB, and past that every other one is dropped, so
hours of play stay covered.

Seeking somewhere buffered shows that frame at once while the client catches up behind it.
Hovering the timeline previews it, and a spot that isn't buffered yet jumps to the front of the
scout's queue. A bar under the timeline shows what's buffered.

**The dock.** Loading the client takes seconds, so the console keeps one (and its scout) loaded
between replays. It starts ahead of time on the replays list and on player pages, and only logs
in to a recording when one opens, so switching sessions is just a logout and a login. Moving a
frame around the page would reload it, so the dock stays fixed on top of the page, laid over
the replay page's stage, and waits out of sight (but still in view) elsewhere. It's let go five
minutes after you leave the last replay page. Finished recordings the console downloads stay in
memory (up to 256 MB) for the rest of the visit.

**Input.** The player's input comes from the client's own reports.

- From 254: `EVENT_MOUSE_MOVE` (the cursor every 50ms), `EVENT_MOUSE_CLICK` and
  `EVENT_APPLET_FOCUS`.
- Before 274: `EVENT_TRACKING` (mouse, keys, focus), which the world turns on at login and asks
  for about every 10 seconds. Input from the last few seconds before a disconnect is lost.
- The 225 web client doesn't report mouse moves, so its replays only show the cursor where it
  clicked.

**The camera** follows the client's `EVENT_CAMERA_POSITION` reports on 225 and 254+. 244 and
245.2 have none, so their replays press the recorded arrow keys instead. A minimap click also
carries the minimap's tilt and zoom (random, drifting a step every 10 seconds or so, against
screen-reading bots) and the camera's yaw, and so does 225's camera report. The replay sets
the client's to match, so its minimap looks like the player's did and a replayed minimap click
puts the flag where theirs went. On 244 and 245.2 the yaw also corrects the camera the arrow
keys turn.

**Chat**, private messages and `::` commands are typed into the client again from the packets
that sent them, a key at a time, ending as they were sent, so the client shows them as it did (274+ reports no keys at
all). The timeline lists them too.

**Free look.** The Free look button pauses and hands the client to you. Your mouse works its
menus, tabs and tooltips and the arrow keys turn the camera, while the player's cursor is still
drawn. The recording stands still but the client keeps running, so it responds. Nothing you do
is sent anywhere, and you can't type into it. Turning it off (or pressing play) puts the client
back as it was. If you clicked or turned anything, it restarts from the nearest keyframe to the
same spot.

### The checks

These flag sessions for staff to review. They never act on their own.

| Flag                             | Means                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Modified client                  | An `ANTICHEAT_*` packet had the wrong contents (they're fixed per revision family: 225-245.2 and 254-289), or a packet was shorter than any the client sends of its kind.                                                                                                                                                                                                                                                                        |
| Rejected requests                | 10 or more requests (and a tenth of all actions) that the world turned down as ones the client wouldn't make: buttons on interfaces that aren't open or don't have them, objs in slots that hold something else. Mistyped cheat commands don't count.                                                                                                                                                                                            |
| Auto-banned                      | The world banned the account (48 hours) for a packet only a modified client sends: an abuse report with a reason the screen doesn't offer, an offender name that can't exist, or a private message to such a name. The stats say which.                                                                                                                                                                                                          |
| No game loop                     | 20+ actions and none of the heartbeats the client's game loop sends (`ANTICHEAT_CYCLELOGIC3/4`, or `4/7` from 254). It isn't running the client.                                                                                                                                                                                                                                                                                                 |
| Forged heartbeats                | The game loop sends its two heartbeats a fixed number of cycles apart (`CYCLELOGIC4` every 111 and `3` every 128, plus `5` every 86 on 244-245.2; from 254, `7` every 63 and `4` every 193), so their counts always keep that ratio. Once there are 15 of the rarer one, a count more than 3 (and 6%) off what the ratio predicts means something else is sending them. A real client is within a count or two.                                  |
| Never drew                       | 254+: 20+ actions and 30 `CYCLELOGIC4`s (about 2 minutes) without a single `CYCLELOGIC1`, which the client sends from drawing the game every 1175 frames.                                                                                                                                                                                                                                                                                        |
| Missing op checks                | The client sends `ANTICHEAT_OPLOGIC*` with certain actions once a hidden count passes a threshold. The world mirrors the counts and expects them.                                                                                                                                                                                                                                                                                                |
| Actions without clicks           | 254+: over a quarter of 20+ actions came without the click the client reports alongside each one.                                                                                                                                                                                                                                                                                                                                                |
| Actions while unfocused          | 3+ actions while the client said its window had lost focus (not on touch screens, whose keyboard takes focus). A real click focuses the window first, and a script's fake click doesn't. Before 254, the click's press is judged from the input reports.                                                                                                                                                                                         |
| Clicked what it wasn't shown     | Actions in 3+ separate stretches (including "use" and spells) on an NPC or player the world wasn't sending the client, a loc outside its map, or an obj in a zone it wasn't sent since the map was built. Anything that just left view still counts as shown for 10 ticks, to allow for clicks made before the update arrived, and actions within 10 ticks of the first count once, so one stalled connection doesn't count several times.       |
| Menu options without right-click | Most of 5+ actions on options a left click can't pick (worked out from the types, the way the client builds its menu) came with no right press to open the menu. Not counted for players' options, one-button mouse mode or touch screens.                                                                                                                                                                                                       |
| No mouse                         | 20+ actions and no mouse reports at all.                                                                                                                                                                                                                                                                                                                                                                                                         |
| Cursor jumps                     | 244+: most of 20+ clicks landed over 40 pixels from the cursor's last reported spot.                                                                                                                                                                                                                                                                                                                                                             |
| Clockwork clicks                 | 30+ clicks at very even intervals.                                                                                                                                                                                                                                                                                                                                                                                                               |
| Forged minimap clicks            | A minimap click ends in 14 bytes: the spot clicked, the camera's yaw, the minimap's random tilt and zoom, where the client drew the player, and the fixed values 57, 89 and 63. Two or more with wrong fixed values, values out of range, or a spot that (worked out as the client does) doesn't lead to the tile walked to.                                                                                                                     |
| Minimap position off             | Most of 5+ minimap clicks drew the player more than 8 tiles from where the world has them.                                                                                                                                                                                                                                                                                                                                                       |
| Instant reactions                | Half of 20+ reactions came faster than 180ms, network included. A reaction is the first action after the thing being worked on went away (a rock ran out, a tree fell, an NPC died) or after an obj they then took appeared, timed from when the world sent it to when the action arrived. Only counted after a second with no actions, so clicking away the whole time isn't a reaction.                                                        |
| Even reactions                   | 20+ reactions that hardly vary (standard deviation under 0.15 of the mean). People have a long tail.                                                                                                                                                                                                                                                                                                                                             |
| Long days                        | 16+ hours played on 3 or more of the last 7 days (UTC), from the account's recorded sessions.                                                                                                                                                                                                                                                                                                                                                    |
| No long breaks                   | Played for 3 days without ever stopping for 4 hours.                                                                                                                                                                                                                                                                                                                                                                                             |
| Instant relogs                   | 4 in 5 of 5+ returns this week came within 15 seconds. A return is a login after a session the player didn't end themselves: a lost connection, an idle logout, a kick or ban, or a reboot. It's timed from when the world let them go (a lost connection keeps them in for a while, and the client reconnects by itself meanwhile), or from the world coming back after a reboot. Logouts are left out, because world hops are back in seconds. |
| Repeated laps                    | Of 150+ recent actions, a fifth of them walks, 85% or more of the runs of 4 were seen before: the same tiles, booth and order every lap. A person's walks land a tile or two off.                                                                                                                                                                                                                                                                |
| Same pixel clicks                | Half of 20+ aimed clicks on inventory slots hit the same pixel of the slot. A click only counts after the cursor moved, so clicking the same slot again where the cursor already is (withdrawing one at a time) isn't aiming. Slots that scroll, like the bank, aren't judged.                                                                                                                                                                   |
| Even slot clicks                 | 50+ clicks on inventory slots spread over the whole slot (8.3+ pixels from their average, where a perfectly even spread is 9.2) instead of bunching on the obj in the middle. Not for touch screens.                                                                                                                                                                                                                                             |
| Straight mouse moves             | 254+: 60% of 30+ moves (5+ samples, 40+ pixels) went in a dead straight line.                                                                                                                                                                                                                                                                                                                                                                    |
| Steady mouse moves               | 254+: 60% of 30+ moves were no faster through their middle third than 1.3 times their ends. People speed up and slow down, and move about twice as fast midway.                                                                                                                                                                                                                                                                                  |
| Repeated mouse curves            | 254+: 40% of 20+ curved moves followed the shape of an earlier one.                                                                                                                                                                                                                                                                                                                                                                              |
| Anti-AFK                         | An hour in total of 15+ minute stretches with no actions, clicks or chat, no idle report from the client, and nothing but tiny mouse nudges or one or two keys at even intervals (or, from 274, where keys aren't reported, nothing at all).                                                                                                                                                                                                     |
| Camera never turned              | 225 and 254+: 3+ hours and 300+ actions without the camera turning once.                                                                                                                                                                                                                                                                                                                                                                         |

A session's score is the total of its flags' weights, and the measurements behind them are kept
with it. The checks on behaviour over time (Instant reactions and everything below it) weigh 15
to 30 each, so none of them opens a case alone. A real client scores 0. A packet bot that only
sends walks scores 110: no game loop, actions without clicks, and no mouse.
