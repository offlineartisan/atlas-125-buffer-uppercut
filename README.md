# atlas-125-buffer-uppercut

**Buffer chain** · Perform buffer effects from sixteen MIDI pads.

![Atlas 125 Buffer chain CLAP editor with Repeat, Reverse, Brake and Wear controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [piducancore/buffer-uppercut](https://github.com/piducancore/buffer-uppercut) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 16 momentary performance pads (repeat, reverse, tape-stop, pitch, vinyl wear) chained in press order

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-125-buffer-uppercut/releases) page:

- **Linux (`x86_64`)**: `atlas-125-buffer-uppercut-linux-x86_64.clap.tar.gz` — extract `atlas-125-buffer-uppercut.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-125-buffer-uppercut-macos-arm64.clap.tar.gz` — extract `atlas-125-buffer-uppercut.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=125 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_125_buffer_uppercut.so` to `atlas-125-buffer-uppercut.clap`.
On macOS, package `target/release/libatlas_125_buffer_uppercut.dylib` into `atlas-125-buffer-uppercut.clap/Contents/MacOS/atlas-125-buffer-uppercut`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
