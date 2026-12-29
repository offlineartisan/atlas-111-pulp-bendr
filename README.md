# atlas-111-pulp-bendr

**Held syllable** · Shift pitch and hold a vocal fragment.

![Atlas 111 Held syllable Darkroom CLAP editor with Pitch, Formant, Freeze and Echo controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [danielraffel/pulp-bendr](https://github.com/danielraffel/pulp-bendr) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Darkroom UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Pure-DSP pitch/formant shifter + spectral freeze + pitched feedback delay with native GPU editor

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-111-pulp-bendr/releases) page:

- **Linux (`x86_64`)**: `atlas-111-pulp-bendr-linux-x86_64.clap.tar.gz` — extract `atlas-111-pulp-bendr.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-111-pulp-bendr-macos-arm64.clap.tar.gz` — extract `atlas-111-pulp-bendr.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Darkroom** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
