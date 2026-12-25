# s3060-AN-Synergy

<img src="docs/icon.png" width="96" align="right" alt="">

**SECTOR 3060 through the full Aether NAM, in one plugin.** A Windows drum
sampler instrument (VST3 and a standalone app) with the MPC 3060 pads, CLASSIC
SEQ, LIBRARY, Ableton import and the SECTOR-9 disk sampler engine of
[SECTOR 3060](https://github.com/NutsoSix/sector-3060). Its bus runs through
the whole [Aether NAM](https://github.com/NutsoSix/aether-nam) 0.18.0, with
FMX StemDrive inside it, and through a four-slot Aether NAM morph. The NAM
MATRIX drives both.

![s3060-AN-Synergy](docs/main.png)

## Download

Get **s3060-AN-Synergy-3.0.0-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/s3060-an-synergy/releases/latest).
It installs the VST3, s3060-AN-Synergy MO (the multi-out version), the
standalone app and the manual. A portable zip and the
full source are on the same page. It installs next to SECTOR 3060 and shares
its `Documents\SECTOR3060` folders.

Requirements: Windows 10/11 x64 and the Microsoft Edge WebView2 Runtime
(built into Windows 11). A DirectX 12 GPU is optional, for GPU NAM slots.

## New in 3.0.0: one sound per pad

- **One sound per pad.** The MPC pads and the S-9 pads are the same 16 pads (in every bank): one
  wave, one LOAD, one CLEAR and one UNDO. Every MPC and S-9 control works on that sound.
- **All 22 knobs in one row, grouped by what they do**: pitch, level, envelope, filter, drive, swing,
  out. Where both engines had the same knob, the two stand side by side: TUNE ALL turns every pad,
  PAD TUNE the selected one.
- **New: LOOP on the wave.** Drag across the wave to loop a pad, drag an edge to move it. Forward,
  alternate, or until release. Loops from sampler disks come along.
- **New: a pad can be a key.** KEY gives a pad a note; 16 PADS turns the bank into 16 keys. KEYS sets
  what the keys play: the disk program, or the selected pad's sound, pitched.
- **New for every pad: the S-9's filter, its MOD page and its vintage DACs.** PAD → DAC and PAD → NAM
  send a pad through them or past them. Stereo sounds stay stereo, or can be made mono.
- Projects that hold sounds on the S-9's own pads open as they were. **MERGE** moves those pads onto
  free pads of the program, with their loops, knobs, MOD and sequencer tracks.
- **Fixed: a sound loaded on a pad of the built-in kit took over that drum's tuning and pan.** The
  first sound on a pad now plays at its own pitch, centred.
- **Fixed: reopening a project or program lost a pad's own SUSTAIN and DECAY.**

## New in 2.9.1: sounds load on the pad you clicked

- **Fixed: a sound loaded right after clicking a pad could land on the pad selected before it.**
  This happened when the computer was busy. The bank buttons had the same problem.

## New in 2.9.0: MPC, S-9 and NAM on one page

- **The MPC / S-9 switch is gone: everything is on the main page at once.** Both waves, all 22
  knobs (smaller, with their values under them), the sample pool and the disk list, the S-9's DACs
  and pages, the NAM matrix and the pads.
- **New: the NAM square.** Load a model into each corner (A, B, C, D) and drag the point to blend all
  four. Click a corner's button to load, clear or hear only that model, or drop a model file on it.
  The A to D line is the slider below; the one you moved last is the one you hear.
- New parameters for automation: NAM Morph Mode (LINE / SQUARE), NAM Morph X, NAM Morph Y.
- **New: S-9 → NAM on the main page.** The S-9 through the MPC's drive, DAC, NAM and filter. On in
  new instances; saved projects keep the setting they had.
- Pads play what PAD SOURCE says and show both sounds when a pad has two. Right-click clears the
  sound that plays, and asks when there are two.
- NAM MATRIX and GROOVE open over both waves, larger than before.

## New in 2.8.0: MPC and S-9 on one main page

- **New: an MPC / S-9 switch on the main page.** The 16 pads stay; the wave screen, the knobs
  and both lower panels change to the S-9's:
  - the pad's wave with its loop: drag across it to loop, drag an edge to move it; UNDO;
  - TUNE, LEVEL, PAN, ATTACK, DECAY, SUSTAIN, RELEASE, CUTOFF and RESO of the S-9 pad, S-9 DRIVE and
    S-9 OUT. Right-click a knob for MIDI learn;
  - the disk list: MOUNT DISK, click to listen, double-click or drag onto a pad to load, FIND by name;
  - the vintage DACs, the pad's output and choke group, and the keys pad;
  - buttons that open CHOP, LAYERS, STRETCH, MOD and the other S-9 pages in this window.
- On the S-9 side a click plays the S-9 pad. MIDI still follows PAD SOURCE.
- MORPH A–D and AETHER NAM stay one click away, next to ANVIL.
- One selected pad: the S-9 pages open on the pad chosen on the main page, and the other way round.
- The main page is kept as you left it while another page is open.

## New in 2.7.3: black pages fixed, more Kurzweil programs

- **Fixed: the S-9 ENGINE and NAM MORPH pages could turn into a black box inside a DAW.** They are now
  drawn the way their own windows always were.
- **New: Kurzweil programs that play sounds from other banks on the disc.** They are
  matched through the disc's own load lists (.MAC files), as on a K2000 / K2500.
- Programs in a bank that no load list names are still left out, and so are the
  K2000's built-in (ROM) sounds.

## New in 2.7.2: more Kurzweil discs open

- **Fixed: some Kurzweil CDs gave an error when mounted.** Two more layouts are read, as
  .iso and as raw .bin: hard-disk images, where the Kurzweil disk is inside a partition,
  and ordinary computer CDs with .KRZ / .K25 / .K26 banks as files.
- Programs that use sounds from another bank on the disc are still left out. Their samples
  can be loaded.

## New in 2.7.1: disks named by their maker

- **Fixed: E-mu and Kurzweil disks, and Ableton kits, were called ROLAND** in the S-9
  ENGINE's disk browser and LIBRARY. They now say E-MU, KURZWEIL, and ABLETON. Only the
  name was wrong: the disks loaded and played as they should.
- The S-9 LIBRARY has a filter button and a group for each of the three. Long names are
  no longer cut off in its FAMILY column.

## New in 2.7.0: Anvil's sound controls on the pads

- **New: the ANVIL page.** The sound controls of the Anvil drum synth, on every pad:
  PITCH (DROP, TIME), BLEND and NOISE, FILTER (LP, BP, HP, NOTCH) with Anvil's steel
  resonators, DRIVE with its wavefolder, TRANSIENT (ATTACK, SUSTAIN), and VELOCITY TO
  PITCH, DECAY, CUTOFF, DRIVE and SNAP. They work on samples and on the factory voices.
- **START FROM** sets a pad up as Anvil's own KICK, SNARE, CLAP, HAT, TOM and so on.
  COPY, PASTE and TO WHOLE BANK carry a pad's settings to others.
- With OVERSAMPLE off, the strip gives the same output as Anvil's. 2x and 4x take the
  harshness out of high drive.
- The settings are kept with the pad: in the session, in saved and copied programs, and
  in pads dragged out as WAV.
- **Off on every pad until you switch it on.** Pads without it, and existing sessions,
  sound as before.

## New in 2.6.0: one window, modes in one click, TRANSIENT 99 and ASR-10 PITCH

- **Everything in the main window.** SEQUENCE, SWING, PROGRAM, LIBRARY, S-9 ENGINE,
  NAM MORPH and AETHER NAM open in the plugin window, with tabs along the top to go
  between them and back to the PADS. The plugin window keeps its size.
- **OWN WINDOW** (top right), or a right-click on a button of the panel, still opens a page
  as a separate window, for example on a second screen. Closing that brings it back to
  the main window the next time you open it. Sessions with open windows reopen them.
- **Pick a mode instead of stepping round to it.** A click on the NAM MATRIX target,
  GRID, STEPS, EARLY, LAYOUT, or a pad's SWING or 96 PPQ shows every mode with the
  current one lit; one more click sets it. Esc or a click elsewhere leaves it as it was.
- **The mouse wheel steps through the modes** in both directions, on these and
  on the engine switch and PAD SOURCE. It stops at the last one. Shift-click steps back.
- **LAYOUT** changes the bank's pads, so it is only applied when you click its name.
- **Fixed:** a mode could jump back for a moment, or stay on the old one, after quick
  changes.
- The NAM chip goes back to the page you came from (TRIM, WARP or ENV), not always TRIM.
- **S-9 window:** LOOP and CHOKE open a menu of their modes too.
- **The Aether NAM inside is 0.19.0:** TRANSIENT 99 (Comps > TRANSIENT) and ASR-10 PITCH
  (on the ASR-10 view). Both are off by default, so existing sessions sound as before.
- On the S-9 page, THROUGH THE 3060 BUS is now called THRU 3060 BUS.
- **Fixed:** a stray character in the names of the Ableton libraries (LIBRARY).
- Switches with two positions still change with one click.

## New in 2.5.0: MIC tab, 128 microphones

- **MIC tab in the AETHER NAM window** (in both s3060-AN-Synergy and s3060-AN-Synergy
  MO): the whole MicVault locker, 64 studio and 64 stage microphones and Reference
  Direct, with every MicVault control.
- **Pre** puts the mic before Aether NAM's EQs, comps and amp; **Post** right after
  its amp, tape and cab. **VOCALS, DRUMS, VOICE-OVER, GUITAR, STAGE** are starting
  points that switch the mic on.
- With SOURCE on 3060 MIX the pads and the S-9 ENGINE go through the mic; on STEMS IN
  only the track sent to Stems In does.
- Each scene (A-D) keeps its own microphone, so the NAM MATRIX target AETHER SCENE
  can change mics.
- No added latency. Off by default, so existing sessions sound as before.
- The Aether NAM inside is 0.18.0. Its EFFECT CHAIN and INSTRUMENT slot are only in
  Aether NAM MO itself.

![The MIC tab](docs/mic_view.png)

## New in 2.4.0: finer velocity

- **Velocity finer than 127 steps.** When the DAW sends it (MIDI 2.0 keyboards,
  VST3 hosts with high-resolution velocity, or MIDI CC 88), the pads play it as
  it is, and the sequencer records and keeps it. Changing a note's velocity by
  hand sets a plain 1-127 value again. MIDI file export stays 1-127.
- Ordinary MIDI and existing sessions play as before.

## New in 2.3.1: PAD EDIT shows a captured pad as it plays

- **Fixed:** 2.3.0 shipped with the page of 2.2.1. Switching PAD EDIT on after
  turning the main knobs showed a captured pad's old values, and the FORMANT help
  text in the NAM matrix was the old one. The sound is the same as in 2.3.0.
- The Aether NAM inside is 0.15.2 (only the version and publisher name changed).

## New in 2.3.0: FORMANT and the pad controls work

- **Fixed:** on a captured pad (**M** badge) the TUNE, DECAY, STRETCH, FORMANT and
  PUNCH knobs and the NAM matrix did nothing. The pad keeps its own values and now
  moves with the knobs from there.
- **New FORMANT:** a real formant shift. It moves the vocal character up or down
  and leaves the pitch, length and level alone.
- **Fixed:** COMPANDING can be heard. 55 % (the default) sounds as before.
- **Fixed:** the DECAY knob also reaches pads whose decay came from a disk or an
  Ableton preset, and capturing a pad no longer applies the NAM matrix twice.
- The publisher is NutsoSix. Plugin IDs are unchanged, so sets keep working.

Sessions that use FORMANT, a COMPANDING setting other than 55 %, or captured pads
with the knobs moved will sound different. FORMANT uses about 1.5 to 1.8 % of a
CPU core per sounding voice while it is off zero.

## New in 2.2.1: Browse no longer freezes (Aether NAM 0.15.1)

- **Fixed:** in the built-in Aether NAM's FMX STEMDRIVE console, clicking
  **+ insert** or **Browse...** could freeze the plugin until you clicked
  outside the DAW, and then needed a second click. The first click now opens
  the menu and nothing is blocked.
- **Fixed:** every file window (samples, programs, NAM models, disk images,
  folders, VST3 and .fmx files) now belongs to the window it was opened from and
  comes to the front. Before, one could open behind the DAW, and the plugin then
  ignored clicks on its load buttons.
- The sound and saved sessions are unchanged.

## New in 2.2.0: REFERENCE SYSTEM

The built-in Aether NAM is now 0.15.0. Its Cab stage gets a **Speakers**
switch: **Guitar cab (IR file)**, as before, or **Reference system**. The
reference system is an ultra-high-end hi-fi rig in a listening room, the "two
million dollar sound system" kind (a house model, no IR file needed):

- tall full-range towers with deep bass, a relaxed presence region and
  ribbon-tweeter air;
- clean, uncompressed monoblocks and preamp;
- **Room** (early reflections for depth), **Stage** (the center stays locked,
  the sides open up so the speakers disappear) and **Wall bass** (0 to +5 dB
  below 90 Hz from towers near the front wall).

Open the AETHER NAM window, go to the Cab page, switch it on and pick
Speakers = Reference system. Zero latency. Old sessions keep their guitar cab.
Both s3060-AN-Synergy and s3060-AN-Synergy MO have it.

## New in 2.1.0: s3060-AN-Synergy MO (multi-out)

A second plugin, **s3060-AN-Synergy MO**, installed next to s3060-AN-Synergy
(same installer, on by default). The Aether NAM inside it is Aether NAM MO
(0.14.0), so the FMX STEMDRIVE channels leave on their own DAW outputs:

- **Outputs**: **Output** (the 3060 bus, as before) + **Out 2 … 9** (the pad
  outputs, as before) + **Stem 1 … Stem 16** (one per console channel, on by
  default).
- **Where the stems come from**: Aether NAM's SOURCE. **3060 MIX** splits the
  whole bus (pads, S-9, the NAM MORPH); **STEMS IN** splits the "Stems In"
  sidechain input (a song from another track). Switch the FMX STEMDRIVE stage
  on in the AETHER NAM window and load a splitter there.
- **Out** on each console channel: **Direct** (default: only its Stem output),
  **Both** (its Stem output and the bus) or **Master** (only the bus). A Stem
  output switched off in the DAW falls back to the bus.
- **Lined up**: the stems are delayed by the limiter after Aether NAM, so every
  stem track stays in time with Output.

**Ableton Live**: put s3060-AN-Synergy MO on a MIDI track. For each stem make
an audio track: *Audio From* = the MIDI track → **s3060-AN-Synergy MO | Stem
n**, *Monitor* = In. For STEMS IN, set the device's Sidechain *Audio From* to
the song's track.

s3060-AN-Synergy itself is unchanged apart from carrying Aether NAM 0.14.0's
console update (the AUDIO IN readout).

## New in 2.0.1

- Send bus: the console part now publishes its audio thread, so StemDrive
  Return 0.8.0 (in StemDrive Console 0.7.2 / FMX StemDrive 0.1.1) can skip a
  pointless wait when the DAW runs a Return before the console on the same
  thread, and switch to Low after 2 buffers instead of stalling 4. The bus
  layout is unchanged; older Returns still work.

## What it adds to SECTOR 3060

- **AETHER NAM MORPH.** The bus model is four
  [Aether NAM](https://github.com/NutsoSix/aether-nam) engines, slots A–D
  (`.nam` WaveNet / LSTM / A2 / Slimmable and AIDA-X / GuitarML `.json`, on the
  GPU or the CPU). **MORPH** sweeps over the loaded slots with equal-power
  blends. All loaded slots keep running, lined up in time, so the sweep is
  click-free.
- **NAM MORPH matrix target.** The NAM MATRIX destination NAM MORPH: each
  pad hit pushes the morph by amount × velocity, and the push falls back over
  the pad's decay. With PAD EDIT, each pad can have its own target.
- **AETHER NAM (2.0).** The whole Aether NAM 0.13.0 runs on the bus: preamps,
  the NAM engine, tape, cab, converters, every EQ and compressor, the SESSION
  bar (A–D scenes, DRIVE MORPH) and its **FMX STEMDRIVE** stage. That stage is
  the [FMX StemDrive](https://github.com/NutsoSix/fmx-stemdrive) console: stem
  splitter, 0 to +65 dB Gain per stem, Flow `.fmx` Spaces and VST3 inserts.
  **AETHER NAM ↗** opens its editor. SOURCE picks:
  - **3060 MIX** (default): the bus goes through it.
  - **STEMS IN**: a track sent to the "Stems In" sidechain input goes through
    it and is added to the bus.
  - **OFF**: the plain bus, with no latency.

  It gets the plugin's MIDI, so FMX instrument Spaces play.
- **The NAM MATRIX drives Aether NAM (2.0).**
  - **AETHER DRIVE MORPH:** each hit pushes its DRIVE MORPH toward molten or
    open, then falls back over the pad's decay.
  - **AETHER SCENE:** each hit recalls its A–D scene from amount × velocity.

![AETHER NAM window](docs/aether_window.png)

```
pad hit / S-9 → bus: drive → DAC → AETHER NAM MORPH (A..D, or native)
              → output stage → 2-pole LPF, + S-9
              → AETHER NAM (FMX STEMDRIVE first or after its amp, EQs, comps,
                preamp, NAM, tape, cab, converters)
                (3060 MIX replaces the bus; STEMS IN is added)
              → limiter
```

The manual is in [docs/USER_MANUAL.md](docs/USER_MANUAL.md); the changes are
in [CHANGELOG.md](CHANGELOG.md).

## Building

The source zip on the release page has a `BUILD.md`. It builds with JUCE 9.0.1,
CMake and Visual Studio 2022, and needs the Wasmtime 48 C API.

## License

GNU AGPLv3 (see [LICENSE](LICENSE)); third-party parts in
[THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md). Flow and Flow Music are
names of their owners; s3060-AN-Synergy is not affiliated with them, nor with
Akai Professional or Roger Linn Design.
