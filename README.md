# πTToresQ MPC

[Français](README.fr.md)

![πTToresQ — 8-voice drum machine with pattern sequencer](docs/images/cover.png)

**An 8-voice drum machine with its own pattern sequencer, for Akai Force and MPC.** Each voice combines a morphing
oscillator with filtered noise, a pitch envelope, drive, EQ and its own sends to a shared reverb and delay.

πTToresQ is built around **[Patternarium](https://soniccharge.com/patternarium)**, the generative kit library: **250 Patternarium kits** are included in the
PRESET menu, with their twelve patterns each, and **IMPORT KIT** opens any other Patternarium kit (`.mtpreset`) with
its sounds **and** its patterns.

## Download and install

πTToresQ **1.1.1** — [release v1.1.1](https://github.com/timomacquis/piTToresQ-MPC/releases/tag/v1.1.1):

| Device generation | Download |
| --- | --- |
| **Gen1 / Force** (ARM32) and **Gen2** (ARM64, not tested on hardware) | [piTToresQ-1.1.1-mpc-sdk.zip](https://github.com/timomacquis/piTToresQ-MPC/releases/download/v1.1.1/piTToresQ-1.1.1-mpc-sdk.zip) |

Unzip, copy the folder **`Timo - VST - πTToresQ`** into **`VST2 Plugins`** at the root of a drive (User Memory:
`/sdcard/VST2 Plugins`), then restart MPC. This is the installation method defined by Akai's plugin SDK: no installer
script, no `Synths` folder, no MPC.settings entry. [Installation and removal](docs/INSTALLATION.md).

[User manual](docs/MANUAL.md) ([PDF](docs/manuals/1.1.1/piTToresQ-1.1.1-User-manual-EN.pdf)) · [Mode d’emploi](docs/MODE-EMPLOI.md) ([PDF](docs/manuals/1.1.1/piTToresQ-1.1.1-Mode-emploi-FR.pdf)) · [Release notes](docs/RELEASE-NOTES.md)

## Play

- **BANK**: patterns A–L, chains, STEP RATE, SWING, FILL RATE, MASTER, **IMPORT KIT** (`.mtpreset`).
- **PATTERN**: the 8 tracks at a glance, in their order of play, and the 16 steps of the selected track
  (TRIG / ACCENT / FILL). Independent tracks: LENGTH, DIVISION (incl. « 1 BAR / n »), ROTATE, AUTO ROT, SHIFT,
  VELOCITY, PROBABILITY, HUMANIZE, PLAYHEAD (FWD / REV / PEND1 / PEND2 / URN). **SELECT** a step to set its own
  VELOCITY, PROBABILITY, NUDGE and CONDITION (1:2 … 4:4, 1ST, NOT 1ST).
- **250 Patternarium presets** (generation G29) in the PRESET menu (sounds and patterns).
- **MIXER**: one strip per voice with its meter, fader, REV / DEL sends, PAN and mute / solo; DELAY and REVERB
  returns and MASTER with stereo meters.
- **TONE, NOISE, CHARACTER**: the sound of each voice (SYNTH or WAVETABLE source, two complete sounds A / B, ALTER,
  RAND VOICE). **EFFECTS**: Tidal Verb reverb and Dub Station delay.
- One colour per track, on every page.

## Status

Version 1.1.1 brings a redesigned interface with large knobs and graphs, and shows the next pattern while a chain plays. The sound is unchanged. Force Gen1 (ARM32) tested on the device; Gen2 (ARM64) untested.
See the [release notes](docs/RELEASE-NOTES.md).

## Legal

**πTToresQ is an independent instrument — it is not Microtonic.** It contains no Microtonic code, binary, sound,
preset or data. Its engine was tuned by listening to and measuring the audio output of a legally purchased copy
(black-box measurement, no disassembly). The built-in kits come from [Patternarium](https://soniccharge.com/patternarium),
whose patterns Sonic Charge places in the public domain; `.mtpreset` files are opened for interoperability only.
Microtonic, Patternarium and Sonic Charge are trademarks of Sonic Charge; **πTToresQ is not affiliated with, endorsed
by or supported by Sonic Charge.** Full notice: [THIRD-PARTY.md](THIRD-PARTY.md).

## License

**PolyForm Noncommercial 1.0.0** ([LICENSE](LICENSE)): free to use, study, change and share for any noncommercial
purpose; selling it or including it in a commercial product is not permitted. This repository distributes the compiled plugin, its documentation and its licences. Third-party components keep their own
licences (MIT, SIL OFL); their notices are in [THIRD-PARTY.md](THIRD-PARTY.md) and in the `licenses` folder of the
plugin. Engine derived from πToniC (same author), itself based on WeirdDrums / Weird Dreams (MIT).
