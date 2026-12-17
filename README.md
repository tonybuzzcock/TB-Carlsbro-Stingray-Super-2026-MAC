# TB Carlsbro Stingray Super (2026 Mac)

The **Carlsbro Stingray Super** guitar amplifier (the original 1974 family, solid state) for
current Macs: **CLAP, VST3 and AU**, universal (Apple Silicon and Intel), macOS 11 and later.
Non-commercial, personal use.

![panel](https://raw.githubusercontent.com/tonybuzzcock/TB-Carlsbro-Stingray-Super-2026-MAC/gui-preview/panel_showcase.png)

This is the same plugin as the Mountain Lion build
([TB-Carlsbro-Stingray-Super-Mountain-Lion](https://github.com/tonybuzzcock/TB-Carlsbro-Stingray-Super-Mountain-Lion)):
the same circuit model, panel (1380 x 318) and presets file. The model notes, the sources (the
front panel photos, the IM&RW test of April 1975 and the rectifier note) and every estimated
value are in that repo's README.

## Controls

| Upper band | Channel 1: **Volume, Presence, Treble, Middle, Bass** — Suzz: **Gain, Sustain** — **Reverb**, Tremolo: **Speed, Depth** — Channel 2: **Volume, Treble, Bass** — **Master Volume** |
|---|---|
| Switch band | **Ch 1 Input** Normal/Bright, **Ch 1** on, **Suzz** footswitch, **Tre/Rev** footswitch, **Ch 2 Input** Normal/Bright, **Ch 2** on |
| Plugin strip | **Speaker**, **Boost** 0 to +24 dB (clean gain before the amp, for guitars recorded through a clean line input), **Input** ±12 dB, **Output** ±24 dB, 8 nameable presets, readout |

## Install

Download the latest build: Actions → latest run → Artifacts → **TB-Carlsbro-Stingray-Super-mac**,
then follow `INSTALL.txt` in the zip (VST3, AU and CLAP folders, then the Terminal command that
clears the download quarantine, since the plugin isn't signed with an Apple Developer ID).

Presets live in `~/Library/Application Support/TB/TB Carlsbro Stingray Super/Presets.txt`,
shared with the Mountain Lion build.

## Build and test

GitHub Actions builds the universal bundles on macOS, checks the architectures and minimum OS,
runs the CLAP host test natively and under Rosetta, the DSP and panel tests, `auval`,
`clap-validator` and `pluginval`, and publishes panel screenshots to the `gui-preview` branch.
On Linux:

    cmake -B build && cmake --build build
    build/super_test renders && build/preset_test
    build/clap_host_test "build/plugins/TB Carlsbro Stingray Super.clap"
