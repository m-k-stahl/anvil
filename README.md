# anvil

Static reference pages for a nursing simulation program. Each page is plain HTML
with no build step, no dependencies, and no server. GitHub Pages serves them.

Published at `https://m-k-stahl.github.io/anvil/`

## Why it exists

Equipment for a portable simulation setup travels in labeled boxes. An NFC sticker
on each box holds a URL. Tapping it with any phone opens that box's packing
checklist, with no app to install and nothing to log into. The tag is a shortcut,
not a database.

## Layout

```
anvil/
  index.html        landing page, links to everything below
  kit/index.html    box packing checklists
```

Each folder is its own page. Adding a section means adding a folder with an
`index.html` in it. Nothing else has to be configured.

## Box checklists

`kit/` serves every box, tote and load-out list from one file. Which one comes
off the URL, `https://m-k-stahl.github.io/anvil/kit/?b=` plus the key:

| Card on | Key | URL written to the tag |
| --- | --- | --- |
| OH day load-out | `oh` | `.../anvil/kit/?b=oh` |
| CV ECCO day load-out | `qc` | `.../anvil/kit/?b=qc` |
| Tote 1 (Anvil Rack, display panels, Box 1) | `t1` | `.../anvil/kit/?b=t1` |
| Tote 2 (Box 2; OH: Print Rack, Box 3; CV ECCO: Boxes 4, 5 and 14) | `t2` | `.../anvil/kit/?b=t2` |
| Tote 3 (clinical supplies, Boxes 4, 11, 12 and 13) | `t3` | `.../anvil/kit/?b=t3` |
| Tote 4 (wet side, the grey tote of liquids inside) | `t4` | `.../anvil/kit/?b=t4` |
| Box 1 to Box 14 | `1` to `14` | `.../anvil/kit/?b=1` and so on |

`?b=grey` still opens Tote 4, for a card written before the grey tote moved
inside it.

The page with no key (`.../anvil/kit/`) leads with two buttons, OH day and CV ECCO
day, then lists everything, grouped, with how far each one has got.

Opening a load-out sets the day on that phone. A banner on every page names the
day (OH blue, CV ECCO amber) and has "Change day". Lines for the other day are
hidden and not counted. If a box card is scanned before a day is chosen, the page
shows every line, marked OH or ECCO, and asks for the day before ticking starts.

Open `kit/index.html` and find the block marked `ADD OR EDIT BOXES HERE`. Copy an
existing entry, change the key, the name, and the items. Commit. The change is
live in a minute or two.

Item lines:

- `"Wireless mouse"` is a thing to tick.
- `"- Spare battery"` is indented under the line above; `"--"` indents twice.
- `"@1"` means Box 1 is packed inside this one. That line ticks itself when Box 1
  is complete, and tapping it opens Box 1. Box 1's own page then says which tote
  it is packed in. This is how totes hold boxes, and how a load-out list holds
  totes. A box can ride in a different tote on each day: give it an `@` line in
  both. Its page names the tote for the day chosen, or both ("Tote 3 on OH day ·
  Tote 2 on CV ECCO day") when no day is. Never list one box in two places on
  the same day, or it counts twice.
- `"Wireless mouse [OH]"` travels on OH days only, `"[ECCO]"` on CV ECCO days
  only, and no tag means both. The tag goes at the very end of the line. Indented
  lines follow the line above them unless they carry their own tag. Tags work on
  `"@4 [ECCO]"` lines too.

Two conventions worth keeping:

- List multiples as separate lines. `Ethernet cable 1 of 3` forces a count that
  `three ethernet cables` does not.
- Put each power supply directly under the thing it powers.

Ticks are saved on the phone, per day and per box, so scanning the next box or
reloading the page does not wipe them, and an OH pack and a CV ECCO pack do not
share any. They stay until cleared. "Clear every box" near the top of a load-out
clears that day only, on a second tap: press it when class ends, before packing
up. The load-out's banner says when ticking started ("Packing since Tue 5 Jan"),
so ticks left from the last class show. "Start over" on any other page clears just
that one. The ticks live only on the phone that made them; a second phone sees its
own.

## Writing the cards

NFC cards, written with the NFC Tools app as a URL record. Both iPhone and Android
open the page straight from the lock screen.

Each card is taped with Scotch Heavy Duty packing tape to the inside top edge of
its box or tote, and reads through the plastic. A laminated card on the outside
gives the box's number and name and shows where the NFC card is. No stickers go on
the boxes.

## Editing

Small fixes: edit the file on github.com, including from a phone.
Anything larger: clone the repo and work in an editor.

The page is loaded from the internet, so the phone needs a signal to open it. Keep
a printed copy of the checklists with the kit.

## Scope

Simulation training materials only. Not clinical guidance, not a patient record,
and not for clinical use. No network configuration, credentials, or patient
information belongs in this repo, which is public.

## License

MIT. See `LICENSE`.
