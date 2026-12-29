# atlas-111-pulp-bendr

**Held syllable** · Shift pitch and hold a vocal fragment.

![Atlas 111 Held syllable CLAP editor with Pitch, Formant, Freeze and Echo controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [danielraffel/pulp-bendr](https://github.com/danielraffel/pulp-bendr) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Pure-DSP pitch/formant shifter + spectral freeze + pitched feedback delay with native GPU editor

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-111-pulp-bendr/releases) page:

- **Linux (`x86_64`)**: `atlas-111-pulp-bendr-linux-x86_64.clap.tar.gz` — extract `atlas-111-pulp-bendr.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-111-pulp-bendr-macos-arm64.clap.tar.gz` — extract `atlas-111-pulp-bendr.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=111 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_111_pulp_bendr.so` to `atlas-111-pulp-bendr.clap`.
On macOS, package `target/release/libatlas_111_pulp_bendr.dylib` into `atlas-111-pulp-bendr.clap/Contents/MacOS/atlas-111-pulp-bendr`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
