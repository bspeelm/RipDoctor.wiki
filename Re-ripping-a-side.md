A side came out badly — skipping, a bad cue, the wrong speed — and the record is
already cut, imported and archived. Record that side again without starting the
record over.

## Recording over a side

1. Select the record in the header. Archived records are in the list, marked as
   such.
2. Open the **Rip** panel. Its names are filled in and cannot be edited — this
   is the record you picked.
3. In **Side**, choose the letter you are replacing. The control offers the
   sides the record already has, plus the next free one. Choosing an existing
   letter is the re-rip.
4. Record it as normal.

The record now genuinely has sides in two places: the new one in `raw/`, the
rest still in `archive/`. Both are shown, and the new side takes precedence over
the archived one of the same letter.

## What happens to the old boundaries

A time in the plan is a position in one capture, and on another it points at
different music. So every track of the new side reads `From an earlier capture`, the
First pass step says the side was captured again, and Cut refuses those tracks by
name, even if the record is already filed.

There are four ways on. Mix them as you like:

- **Align from archive**, below, while it is offered.
- **Run First pass again.** It lets go of those times and says which it let go. A
  boundary you moved on the new capture stays.
- **Press Checked** on a track once you have listened and its time turns out right.
- **Move the boundary.** That track reads `Set by you`, and Cut no longer names it.

## Carrying the old cut across

**Align from archive** appears on the First pass step in the rail when a side has a
new capture, an archived copy, and a plan still on the archived capture.

It correlates the new capture against the archived side, works out the offset
and any speed drift between them, and moves every boundary of that side onto the
new audio. You keep the boundaries you already got right instead of fitting the
side from scratch.

Per side it reports the offset, the drift in ms per minute, the worst check
miss, and how many boundaries moved. A side that will not align is reported and
the others still go through — a bad take on one side is not a failed record.

Nobody has listened to the new boundaries yet, so hear them before cutting; see
[Checking the boundaries](Checking-the-boundaries). A boundary you set stays marked as
yours. One you only checked goes back to being unheard, and a track placed from the
catalogue still has to be checked.

Moving or checking a boundary on the side ends the offer: the side is then on the new
capture, and the status line says so once. Editing a title or an album field does not.

If the alignment cannot find a confident match — usually a very different take,
or a capture that starts inside the music — fit the side with a
[first pass](First-pass) instead.

## Cutting and importing again

Cut and import as normal. The dialog says the album is already filed, and asks you to
tick that you know and choose what to do. **Replace** removes that exact album's files
first; see [Importing](Importing#the-album-is-already-in-the-library).

## Archiving again

Importing the new cut archives it as its last step. A side is not archived until the
new capture has been cut and imported, so it can't replace the capture your filed tracks
came from.

The archived side is moved aside, and the new one is written and read back. Once every
side has read back, the old ones are deleted. If a new side does not read back, the
old ones are put back, the import still stands, and **Archive again** appears.

To keep the old takes, for comparing cartridges or keeping a first pressing's capture,
set `keep_superseded = true` in the [configuration](Configuration). They then stay at
`archive/<slug>/_superseded/<timestamp>--side-<letter>.flac`.

## Just re-cutting

If the audio was fine and only the boundaries were wrong, you do not need to
re-rip at all. Select the archived record and work on it directly — the archived
sides are read the same as raw ones. Cut and import again.
