# RuneScript

[[← Porting guide|Porting-Guide]]

## Porting one piece of content

1. **Find 289's files** under `content/289/scripts/runescript/<dir>`: scripts (`.rs2`) and
   configs (`.npc .obj .loc .varp .constant ...`).
2. **Copy the scripts line for line** into the same `<dir>` under
   `content/647/scripts/runescript/`.
3. **Map the names.** 289 and 647 ids are mostly the same, but names often differ.
   - Look each name up in `content/647/pack/<type>.pack`.
   - Many 2005 locs, objs and npcs were re-issued with new ids by 2011. Find the 2011 id in the
     map (`content/647/maps/l<mx>_<mz>.jm2`) or the cache configs, and give it 289's
     categories and params.
4. **Apply the 2011 changes** a source proves, each with a comment citing it (see
   [[Sources|Porting-Sources]]). Leave everything else as 289 had it.
5. **Configs.**
   - The cache already defines every 2011 npc, obj and loc. Put server-only keys (stats, params,
     categories, weights) on the cache's own section in
     `content/647/scripts/globalscript/_unpack/all.<type>` rather than adding a second
     definition.
   - Put each comment on its own line. A comment after a value on the same line breaks packing.
6. **Lint until clean:**
   `runec lint --source content/647/scripts/runescript --pack content/647/pack`.
   - Lint registers new script ids in `script.pack`.
   - When you remove a script, delete its id line by hand.

## Vars

- **Don't add new varp ids.**
  - Reuse the cache's unused, server-only varps, taking 289's id first when it is free.
  - Read what the cache's own quest config, clientscripts and multilocs expect of a varp before
    you choose its values. Unstable Foundations, for example, ends at exactly 1000.
- **Never transmit a varp the client doesn't know.** It breaks login.

## Text

- **Line breaks.** 647 uses `<br>` in content text. 289 used `|` for forced breaks; 2011 kept
  some and dropped others, so check each against a recording.
- **Wrap widths.** 2011 wraps chat-box dialogue at 380 px in the dialogue font, and message boxes
  at about 470.
- **Menu titles** are set per menu, not per date. "Select an Option" and "Choose an option:" can
  appear in the same conversation, so read each one off the recording.
- **Examine texts** were ported by id, so some belong to other things. Fix any you touch.

## Client logic

When content needs logic the client already has (a clientscript), reuse it as a globalscript
proc instead of rewriting it.

## Engine habits worth knowing

- **Modals.** A modal interface opens at the end of the tick, after the script's own packets. A
  script that needs it open must wait (`p_delay(0)`) first.
- **Tab buttons** run without protected access: take it with `p_finduid`.
- **647 op packets carry no route.** The server paths when the op arrives, and re-paths each tick.
- **Npc anims.** An npc's `readyanim` in the 647 unpack is a BAS id. Its combat anims must use
  the same skeleton.
