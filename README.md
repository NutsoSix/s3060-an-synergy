# s3060-AN-Synergy

<img src="docs/icon.png" width="96" align="right" alt="">

**SECTOR 3060 + FMX StemDrive + an Aether NAM morph, in one plugin.** A Windows
drum sampler instrument (VST3 and a standalone app) with the MPC 3060 pads,
CLASSIC SEQ, LIBRARY, Ableton import and the SECTOR-9 disk sampler engine of
[SECTOR 3060](https://github.com/NutsoSix/sector-3060), plus two more machines
on its bus.

![s3060-AN-Synergy](docs/main.png)

## Download

Get **s3060-AN-Synergy-1.0.0-Windows-Setup.exe** from the
[latest release](https://github.com/NutsoSix/s3060-an-synergy/releases/latest).
It installs the VST3, the standalone app and the manual. A portable zip and the
full source are on the same page. It installs next to SECTOR 3060 and shares
its `Documents\SECTOR3060` folders.

Requirements: Windows 10/11 x64 and the Microsoft Edge WebView2 Runtime
(built into Windows 11). A DirectX 12 GPU is optional, for GPU NAM slots.

## What it adds to SECTOR 3060

- **AETHER NAM MORPH.** The bus model is four
  [Aether NAM](https://github.com/NutsoSix/aether-nam) engines, slots A–D
  (`.nam` WaveNet / LSTM / A2 / Slimmable and AIDA-X / GuitarML `.json`, on the
  GPU or the CPU). **MORPH** sweeps over the loaded slots with equal-power
  blends. All loaded slots keep running, lined up in time, so the sweep is
  click-free.
- **NAM MORPH matrix target.** The NAM MATRIX gets an eighth destination: each
  pad hit pushes the morph by amount × velocity, and the push falls back over
  the pad's decay. With PAD EDIT, each pad can have its own target.
- **FMX STEMDRIVE.** The
  [FMX StemDrive](https://github.com/NutsoSix/fmx-stemdrive) console (stem
  splitter, 0 to +65 dB Gain per stem, Flow `.fmx` Spaces and VST3 inserts)
  runs inside the plugin. SOURCE picks **3060 MIX** (the console replaces the
  bus) or **STEMS IN** (a track sent to the "Stems In" sidechain input, added
  to the bus). It gets the plugin's MIDI, so instrument Spaces play.

```
pad hit / S-9 → bus: drive → DAC → AETHER NAM MORPH (A..D, or native)
              → output stage → 2-pole LPF
              → FMX STEMDRIVE (3060 MIX replaces the bus; STEMS IN is added)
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
