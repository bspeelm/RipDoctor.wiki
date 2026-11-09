## Starting it

```
ripdoctor serve
```

On first run it generates a login and prints it once:

```
  first run - a login was generated
    user:     ripdoctor
    password: <shown once>
  Store it now; it is not recoverable.
```

The password is hashed on the way to disk, so that is the only time it is
readable. `--user` sets a different login name on first run.

The login lives in `~/.config/ripdoctor/auth.json`. If the password is lost,
delete that file and start the server again to generate a new one.

## Reaching it from another machine

By default it listens on `127.0.0.1:8080` — that machine only. To reach it from
a laptop, change the address in the configuration file:

```toml
bind = "0.0.0.0"
port = 8080      # any free port
```

or pass `--bind` and `--port` to try it once. Then open
`http://<the machine>:8080`.

It asks for the login however it is bound. There is no TLS; put it behind a
reverse proxy if it leaves your own network.

Recording runs on the server, not in the browser, so a capture survives closing
the laptop lid. You can leave and come back to it.

## Running it as a service

To keep it running across reboots, install it as a systemd unit.
`packaging/ripdoctor.service` in the repository is one to copy and edit — the
paths in it are examples and the comments say what each is for.

Two things it needs that a plain unit does not have: access to the sound card,
and `BEETSDIR` if beets keeps its configuration somewhere non-default.

## The layout

![A record's Cut page. The pipeline rail on the left, with Check waiting on one
track. A side's waveform in blue, the same side in 1–3 kHz in orange below it with
the gap threshold as a dashed line, and each track's start and end as numbered
markers. Below, the side's tracks: two Checked by ear, one From catalogue · check,
and one Fitted to gap.](images/cut_panel.png)

**The header**, left to right:

- **Cut / Rip / Punch / Upload / Pre-cut / Tapes** — which page is showing. Rip and
  Upload are two ways to do one job, so they share a column and the record's name
  fields; only Rip and Punch show the capture device and meter.
- **The filter box and the record selector** — which record the whole page is
  about. Every record is in the list, archived ones marked as such; the filter
  box narrows it. The first entry, `— new album —`, is where you start a record
  that does not exist yet. This is the only control that answers "which record",
  and every panel follows it.
**The rail** on the left of Cut is the pipeline: Rip, First pass, Check, Cut tracks,
Import, Archive. Each step shows its state and only its own buttons, and the blue
button is the next thing to press. A step that has to wait says what it is waiting
on. `Align from archive` appears only when it applies (see
[Re-ripping a side](Re-ripping-a-side)). On a phone the rail is one line at the top:
press it to see every step.

**The top of the page** names the record, has one tab per side, and says whether your
edits are saved. A side still recording is marked and cannot be opened. Edits save by
themselves; see
[Checking the boundaries](Checking-the-boundaries#edits-save-by-themselves).

**The waveform** stays in view while the rest scrolls, with the toolbar beneath it.
Each toolbar button names its key.

**Below** are the track table, then the album panel: artist, album, year, cover art
and the finished tracks.

**The console** at the bottom holds raw output from the tools. It is worth
opening when something fails.

## Keyboard

Press `?` for this list in the interface.

| Key | Does |
|---|---|
| `space` | play or pause from the playhead, or 3 s before the selected marker |
| `A` | hear the selected boundary — plays across it with a 1400 Hz tick landing on it |
| `↵` | on a record, Checked: the boundary is right where it is. On a tape, Accept |
| `E` | choose the start or end marker to move, then swap it |
| `←` `→`, `,` `.` | move the chosen marker 0.05 s; hold `shift` for 0.5 s. Selecting a track chooses nothing |
| `J` `K` | the next track or song, and the one before |
| `N` | the next doubt, on either side of a record; hold `shift` for the one before |
| `S` | on a record, split the track under the playhead. It does nothing on a tape |
| `X` | on a tape, skip the song. It does nothing on a record |
| `F` or `0` | zoom to the whole side or tape |
| `Z` | zoom to the selected track; on a tape, the song and the whole tape in turn |
| `esc` | stop playback |

A key does nothing while you are typing in a field or a dialog is open.

With the mouse: click sets the playhead (and seeks there if audio is playing),
dragging a marker moves it, dragging the background pans, the wheel zooms about
the cursor, and the bar under the waveform is the whole side — click or drag it
to jump.
