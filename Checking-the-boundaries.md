This is the step that decides whether the record comes out right. Everything
before it is measurement; here you listen and, where the machine got it wrong,
move the cut.

![A record's Cut page. The pipeline rail on the left, with Check waiting on one
track. A side's waveform in blue, the same side in 1–3 kHz in orange below it with
the gap threshold as a dashed line, and each track's start and end as numbered
markers. Below, the side's tracks: two Checked by ear, one From catalogue · check,
and one Fitted to gap.](images/cut_panel.png)

## Where to look first

The **Check** step in the rail says how many tracks are waiting on you. **Review
next**, **Next doubt** or `N` goes to the next one, on either side of the record,
and `shift`-`N` goes back.

The **Boundary** column says who settled each track:

| It reads | Which means | Does Cut wait? |
|---|---|---|
| `Fitted to gap` | the first pass found it on a measured gap | no |
| `Fitted` | the plan does not say what the fit rested on | no |
| `Placed by length` | no gap near it, so its place comes from the catalogue's length. Worth a listen | no |
| `From catalogue · check` | the gaps would not fit this side, and you asked for it to be placed from the catalogue | yes |
| `From an earlier capture` | the side was captured again, so this time is a position on audio that has gone. See [Re-ripping a side](Re-ripping-a-side) | yes |
| `Checked by ear` | you listened and pressed Checked | no |
| `Set by you` | you moved it | no |
| `Overlaps 3` | it shares audio with track 3 | yes |

The **Cat Δ** column is how far each track's length is from the duration
MusicBrainz gives it. A boundary that agrees with the catalogue to within a second
or so is almost certainly right. The ones that disagree are the ones to hear. On a
track placed from the catalogue it shows `—`, because that track was handed exactly
its catalogue length and the number could not tell you anything.

Common reasons for a disagreement, none of them faults:

- Tracks that run together with no gap between them. The catalogue splits them
  at a point no silence marks.
- Long run-in or run-out on the pressing.
- A different pressing to the release you picked.

## Hearing a boundary

Press a track's row, or a marker, then press `A` or **Audition**. It plays a few
seconds across the boundary with a short 1400 Hz tick landing exactly on the cut
instant. You hear whether the tick lands in the gap or on the music.

`space` plays from 3 s before the selected marker, or from the playhead.

## When it is right where it is

Press `↵` or **Checked**. The boundary stays where it is, and the row reads
`Checked by ear`. It is offered only on a track in doubt: one placed from the
catalogue, placed by length, or from an earlier capture.

Nothing can tell whether you really listened. The row records your word for it.

## Moving a boundary

First choose the marker. Selecting a track chooses nothing, because a nudge sets a
boundary for good. Do one of these, and the readout says `Start chosen` or `End
chosen`:

- Press the marker.
- Press the track's Start or End cell, or the **Start** or **End** button.
- Press `E`, which chooses a marker and then swaps between the two.

Then:

- `←` and `→`, `,` and `.`, or the **−** and **+** buttons move it 0.05 s. Hold
  `shift` for 0.5 s.
- Or drag the marker with the mouse, which needs no choosing first.
- Or press the row to open it, and type the exact time.

A boundary you move or check stays. A later first pass fits around it, unless you
tick `also replace the boundaries I set`. See [First pass](First-pass).

**A move past the next track does not happen.** The marker stays where it was, and
the status line names the track in the way and where it ends or starts. Move that
one first.

**Two markers on one spot.** Press on the side of the one you want. A press dead on
the spot takes the selected track's.

**An overlap already in the plan** reads `Overlaps` on the row, in red, and Cut
waits. Any move that makes it smaller is allowed.

Zoom with the wheel or the zoom buttons, `Z` for the selected track, `F` or `0` for
the whole side. All the keys are listed in [The web interface](The-web-interface#keyboard).

## Reading the display

Under the waveform is the same side measured in the 1–3 kHz band, with the gap
threshold drawn on it. Where that curve drops below the line is where a gap was
detected. Track names and doubts are drawn on the waveform where they fit.

**Ghost markers** show where the catalogue says each cut should fall. The
distance between a ghost and a real marker is the disagreement, drawn.

## Adding, splitting and removing tracks

- **Add track** above the table appends one.
- **Split here** (or **Split**, or `S`) splits the track under the playhead in two.
  Inside a detected silence it uses the gap's edges. It stays inside the track, and
  says so when there is nothing to split: a silence covering the whole track, or a
  part that would be shorter than half a second.
- Press a row to open it, then **Remove**. It asks first.

The row is read-only. Pressing it opens the fields beneath it for the number, title,
start and end, and **Close** closes them.

## Edits save by themselves

There is nothing to press to keep an edit. A field saves when you leave it, a drag
when you let go, a nudge half a second after the last press, and Add, Split, Remove,
Checked and the album fields at once. Leaving the page sends whatever is on its way.
To undo a move, move it back.

The label at the top of the page says `Saving`, `Saved` or `Not saved`. A failed save
stays on screen with its reason and **Retry**, what you typed stays where it is, and
Cut, First pass and Import stop until it lands.

**While a job runs**, moving a boundary, adding or removing a track and checking are
refused, and say so. Text waits: the label says `Waiting to save`, and it goes when
the job ends.

**In two tabs**, a save made from an out-of-date page is refused with nothing written.
A tab with nothing in hand picks up what changed, and one with an edit in hand is told,
and offered **Load what is saved**.

## Checking by ear outside the browser

```
ripdoctor check <plan.json> <side directory> <output directory>
```

writes one short clip per boundary, each with the tick on the cut, so you can go
through them in any player.

## Next

[Cutting tracks](Cutting-tracks).
