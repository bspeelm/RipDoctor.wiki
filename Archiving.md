Archiving puts the raw sides away and clears the working files. There is no button
to press: it is the last step of an import, when every check passes. The raw sides
are not cleared until the record is provably in the library.

RipDoctor asks the importer where it filed the record rather than guessing the path,
so this works whatever naming scheme beets is configured with. Another edition under
the same name does not count. A side captured again is not archived until that capture
has been cut and imported.

## If it can't complete

The import still stands, and the reason is shown. **Archive again** appears only then.

## What it does

1. Copies each raw side into `archive/<slug>/`, re-encoding any that are
   truncated — a capture ended with `Ctrl-C` is not a valid FLAC.
2. Verifies every archived side decodes.
3. Only then removes `raw/<slug>/`, the record's review directory and its
   analysis cache.

The raw sides stay in `archive/`, because they are what make a re-split possible
without playing the record again. The one thing that goes is an archived side a
[re-rip](Re-ripping-a-side) replaces, and only once every new side has read back.

## After it

The record stays in the selector, marked as archived. You can reopen it, re-cut
it from the archived sides, [re-rip a side](Re-ripping-a-side) or
[punch a track](Punching-a-track).

## From the command line

```
ripdoctor archive <plan.json>
```

It asks the library how many tracks arrived and refuses if the count is short.
`--library` overrides the configured root.
