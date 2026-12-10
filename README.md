<p align="center">
  <img src="assets/velo-banner.svg" alt="Velo" width="100%" />
</p>

<p align="center">
  <b>A MIDI player that types.</b><br/>
  It plays songs into the piano in your game, and it can teach you to play them yourself.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-1c1c23?style=flat-square" />
  <img src="https://img.shields.io/badge/version-v2.8.2-c8ff4d?style=flat-square&labelColor=1c1c23" />
  <img src="https://img.shields.io/badge/license-Proprietary-1c1c23?style=flat-square" />
</p>

<p align="center">
  <a href="https://github.com/brenucode/velo-midiplayer/releases/latest"><img src="https://img.shields.io/badge/⬇%20Download%20Velo-c8ff4d?style=for-the-badge&labelColor=1c1c23" /></a>
</p>

https://github.com/user-attachments/assets/8c1e7992-06d2-4e1e-9ab0-ce812378f96d

I started Velo because playing MIDI meant using software that looked like it was made in 2009. It does a lot more now, but the main thing never changed: open it, pick a song, press play.

## New in 2.8.2

A small one, mostly for anyone whose C: drive is always full.

- **Your data > Move…** puts the whole Velo folder on another drive. Songs, settings, playlists, all of it.
- The Practice sheet copies and saves in the Virtual Piano format now, one bar per line. It's the same sheet you get from the site and the bot.
- The Transcribe tab shows that sheet too, and Compose can read one you paste in.
- You can stop a transcription while it's running.

Move was a request from the server, thanks!

Older versions are [at the bottom](#earlier-releases).

## Screenshots

<p align="center"><img src="docs/player.png" alt="Player" width="100%" /></p>

<table>
  <tr>
    <td width="50%"><img src="docs/sheet.png" alt="Practice, Sheet" /><p align="center"><sub>Sheet</sub></p></td>
    <td width="50%"><img src="docs/practice.png" alt="Practice, Rhythm" /><p align="center"><sub>Rhythm</sub></p></td>
  </tr>
  <tr>
    <td><img src="docs/hub.png" alt="MIDI Hub" /><p align="center"><sub>MIDI Hub</sub></p></td>
    <td><img src="docs/stage.png" alt="Stage" /><p align="center"><sub>Stage</sub></p></td>
  </tr>
  <tr>
    <td><img src="docs/compose.png" alt="Compose" /><p align="center"><sub>Compose</sub></p></td>
    <td><img src="docs/playing.png" alt="Random Fail" /><p align="center"><sub>Random Fail</sub></p></td>
  </tr>
  <tr>
    <td><img src="docs/appearance.png" alt="Appearance" /><p align="center"><sub>Appearance</sub></p></td>
    <td><img src="docs/configs.png" alt="Configs" /><p align="center"><sub>Configs</sub></p></td>
  </tr>
</table>

## What it does

**It plays a song by typing it.** Game pianos in Roblox and Virtual Piano read letters, so Velo presses the letters, fast enough to play things nobody could type by hand. If you'd rather feed a DAW or a plugin, switch to MIDI Output and it sends real notes instead.

Most songs don't fit a keyboard as written. **Arrange** picks how much of each chord stays, **Fold range** brings back the notes that fall off the ends, and **Expression** adds the dynamics most MIDI files never had. You can even draw how hard it plays.

**It teaches you the song.** Step waits for you, Rhythm turns it into a game, Sheet writes it out as letters, and Free play is just a piano. Turn on **Hands**, take one side, and Velo plays the other.

**It finds songs.** MIDI Hub searches nanoMIDI, Online Sequencer, BitMidi and MuseScore in one go, and you can listen before you download. Velo Scan picks up the MIDIs already on your PC, and Transcribe turns audio or a link into one.

**You can write your own** in Compose: record, paste a sheet, import a MIDI or draw the notes. It also runs in the browser at [velomidi.com/compose](https://velomidi.com/compose).

There's more. A fullscreen Stage for streams, a mode that hides Velo from OBS, Humanize and Random Fail for when it sounds too perfect, 24 instruments or your own soundfont, a mini-player that floats over the game, and Configs to save your whole setup and share it.

## Install

Grab it from [Releases](https://github.com/brenucode/velo-midiplayer/releases/latest). Both versions update themselves:

- `Velo-Setup-x.y.z.exe` installs it. No admin needed.
- `Velo-win.zip` if you don't want to install. Extract it to Documents or your desktop. Not Program Files or OneDrive, or every window comes up black.

You need Windows 10 or 11 with WebView2, which an up-to-date Windows already has.

<details>
<summary><b>My antivirus says it's a keylogger</b></summary>
<br/>

It's a false positive, but I get why it happens. Velo listens to the keyboard system-wide, because that's how it turns typing into notes and types songs into games. A real keylogger uses the same trick, and antivirus heuristics can't tell the two apart.

Velo never records, saves or sends what you type. The only thing it connects to is the update check, and you can watch its network activity to confirm.

It's also unsigned. Getting rid of the warning costs about US$300 a year for a certificate, and Velo is free, so you get the scary dialog instead.

</details>

<details>
<summary><b>It won't open</b></summary>
<br/>

- *"Windows protected your PC"*: click **More info**, then **Run anyway**.
- Antivirus took a file: restore `Velo\_internal\pythonnet\runtime\Python.Runtime.dll` from quarantine and add the Velo folder as an exception.
- Still blocked: right-click the zip, **Properties**, tick **Unblock**, extract again.
- On Windows N or LTSC, install **.NET Framework 4.8** from Microsoft.

</details>

## Hotkeys

| Key | |
|:---:|---|
| `F1` | Play / Pause |
| `F2` | Pause |
| `F3` | Stop |
| `F4` / `F5` | Speed up / Slow down |
| `F6` / `F7` | Previous / Next track |
| `F8` | Faithful · Balanced · Easy |
| `F9` | Mini-player |
| `Ctrl+Alt+P` | Panic, lets go of every key |

They work with Velo minimized, and you can change any of them in Settings. Mouse buttons M4 and M5 count too.

## Guides

<details>
<summary><b>Send MIDI to another program</b></summary>
<br/>

In the Player, switch to **MIDI Output** and press **Set up Velo port**. Velo installs [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html) by Tobias Erichsen and makes a port called Velo. Windows asks once, and after that the port starts with Velo. If you already use loopMIDI, Velo finds it.

Any program that reads MIDI will see Velo as a keyboard plugged into the PC.

Windows' own *Microsoft GS Wavetable Synth* makes sound but can't pass notes to anything else, so don't pick it for this.

</details>

<details>
<summary><b>Sound like you're playing live on Discord or a stream</b></summary>
<br/>

1. Install [VB-CABLE](https://vb-audio.com/Cable/).
2. In Windows, open **Settings → System → Sound → Volume mixer** and send Velo to `CABLE Input`.
3. In Discord or OBS, pick `CABLE Output` as the microphone.
4. Turn Velo's sound on and press play.

To talk and play at the same time, VoiceMeeter mixes your mic and Velo into one.

</details>

<details>
<summary><b>A song is too hard to practise</b></summary>
<br/>

Drop **Arrange** to Balanced or Easy, take one hand at a time with **Hands**, or set **Practice sharps** to No Shift so you're not holding Shift through a fast part.

</details>

## Earlier releases

<details>
<summary><b>v2.8.1 → v1.8</b></summary>

- **2.8.1** · Random Fail can slip like a person: slips land on the hard parts, one slip can pull another, and **Slow down** makes the hardest parts drag a bit.
- **2.8.0** · Velo sets up its own MIDI port, you can draw your own velocity curve, and it uses all 32 of the game's velocity levels instead of 17.
- **2.7.12** · MIDI Output sends your notes to a port that reaches other programs, like loopMIDI, instead of Windows' built-in synth, and tells you when that port isn't open.
- **2.7.11** · with Hide from screen recordings on, Velo no longer comes back as a black box in OBS or Discord after the Show/Hide key. Thanks streamproofer.
- **2.7.10** · the **All** library (one search, every library), listen before you download, covers drawn from the notes for songs without one, and Online Sequencer search works again.
- **2.7.9** · songs have **parts** (marks on the seek bar, guessed from the notes if the MIDI has none), **Fix mistakes** in Random Fail, wrong notes land next to the right key, and the sustain pedal comes back right away after jumping into a song. Fix mistakes was Sazuo's idea.
- **2.7.8** · **Keep playing** (the next song starts on its own, with the gap or overlap you pick) and a new Expression mode, **Bass**.
- **2.7.7** · the Queue can be sorted, each octave can get its own delay, and hotkeys stopped going back to default after an update. The octave delay was tiguju's idea.
- **2.7.6** · Select Music search stopped lagging, its first open got way faster, and MuseScore songs with a broken glissando play right.
- **2.7.5** · Melodic, MuseScore songs got a lot lighter, Sustain stopped pressing Space on its own, and there's an installer now.
- **2.7.4** · you can take a published config down, the gallery shows past the 24th one, and deleting a config asks first.
- **2.7.3** · the animated background stopped juddering. Henrique noticed it.
- **2.7.2** · all Practice: Arrange works with a MIDI keyboard, finishing a sheet actually finishes it, and Practice sharps can need Shift or not. Almost all of it came from Yami, who kept picking at Practice until it made sense.
- **2.7.1** · chords stopped rolling, **Reset Velo**, sound off is finally silent everywhere, and Practice reaches a MIDI port.
- **2.7.0** · play one hand and let Velo play the other, save your setup as a **Config** and share it, and Velo reads your keyboard's layout instead of assuming a US one. On a German keyboard it had been sending y and z swapped, in every build, for everyone. From here on Velo is Windows only.
- **2.6.2** · the Practice play key sounds on Practice's own piano, and three MuseScore import bugs fixed.
- **2.6.1** · seeking stopped skipping playback.
- **2.6.0** · MuseScore straight into your library, no browser and no account.
- **2.5.2** · Velo runs on Mac, and four bugs members found, including a MIDI keyboard sending 160 keystrokes where 4 were needed.
- **2.5.1** · **Put back** what a scan moved, even after a restart.
- **2.5** · the engine, rebuilt. Chords leave together, the clock's error went from 11 ms to 0.004 ms, and velocity reaches the game. Plus Panic, Expression, Fold range, Auto-fit key, Stay in window, Playlists and a real Trash.
- **2.4** · song keybinds, stream mode, your own soundfont.
- **2.3** · 24 sounds.
- **2.2** · QWERTY velocity and a sustain pedal on Space.
- **2.1** · the Visualizer.
- **2.0** · Compose, a piano-roll editor.
- **1.9** · Velo Scan.
- **1.8.2** · keyboard sounds and a new Settings.

</details>

## Windows only

Linux and macOS builds stopped at 2.6.2. Everything since then was only tested on Windows, and I'd rather not ship builds nobody has tried.

## VeloScribe

Have a song with no MIDI anywhere? [VeloScribe](https://github.com/brenucode/veloscribe) turns an audio file or a link into a piano `.mid` and drops it in Velo's queue.

## About the source

Velo was GPL v3 up to v2.0. Since v2.1 it's closed. It grew into a lot of work, and open it could be taken whole and reshipped by anyone. It's still free, and the old GPL versions stay GPL. Their tags still have the code.

There's no source to build here. This repo is the download page.

---

<sub>I'm <a href="https://github.com/brenucode">brenu</a>, and I make Velo in my spare time. Copyright © 2026 brenu, all rights reserved, see <a href="LICENSE">LICENSE</a>.<br/>
Sounds: MusyngKite pianos (<a href="https://github.com/gleitz/midi-js-soundfonts">midi-js-soundfonts</a>) and the Cherry MX keyboard (<a href="https://github.com/hainguyents13/mechvibes">Mechvibes</a>).<br/>
The songs in MIDI Hub belong to <a href="https://nanomidi.net">nanoMIDI</a>, <a href="https://onlinesequencer.net">Online Sequencer</a>, <a href="https://bitmidi.com">BitMidi</a>, <a href="https://musescore.com">MuseScore</a> and their uploaders. Velo just gives you a tidier way to search them.</sub>
