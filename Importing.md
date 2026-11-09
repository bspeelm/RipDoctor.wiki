**Import** hands the cut tracks to beets, which tags them, fetches cover art,
computes ReplayGain and moves them out of `review/` into the library.

## The dialog

![The Import dialog open over a record's Cut page. The release id, the artist and
album to search with, and four results: three with durations and one marked NO
DURATIONS.](images/import_dialog.png)

**Release id** is the release the import matches against. It is filled from the
first pass. You can paste a different one, or search below and pick one.

**Artist** and **Album** show what the saved plan says. They are read-only —
they are what the tags will say, and re-labelling is how you change them.

An import is refused while that record is recording or encoding.

Press **Import into the library**. When every check passes it goes on to
[archive](Archiving) the raw sides. The confirmation says how many tracks, under
what name, and whether they are being matched against a release or tagged from
the plan.

## The transcript

Open **details** after an import for everything beets said, plus any notes — for
example when file permissions were corrected on the way in.

If an import fails, the transcript is where the reason is.

## A record MusicBrainz does not have

Leave the release id empty. A panel appears saying the catalogue is being
skipped.

The tracks are then tagged from the saved plan — its titles, numbers, artist,
album and date — and filed under those names without being matched against
anything. This is the way in for a private pressing, a demo, or anything the
catalogue has never heard of.

No cover art is fetched on this path, because there is no release to fetch it
from. The panel after the import offers to find or upload one.

## Picking a different release

Search by artist and album in the dialog and pick a result. If its track count
differs from what you cut, **Re-label from this release** appears.

Re-labelling applies the new release's titles, numbers and catalogue lengths to
the tracks you already cut, and re-pins the release id. **No boundary moves.**
Use it when the LP carries tracks the release you chose in the first pass did
not. Running the first pass again would instead refit every edge you have not set or
checked.

It refuses when the counts differ, rather than shifting every title by one.

## The album is already in the library

A warning appears naming what is filed. The import stays disabled until you tick
that you know, and nothing is deleted without that tick. Then choose what to do with
it.

**Replace** removes the exact album or release, and nothing else. With a release id
it goes by the whole id, and takes every album entry of that id in any folder and no
other edition. With none it goes by the album artist and album, ignoring case but not
accents. What the panel names is what goes. The old copy is moved aside first, and
deleted only once the new one is proved:

- the audio files, and their rows in beets
- the replaced album entry's own cover files
- the folders that leaves empty, up to but not including the library root. A folder
  holding anything else stays.

It is refused with nothing touched when nothing is exactly that album, when two
releases sit under one name (only a release id says which you mean), and when a row
points outside the library.

**Keep both** leaves the filed copy where it is, and files this one beside it.

**Merge** adds these tracks to what is filed, within limits:

| What the library holds | What Merge does |
|---|---|
| You have no release id | Not offered. beets has nothing to match against, and would file another album entry. Keep both does that, and says so. |
| Only this release | beets matches every track to the release again, which rewrites their tags and album gain, and the result says so. |
| This release and another edition | These tracks join this release's own entry. The other edition doesn't change. |
| Only another edition | Refused before anything runs, because merging would rename, renumber and retag it. Use Keep both. |

## The library is off its mount

If the library root is empty and beets holds rows under it, the mount has probably
dropped. Nothing is filed, and the message says so. Put the mount right and import
again. A truly empty library, with no rows under it, files its first album as normal.
The built-in `tagger` keeps no rows, so it can't tell the difference.

## beets has rows for files that are gone

If files were deleted outside beets, its database still counts them. beets then
treats the import as a duplicate and stops part-way, saying "duplicate" rather
than saying the files are missing.

When that is the case, a panel appears before you start with a **Clear the stale
rows** button. Clearing removes database rows only — never files — and refuses
unless every file the rows name is confirmed absent.

`ripdoctor doctor` reports how many registered files are missing across the
whole library.

## Common refusals

| Message | Means |
|---|---|
| `nothing to import - cut the tracks first` | the review directory is empty |
| `N of the tracks are still in review - beets did not take them` | beets declined; the transcript says why, and stale rows are named when that is the cause |
| `no library directory is configured` | set `library` in the configuration |

## From the command line

```
ripdoctor import <plan.json> <review directory>
```

`--library` overrides the configured root, `--dry-run` prints the moves without
making them.

## Next

[Cover art](Cover-art), then [Archiving](Archiving).
