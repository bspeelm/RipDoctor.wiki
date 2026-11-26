The first pass looks up the release, splits its tracklist across the sides you
recorded, and places every boundary against the measured gaps.

Do it once both sides are ripped. It works on the **whole record**, not the side you
happen to be looking at. Any edit still on its way is saved first, and a boundary you
set or checked stays where it is.

## Running it

Press **First pass**, which reads **Run again** once there are tracks. Artist and
album are filled from the record; correct them
if the search needs it, then **Search MusicBrainz**.

## Choosing a release

![The First pass dialog on a record that already has tracks. It says the fit
keeps the boundaries you set or checked, offers to replace them on two tracks, and
lists four releases from the search, one of them with no
durations.](images/first_pass.png)

Each result shows the title, date, country, format, track count and total
length. Two things decide which one to take:

- **Track durations.** An entry marked `NO DURATIONS` cannot be fitted — there
  is nothing to place boundaries against, and it is refused if you pick it.
  Vinyl entries are often bulk copies of a digital tracklist with the lengths
  left off.
- **The pressing.** Prefer the vinyl release you actually own. A CD edition
  often carries extra tracks or a different order, which puts the tracklist
  across the sides wrongly.

Results with usable durations are listed first, whatever the format. A CD entry
with durations fits better than a vinyl entry without them.

## What it does

The tracklist is divided across the sides by duration — the arrangement is
chosen as a whole, since putting one track on the wrong side displaces every
track after it. Each boundary is then placed at the measured gap nearest where
the catalogue says it should fall.

The report it prints afterwards is per side, and shows where each boundary
landed against where the catalogue expected it, and which boundaries it left where
they were.

A track with no gap near a boundary is placed from the catalogue's length, and reads
`Placed by length`. So does the track after it. Worth a listen, but Cut does not wait
on them.

Both documents are written: the record's spec and the plan the cutter reads.

## When a side is refused

A side is refused when its boundaries will not fit inside it. The message names
the side, how long its tracks run against how much music the side holds, and
where the last boundary would have landed.

Three things cause it:

- **The wrong release.** The durations belong to a different pressing. Pick
  another result — the vinyl entry for the edition you own is usually the fix.
- **A gap taken for the wrong boundary.** One boundary latches onto a gap some
  way from where the catalogue put it, and every boundary after it inherits the
  error. The report shows this: a large delta early on the side, with the ones
  after it following it.
- **A recording that does not have every track.** An edition without the closing
  track, or a capture that stopped early. See
  [Leaving a track out](#leaving-a-track-out) below.

A checkbox appears under the error: **place a side the gaps will not fit from
the catalogue alone**. Tick it and pick the release again. Any side that cannot
be fitted is then laid out from the catalogue instead — each track takes its
printed duration from the start of the side, and the last one runs to the side's
end. Sides that fitted normally are left exactly as they were.

Those boundaries are arithmetic rather than measurements, so Cut waits until you
have heard them. Each reads `From catalogue · check` in the **Boundary** column, the
Check step counts them, and the status line names the sides it happened on.

The **Cat Δ** column shows `—` on those tracks: each was handed exactly its catalogue
duration, so its delta would be zero whether the boundary is right or wrong.

Listen, then press **Checked** if it is right, or move the boundary. Either ends the
doubt, and it is yours from then on.

If the tracks will not fit even laid end to end, the side cannot hold them under
any placement, and the message says that placing from the catalogue was tried.
Either the release is the wrong one, or the recording is missing a track.

## Leaving a track out

Under the error there is a closed line: **leave out tracks this recording does
not have**. It appears only after a refusal, and lists the tracks of the release
that was refused.

Tick the tracks the recording is missing. The button under the list names them —
`Fit without 14. Closing Song` — so read it before pressing it. The rest are fitted
as usual and keep the numbers the release gives them: a record missing its sixth
track still has a seventh.

The report begins with what was left out. A tick belongs to the release it was
made on, so picking another release starts with none.

The choice is not saved. Running the first pass again on that record refuses
again, and you tick the track again.

At import, keep the same release. The cut files are tagged with the plan's titles
and numbers before the match, so each is filed as the track it is and the
release's missing track stays missing.

## Running it again

Boundaries you set or checked are held, matched by side and number, and the rest are
fitted around them. A found end stops at a start you set. The report says what it left
alone.

A track you settled that the new release has no place for refuses the pass, by name.
Remove the track, or start over.

**To start over on the same audio**, tick `also replace the boundaries I set`. It is
unticked each time and says how many tracks it covers. It is the only way a fit goes
over what you set.

On a side [captured again](Re-ripping-a-side), a time you settled on the old capture
is not held, and the report names it.

## After it

The track table fills in, with a **Cat Δ** column: how far each track's length is from
the catalogue's duration for it. Look there and at the **Boundary** column next — see
[Checking the boundaries](Checking-the-boundaries).

## Naming

What you type in the **Album** panel — artist, album, year — is what gets
written to the files. It overrides the release title, qualifiers and all. Change
it there rather than in the import dialog.

## Without the catalogue

You can skip the first pass entirely and place tracks by hand: **Add track** above
the table, then drag the markers. The tracks need numbers and titles before an import
means anything. Press a row to type them.

A record MusicBrainz does not have can still be imported — see
[Importing](Importing).

## From the command line

```
ripdoctor lookup "Artist" "Album"
```

lists candidate releases with their ids, usable entries first.

```
ripdoctor fit <spec.json> <envelope> [<envelope> ...] -o <plan.json>
```

places the boundaries from a spec and the measured envelopes, one per side. Add
`--force` to lay out from the catalogue any side the gaps will not fit.
