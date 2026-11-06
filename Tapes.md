A tape is one uncut recording of songs that belong to different albums: a mixtape
in a single file. You give it the file and the list of songs. It finds where each
song begins and ends, works out each song's album, cuts the songs, files each one
under its own album, writes a playlist that keeps them in order, and archives the
uncut file.

Use it for one long lossless file of songs from many albums. For a record, use
[Uploading a file](Uploading-a-file) instead.

A tape is not a record. It has its own picker, and never appears among your records.

## The page

Open the **Tapes** tab, then **New tape** and give it a name.

- The **rail** on the left lists the steps in order: Recording, Song list, Boundaries,
  Albums, Cut, File, Playlist, Archive. Each shows its state in a line, and only its own
  buttons. The blue button is the next thing to press.
- The **waveform** stays in view while the table scrolls.
- The **table** has one row per song. Press a row to open it: that is where you edit the
  song, choose its album and see where it went.

Everything saves as you go. A field saves when you leave it.

If the server goes away during a job, the page says it can't be reached and keeps
trying. When the server is back the page carries on by itself, and nothing is done twice.

## The list

Load a CSV, or add the songs by hand. One playlist to a file:

```
playlist,owned,position,title,artist,album,duration
Road Trip,no,1,First Song,A Band,A Record,3:45
Road Trip,no,2,"Second Song, Part One",Another Band,Another Record,4:02
```

Every column has to be there and positions start at 1 with none missing. `owned` is not
used, because the library itself is asked. A bad row is refused with its number and what
to change.

## Once the file and the list are in

The upload can be up to 16 GB, and a part-way upload can be carried on by choosing the same
file again. With both in, the tape goes on by itself: it takes in the audio, finds
boundaries and looks up albums. You can keep working in a row meanwhile, and the job waits
while you're typing or while something you pressed is unanswered.

If that run fails, it says why and waits for you, even after a restart. Press the step's
button, or edit the list, to go on.

## Checking the boundaries

The list's lengths, in order, decide which silences are song boundaries. A song is flagged
when its length disagrees with the list, or when it has a silence inside it. Nothing is ever
reordered. Flagged songs show **Check** in the table, and **Next doubt** goes through them.

For each one, listen, then do one of these:

| Do this | Key | What it means |
|---|---|---|
| Drag a marker, or use − and + | `,` `.` | Those edges are yours now, and nothing will move them. |
| Accept | `A` | The found edges are right, and they stay found. |
| Skip | `S` | Leave this song out. It is named wherever the tape is reported. |

Moving a boundary moves that song and no other. Pull a song's end earlier and the audio
after it belongs to neither song, which is right for a gap. A move past the song beside it
is refused with the reason, and the marker goes back: move that one first.

Where two markers sit on one spot, a press takes the selected song's marker. With neither
song selected, press just to the right of the spot for the start of the song after, or
just to the left for the end of the song before.

Far zoomed out, markers can't be grabbed at all, so a slip of the hand can't set a boundary.
Zoom in first.

## Choosing albums

A song found with no doubt says **Matched**. That takes the title on both the recording and
the track, nothing saying it is another version, the list's lead artist on the credit, a
length within 3 s, and an official release. The album on your list only helps choose among
those, and a different one is a note.

Anything else waits for you, with its options in the open row, one line each: album, year,
kind, place on the release, length against your list, and whether your library has it. Press
one to choose it. You can also:

- **Search** with your own title and artist. What it finds is offered, and chooses nothing.
- **File from my list**, with no release: tagged from the list, with no fetched art or date.
- Give a release id, behind a small action, for one no search finds.

A choice more than 3 s off your list asks first, in its own line.

A song your library already has says **In your library**. It needs no cut, and File points
the playlist at your copy. If that copy is gone by File, the song goes back to choosing an
album. A copy that only agrees on title, artist and length might be a live take of the same
length, so it says **Your copy?**. Listen to it, then use it or choose a release.

### An album you hold in another version

If a song is only on another version of an album you have, its row says so and puts a choice
in terms of your folders: add it to that album, or, if there is one, file it as a single.

Adding it files it as its own album entry, with its own cover file, and your tracks don't
change. Each later song from that version adds another entry, because joining an entry would
have beets rematch the other version's tracks too. In a library browser this can show as
several albums of one name. The row says which folder to expect, as far as your beets `paths`
promise it.

## Cut, File, Playlist

**Cut** waits only for the boundaries, not for albums. Press it during an automatic lookup
and it runs as soon as the lookup ends. Moving a boundary afterwards makes that song's cut out
of date, and pressing Cut again recuts it.

**File** needs every song cut or left out, and every album chosen. It needs
[beets](Setting-up-beets). Each album gets its own run, and a failure stops only that album,
so **File again** retries only what didn't finish. A song stays **Not confirmed** until the
library has really answered. What beets said is on the song's row.

A filed song with no cover found says so, with one action: upload an image. It is embedded
in that album entry's files and set as its art. Other albums in the same folder keep theirs.

**Write playlist** writes an `.m3u8` in the library's `Playlists` folder, with paths relative
to it. It is rewritten after any later import, for records too. Whether your music server
shows it is the server's to say: one tested imports it within about a minute, and an admin
there may need to make it public.

## Archive

Archive takes the uncut file to `archive/_tape-<id>/` and reads it back. It is refused until
every song not skipped is proved to be in the library. The uncut file and the cuts are then
cleared here. An archived tape stays as it is, and its playlist is still kept up to date.

## Changing your mind

| You want to | What happens |
|---|---|
| Edit a title, artist, album or length | The boundaries stay. Other words look the song up again. |
| Move, add or remove a song | Refused if any boundary is yours. Otherwise asked first, because it clears the boundaries. |
| Load a new list | The same, and a CSV always counts as a new list. |
| Change a filed song | Its boundaries, words and release stay. Remove that copy with `beet remove`, then load the list again. |
| Find boundaries again | Refused while the library holds or may hold a song. Boundaries you set stay. |
| Save from a page left open | Refused if the list has changed since. The page shows it as it stands. |
| Start over | **Remove** moves the tape aside, and tells you where. It doesn't remove the playlist from a music server. |

A song **Not confirmed** answers with **File again**, which looks for it before importing
anything.

## When beets crashes on a merge

An older library can hold relative paths, and beets crashes merging into those albums.
`ripdoctor doctor` counts those rows and prints the fix. See
[Troubleshooting](Troubleshooting).
