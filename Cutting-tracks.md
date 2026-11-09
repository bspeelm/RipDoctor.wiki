**Cut tracks** writes one FLAC per track into the record's review directory.

It saves anything still on its way first, so what gets cut is what you can see.
The status line says how many tracks were written. A cut older than the plan shows
as `Changed` on the rail.

Cutting clears anything already in the review directory, so re-cutting after a
retitle leaves no old files behind.

## Before it cuts

The plan is validated first and nothing is written unless it passes. A plan is
refused when a track would:

- end before it starts
- overlap its neighbour
- share a number with another track
- run past the end of the side

It also waits on two things, and names each track:

- A track reading `From catalogue · check`. Listen to it and press **Checked**, or
  move its boundary. A track reading `Placed by length` does not hold it up.
- A track reading `From an earlier capture`. See
  [Re-ripping a side](Re-ripping-a-side).

A refused cut leaves the last cut where it is. Tick clips are never refused, because
they are how a doubt gets heard.

`ripdoctor split` on the command line takes a plan by path and has no **Checked** to
offer, so these two do not stop it.

## Padding

Each cut keeps `lead` seconds before the track starts and `tail` seconds after
it ends — 1.3 and 1.5 by default, set in the [configuration](Configuration).
This is what stops a cut landing on the first instant of sound.

## Checking the result

**Finished tracks** in the album panel lists what is actually in `review/`, read
back from disk. The console below shows the raw output from the tools. If those
two disagree, believe the file list.

Any track that would not decode after being written is named.

A cut that does not finish, whether a tool failed, a track would not decode or the
server stopped part way, shows **Failed** on the rail with the reason. Import waits,
and refuses, until a cut finishes, so files a failed cut left in `review/` are never
imported. Cut again to clear it.

## From the command line

```
ripdoctor split <plan.json> <side directory> <output directory>
```

`--dry-run` prints the cuts without writing anything.

## Next

[Importing](Importing).
