# πTToresQ — user manual

*Version 1.0.0 · Akai Force (Gen1) and MPC · December 2026*

πTToresQ is an **8-voice drum machine** with its own **pattern sequencer**. It reads **Patternarium**
kits (`.mtpreset`) with their sounds **and** their patterns, and plays them faithfully.

Each voice combines an oscillator (synthesis or wavetable) with filtered noise, plus pitch modulation,
envelopes, distortion, EQ, level and pan. A shared reverb and delay complete the engine.

**250 Patternarium kits** are built into the Force PRESET menu, each with its twelve patterns.

## Contents

1. [Getting started](#1-getting-started)
2. [Interface colours](#2-interface-colours)
3. [BANK — patterns, chains and timing](#3-bank--patterns-chains-and-timing)
4. [PATTERN — writing steps](#4-pattern--writing-steps)
5. [TONE — the voice source](#5-tone--the-voice-source)
6. [NOISE — the noise](#6-noise--the-noise)
7. [CHARACTER — colour, level, velocity](#7-character--colour-level-velocity)
8. [EFFECTS — reverb and delay](#8-effects--reverb-and-delay)
9. [MIXER — the mixing desk](#9-mixer--the-mixing-desk)
10. [Q-Links](#10-q-links)
11. [Presets, kits and projects](#11-presets-kits-and-projects)
12. [Good to know](#12-good-to-know)

## 1. Getting started

1. Copy the **`Timo - VST - πTToresQ`** folder into **`VST2 Plugins`** at the root of a Force drive
   (internal memory: `/sdcard/VST2 Plugins`), then restart MPC.
2. Create a **Plugin** track and choose **πTToresQ**. The first kit loads.
3. Open the **PRESET** menu to browse the 250 kits, then press **PLAY**: the kit's pattern plays in time with the
   Force tempo.
4. Switch patterns in **BANK**, edit steps in **PATTERN**, shape the sounds in **TONE**, **NOISE** and **CHARACTER**,
   and mix in **MIXER**.

The eight voices also respond to MIDI notes **36 to 43** (A01 to A08): you can play them from the pads or from the
Force sequencer, alongside the built-in sequencer.

The tabs are at the bottom of the screen: BANK, PATTERN, MIXER, TONE, NOISE, then **>** for CHARACTER and EFFECTS.

![PRESET](images/preset-menu.png)

## 2. Interface colours

Each voice has its own colour, repeated on the pads of every page, in the pattern grid and on the MIXER strips. The
pad of the selected voice lights up in its colour.

The pads show the **short name of the sound**, taken from the kit (« BD 2 », « SYNTH 3 », « CH 7 »…). When a sound
has no type, or after **RAND VOICE** (the sound has changed), the pad simply shows its position: A01 to A08.

Buttons are grouped into families, recognisable by their outline:

| Outline | Family | Examples |
|---|---|---|
| Blue | Mode, value choice | TRIG / ACCENT / FILL / SELECT, SOURCE, SOUND · A / B, PITCH MODE, FILTER MODE |
| Verdigris | Playback | PLAYHEAD, TRIGGER, effect ON, chain « > » |
| Off-white / red | Mute / solo | MUTE / SOLO, M / S: outline at rest, filled with their colour when active |
| Grey | Actions | COPY / PASTE / CLEAR (PAT, TRK), CLEAR STEP, IMPORT KIT, ALTER, RAND VOICE |
| Matte gold | Selected pattern, MASTER | |

An **active button lights up** in its family colour. Selectors (PITCH MODE, FILTER MODE…) open a small
panel: tap an option, or **CLOSE** to leave without changing anything.

## 3. BANK — patterns, chains and timing

![BANK](images/bank.png)

A kit holds **twelve patterns, A to L**, of up to 16 steps.

- **Select a pattern**: tap it; it lights up in gold. During playback, the new pattern starts **at the end of the
  current one**. The playing pattern has a gold ring.
- **Chain**: a pattern's small **>** button chains it to the next one (lit = chained). A > B > C plays A, then B, then
  C, then starts again.
- **LENGTH**: length of the selected pattern, 1 to 16 steps.
- **STEP RATE**: step duration (1/8, 1/8T, 1/16, 1/16T, 1/32).
- **SWING**: delays every other step.
- **FILL RATE**: roll speed (steps marked FILL), ×2 to ×8.
- **MASTER**: overall kit volume.
- The line under the knobs shows the pattern waiting to start (« NEXT : B ») and the current chain (« CHAIN A>D »).
- **COPY PAT / PASTE PAT / CLEAR PAT**: copy, paste or clear the selected pattern.

### Importing a Patternarium kit

![IMPORT KIT](images/import-kit.png)

**IMPORT KIT** opens the browser on **Patternarium** kits (**`.mtpreset`** files). **USER / SD** and **DRIVES**
choose the drive, **UP** goes up one folder, **PREVIOUS / NEXT** change page, **CLOSE** closes. Tapping a file loads
**all eight sounds and all twelve patterns**. Effect sends are set to zero, so the kit first sounds as it was
designed. The status line reports the result, or why a file was refused (a refused file changes nothing).

## 4. PATTERN — writing steps

![PATTERN](images/pattern.png)

**The grid at the top** shows the eight tracks of the selected pattern, each in its colour, **in the order they
play**:

- coloured cell = hit; **light line at the top** = accent; **two amber dots** = roll (FILL);
- dimmed cell = beyond the track's length;
- **anthracite outline** on a cell = step being played (each track has its own playhead);
- a track set with **ROTATE** appears shifted, and with **AUTO ROT** it turns one more notch on every pass.

![PATTERN — playing](images/pattern-playing.png)

During playback, the anthracite outline moves across the grid and across the selected track’s row of 16 steps.

Tap **A01 to A08** to choose the track to edit.

**The 16 large steps** show the selected track as written (without rotation) and edit it according to the lit mode:

- **TRIG**: add or remove a hit;
- **ACCENT**: add or remove an accent (velocity 127 instead of 64);
- **FILL**: add or remove a roll (several fast hits, at FILL RATE);
- **SELECT**: choose a step to set its own values (see below), without switching it on or off.

An accent or a roll placed on an empty step also adds a hit there.

### Track settings

In TRIG, ACCENT and FILL, the row of knobs sets the selected track. Each track can have its own length and speed:
that is how you build polyrhythms.

- **LENGTH**: PAT (pattern length) or 1 to 16 steps.
- **DIVISION**: PAT (kit STEP RATE, shown as « PAT 1/16 »), 1/32 … 1/4, triplets, or **1 BAR / n** (n steps spread over one bar,
  without swing).
- **ROTATE**: moves the track's starting point.
- **AUTO ROT**: adds rotation on every pass of the track (« +2 / LP » = two more notches per pass).
- **SHIFT**: pushes the whole track early or late, by ±50 % of a step.
- **VELOCITY**: hit strength of the whole track, 0 to 100 %.
- **PROBABILITY**: chance that each hit of the track plays, 0 to 100 %.
- **HUMANIZE**: small variations of velocity (up to ±25 %) and timing (up to ±10 % of a step).

**PLAYHEAD** opens the list of play directions; the chosen one is shown next to it:

![PLAYHEAD](images/playhead.png)

- **FWD**: forwards;
- **REV**: backwards;
- **PEND1**: back and forth, without repeating the ends;
- **PEND2**: back and forth, repeating them;
- **URN**: every step once per pass, in a random order.

**COPY TRK / PASTE TRK / CLEAR TRK** copy, paste or clear the track (steps, track settings and step settings).
**MUTE / SOLO**, in the bottom-right corner, silence or isolate the track.

### Step settings (SELECT)

![PATTERN — SELECT](images/pattern-select.png)

Light **SELECT**, then tap a large step: it is outlined in gold, in the large steps and in the grid. The row of knobs
(and the Q-Links) then sets **that step**:

- **STEP**: the chosen step and its track (« 8 · A01 »); turn it to move from step to step;
- **VELOCITY**: AUTO (64, or 127 with an accent) or a value from 1 to 127;
- **PROBABILITY**: chance that this step plays;
- **NUDGE**: pushes this step alone early or late, by ±50 % of a step;
- **CONDITION**: ALWAYS, **A:B** (plays on pass A of a cycle of B passes: 1:2 every other pass, 2:4 on the second
  pass out of four…), **1ST** (first pass only), **NOT 1ST** (never on the first pass).

A **gold corner** marks the large steps that have their own settings and, on the chosen step, the knobs whose value
was changed. **CLEAR STEP**, in the middle of the bottom row, resets the chosen step. Go back to TRIG to
write hits; for a roll, use FILL.

## 5. TONE — the voice source

The **SOURCE** button shows the source of the selected voice, **SYNTH** or **WAVETABLE**; each press switches to
the other. Each voice makes its own choice. The
right-hand side (envelope and pitch) is shared by both sources.

### SYNTH

![TONE — SYNTH](images/tone-synth.png)

- **FREQUENCY**: oscillator pitch.
- **WAVE MORPH**: moves from sine to triangle to sawtooth.
- **AMP ATTACK / AMP DECAY**: rise and fall of the volume. The DECAY shown is the time to fall by 60 dB.
- **PITCH MODE**: how the pitch moves:
  - **DECAY**: a sweep that falls back (kicks, toms);
  - **SINE**: vibrato;
  - **NOISE**: random pitch, drawn RATE times per second.
- **PITCH AMOUNT**: size of the movement, in semitones, up or down.
- **PITCH TIME / RATE**: sweep time (DECAY) or speed (SINE, NOISE).
- **PITCH VELOCITY**: the harder the hit, the wider the pitch movement.

![PITCH MODE](images/pitch-mode.png)

### WAVETABLE

![TONE — WAVETABLE](images/tone-wavetable.png)

![TABLE](images/wavetable-table.png)

- **TABLE**: PWM, HARMONICS, FORMANT, SYNC, FOLD, CRUSH, FM or NOISE (16 waveforms per table).
- **POS**: start position in the table; the display shows the waveform.
- **END**: end position.
- **SCAN TIME**: time to travel from POS to END (1 to 10,000 ms), restarted on every hit.
- **SCAN**: ONE (one way), LOOP (starts again) or PING-PONG (back and forth).

For a fixed timbre, set END to the same value as POS.

### Exploring

At the bottom of each sound page:

- **MUTE / SOLO** for the selected voice, and **TRIGGER** to hear it;
- **SOUND · A / B**: each voice has two complete sounds; the button shows the current one, each press switches;
- **ALTER**: a slight variation of the sound;
- **RAND VOICE**: a brand-new sound.

These buttons leave level, pan, sends and effects untouched.

## 6. NOISE — the noise

![NOISE](images/noise.png)

- **NOISE MIX**: amount of noise against the oscillator. At 50 %, both are at full level.
- **FILTER MODE**: LP, BP or HP.
- **CUTOFF / RESONANCE**: filter frequency and resonance (Q from 0.1 to 10,000).
- **NOISE ATTACK / NOISE DECAY**: noise envelope.
- **NOISE ENVELOPE**:
  - **EXP**: natural decay;
  - **LINEAR**: straight decay;
  - **MOD**: repeated bursts during the attack, ideal for claps.
- **STEREO NOISE**: different noise on the left and right (the button lights up when active).

![FILTER MODE](images/filter-mode.png) ![NOISE ENVELOPE](images/noise-envelope.png)

## 7. CHARACTER — colour, level, velocity

![CHARACTER](images/character.png)

- **DRIVE**: distortion, 0 to 100 %.
- **EQ FREQUENCY / EQ GAIN**: one EQ band (±40 dB).
- **LEVEL**: voice level, from −inf to +10 dB (also set on the MIXER).
- **OSC VELOCITY / NOISE VELOCITY**: how much the oscillator and the noise respond to how hard you hit.
- **PAN**: stereo position.
- **CHOKE GROUP**: voices in the same group cut each other off (open / closed hi-hat).

![CHOKE GROUP](images/choke-group.png)

## 8. EFFECTS — reverb and delay

![EFFECTS](images/effects.png)

The eight voices share a **reverb** (Tidal Verb) and a **delay** (Dub Station). Each voice sends more or less signal
to them with its **REV** and **DEL** knobs on the MIXER; each effect's return level is also set on the MIXER.

**Reverb**

- **TYPE** (« TYPE · HALL » field next to the title): ROOM, HALL, SPRING, PLATE, MODULATED, REVERSE, HALO, HALO+, ABYSS, CASCADE.
- **DECAY**: tail length.
- **LIVELINESS**: movement in the tail.
- **WARMTH**: warmth of the tail.
- **ON**: turns the effect on or off.

![REVERB TYPE](images/reverb-type.png)

**Delay**

- **TIME · SYNC / FREE**: time locked to the tempo, or free; each press switches.
- **TIME**: in SYNC, from 1/16 to one bar (D = dotted); in FREE, from 10 to 2,000 ms.
- **FEEDBACK**: number of repeats, up to 120 % for dub self-oscillation.
- **FILTER LP / HP**: low-pass (LP) to the left, high-pass (HP) to the right, in %; OFF in the centre.
- **ON**: turns the effect on or off.

In SYNC, TIME steps through tempo divisions. In FREE, it sets the interval in milliseconds. DELAY REPEATS shows echo spacing on a fixed linear scale, and REVERB TAIL shows the decay for the selected reverb type.

![DELAY · SYNC](images/effects-sync.png)

## 9. MIXER — the mixing desk

![MIXER](images/mixer.png)

One strip per voice, under its pad:

- **REV / DEL**: sends to the reverb and the delay;
- **PAN**: dotted slider; the small pointer shows the position;
- segmented **meter** in the voice colour: what the voice sends to the output;
- thin **fader** with a handle, below: level (LEVEL), value in dB below;
- **M / S**: mute (white) and solo (red), filled when active (several solos allowed; mute wins).

On the right, **DELAY** and **REVERB** set the effects' return levels, and **MASTER** the overall volume: large
stereo meter at the top, fader below.

## 10. Q-Links

The Force encoders follow the displayed tab, from left to right:

| Tab | Encoders |
|---|---|
| BANK | Length · Step Rate · Swing · Fill Rate · Master |
| PATTERN | Length · Division · Rotate · Auto Rot · Shift · Velocity · Probability · Humanize (selected track) |
| PATTERN · SELECT | Step · Velocity · Probability · Nudge · Condition (chosen step) |
| TONE · SYNTH | Frequency · Wave Morph · Amp Attack · Amp Decay · Pitch Amount · Pitch Time / Rate · Pitch Velocity |
| TONE · WAVETABLE | Frequency · Pos · End · Scan Time · Amp Attack · Amp Decay · Pitch Amount · Pitch Time / Rate (Pitch Velocity 9th) |
| NOISE | Noise Mix · Cutoff · Resonance · Noise Attack · Noise Decay |
| CHARACTER | Drive · EQ Frequency · EQ Gain · Level · Osc Velocity · Noise Velocity · Pan |
| EFFECTS | Decay · Liveliness · Warmth · — · Time · Feedback · Filter |
| MIXER · A · Channel | Level · Pan · Rev Send · Del Send · — · Mute · Solo · — |
| MIXER · A · Console | Level A01 to A08 |
| MIXER · B | Delay Return · Reverb Return · Master |

TONE, NOISE and CHARACTER follow the selected voice.

In MIXER, touch a voice strip to recall its assignments. Touch DELAY, REVERB or MASTER to show all eight levels in bank A. Mute and Solo have two positions, OFF and ON. Touch a knob, then turn the main data dial to change its value.

## 11. Presets, kits and projects

- **PRESET menu**: 250 Patternarium kits (generation G29), with their twelve patterns.
- **Saving a preset** with the Force menu stores sounds A and B of all eight voices, patterns, track settings, sends
  and effects.
- **Project**: everything is saved with the project and restored when you reopen it.
- **IMPORT KIT** (BANK): loads any Patternarium kit (`.mtpreset`).

## 12. Good to know

- **Playback**: the sequencer follows the Force transport. Hits at velocity 64, 127 with an accent, unless track
  or step velocity is set. PROBABILITY and HUMANIZE draws repeat identically from one playback to the next.
- **Output level**: πTToresQ plays 15 dB below the kits' reference level, so that even very busy kits never clip. Raise the
  track volume on the Force if needed.
- **No sample playback**: since version 0.2.3, πTToresQ focuses on synthesis (the TONE tab opens much faster as a
  result). To play samples, use πToniC or the Force pads.
- **Gen2** (ARM64 MPCs): the plugin is included but has not yet been tried on these devices.
- **πTToresQ is an independent instrument.** It contains no code, sound or preset from any other software. The built-in
  kits come from [Patternarium](https://soniccharge.com/patternarium), whose patterns Sonic Charge places in the public
  domain. Patternarium and Sonic Charge are trademarks of Sonic Charge; πTToresQ is not affiliated with, endorsed by or
  supported by Sonic Charge.
- **License**: PolyForm Noncommercial 1.0.0. Free to use, study, change and share for any noncommercial purpose;
  selling it is not permitted. Details: `LICENSE` and `THIRD-PARTY.md` files.
