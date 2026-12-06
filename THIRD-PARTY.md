# Legal notice

**πTToresQ is an independent instrument.** It is not Microtonic, not a port of Microtonic and not a copy of it.

- **Nothing from Microtonic is included**: no code, no binary, no sound, no sample, no preset, no data, no artwork.
- **How the engine was tuned**: its parameter laws and pattern rules were matched to Sonic Charge Microtonic by
  listening to and measuring the **audio output** of a legally purchased copy (black-box measurement). The Microtonic
  program was not disassembled or decompiled. The measurement tools and the purchased copy stay private and are never
  distributed.
- **Kits**: the 250 built-in kits come from **Patternarium** (https://soniccharge.com/patternarium). Sonic Charge
  states that all patterns created by Patternarium (computer-generated sounds and rhythms) are public domain. The list of kits used is in `Banks/PatternariumG29/NAMES.md`.
- **`.mtpreset` files**: πTToresQ can open `.mtpreset` files that the user already has (Patternarium kits or the
  user's own files), for interoperability only. No such file is distributed apart from the public-domain
  Patternarium kits.
- **Trademarks**: Microtonic, Patternarium and Sonic Charge are trademarks of Sonic Charge. They are used here only to
  describe compatibility and origin. **πTToresQ is not affiliated with, endorsed by or supported by Sonic Charge.**
  Please do not present πTToresQ, or any work derived from it, as « Microtonic » or « Microtonic for MPC ».
- **Licence**: πTToresQ is licensed under the PolyForm Noncommercial License 1.0.0 (see `LICENSE`); third-party
  components below keep their own licences.

# Third-party material

- **WeirdDrums**, Daniele Filaretti, MIT. Reference snapshot: `6b2cd2525913109d05ab08bcaf559189b8ea529d`. Original licence preserved in `third_party/weirddrums/LICENSE`.
- **Weird Dreams for Move**, Vincent Fillion, based on WeirdDrums. Reference snapshot: `eabd121d1ffd5d98c077633edeb18df90f85124b`. Upstream README explicitly states MIT; no standalone LICENSE file was present in the inspected tree. The preserved README and DSP source carry the attribution. πToniC adapts the oscillator/noise/envelope architecture into a separate per-instance MPC engine and adds its own parameter/state handling, morph, envelope modes, stereo noise, EQ and choking. The effects extension adapts the damped-comb/allpass reverb and filtered cross-feedback delay architecture into `src/effects.h`, with cached coefficients, smoothed controls, per-voice stereo sends, native-tempo synchronization and instance-local buffers. The full upstream master bus is not compiled.
- **MPC VST wrapper**, sd88me, MIT. Base commit `97a2effca4114dd00f738b018e2f0d1d3ccb2d7f`, with a local πClideaN-derived snapshot and πToniC changes. See `third_party/mpc-wrapper/VENDORED.json` for hashes and inherited provenance. The host ABI is handwritten; no Steinberg SDK is shipped.
- **Open MPC release tools**, MIT. Pinned copied subset and provenance in `third_party/open-mpc-release/UPSTREAM.json`. These generate the local install/uninstall package.
- **Tidal Verb**, Fullban, MIT (with the inMusic MPC plugin SDK headers it builds on, MIT). The NEW reverb of πToniC 1.1.0, copied unchanged from πMorpH 0.2.0 into `src/fx_tidal.h` and `src/fx/tidal/`; licences in `src/fx/tidal/LICENSE` and `LICENSE-SDK`.
- **Dub Station**, Lukas (nachtaktiv303), MIT, with **CHOMPI** DSP parts (CHOMPI Club, MIT) and **DaisySP** delay line (Electrosmith, MIT). The NEW delay of πToniC 1.1.0 (delay A only), copied unchanged from πMorpH 0.2.0 into `src/fx_dub.h`, `src/fx/chompi/` and `src/fx/daisysp/`; licences and provenance notes kept in those folders.
- **Titillium Web**, SIL Open Font License. See `reference/fonts/OFL.txt`.

Sonic Charge Microtonic is a musical reference only. No Microtonic binary, preset collection or proprietary DSP is included in the runtime. TR-MPC was inspected to understand host routing; no GPL TR-MPC source is incorporated in πToniC.

πTToresQ: its engine is a modified copy of πToniC 1.2.0 (same author). See the legal notice at the top of this file.

Factory bank (0.2.1): 250 Patternarium kits from generation G29, one file in four in alphabetical order. Sonic Charge
places all Patternarium patterns in the public domain; the list with original names and files is in
`Banks/PatternariumG29/NAMES.md`.
