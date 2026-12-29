# atlas-051-two-filters

**Forked filters** · Combine a low-pass filter and feedback comb.

![Atlas 051 Forked filters CLAP editor with Resonance, Feedback, Cutoff and Blend controls](docs/screenshot.png)

[More in EQ and dynamics](https://github.com/offlineartisan/gedk-atlas#eq-and-dynamics) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [baconpaul/two-filters](https://github.com/baconpaul/two-filters) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Dual-filter audio effect plugin (CLAP/VST3/AU)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-051-two-filters/releases) page:

- **Linux (`x86_64`)**: `atlas-051-two-filters-linux-x86_64.clap.tar.gz` — extract `atlas-051-two-filters.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-051-two-filters-macos-arm64.clap.tar.gz` — extract `atlas-051-two-filters.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=51 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_051_two_filters.so` to `atlas-051-two-filters.clap`.
On macOS, package `target/release/libatlas_051_two_filters.dylib` into `atlas-051-two-filters.clap/Contents/MacOS/atlas-051-two-filters`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
