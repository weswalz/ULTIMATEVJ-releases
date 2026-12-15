<p align="center">
  <img src="assets/ultimatevj.svg" width="112" height="112" alt="Ultimate VJ">
</p>

<h1 align="center">Ultimate VJ</h1>

<p align="center"><strong>Free cross-platform VJ software for Windows (Rust + Vulkan 1.3) and macOS (Swift + Apple Metal).</strong></p>

<p align="center">
  <a href="https://ultimatevj.com/">Website</a> ·
  <a href="https://ultimatevj.com/windows/">Windows 0.1.2</a> ·
  <a href="https://ultimatevj.com/mac/">macOS 0.6.0 Beta 2</a> ·
  <a href="https://ultimatevj.com/docs/">Documentation</a> ·
  <a href="https://github.com/weswalz/ULTIMATEVJ-releases/releases">Releases</a> ·
  <a href="https://github.com/weswalz/ULTIMATEVJ-releases/issues">Report an issue</a>
</p>

Ultimate VJ is free live video mixing software and a free Resolume alternative for **Windows** and **macOS**, built with two separate native GPU engines that share the cross-platform `.uvj` show file format. Mix video clips, stacked GPU effects, editable animated text, and 28 built-in RenderWave shaders without an account, watermark, or license fee for personal projects, live shows, or paid gigs.

Developed and published by [Wesley Walz](https://github.com/weswalz) / [Walz Media](https://walz.media/). This repository distributes public binaries and release checksums; application and RenderWave source code are not published here.

## Current releases

| Platform | Current release | Engine & requirements | Downloads |
| --- | --- | --- | --- |
| **Windows** | **0.1.2** | Native Rust + Vulkan 1.3 · Windows 10 or later (64-bit x86) with physical Vulkan 1.3 GPU | [Windows download page](https://ultimatevj.com/windows/) · [Signed installer](https://ultimatevj.com/download/windows/0.1.2/installer) · [Portable ZIP](https://ultimatevj.com/download/windows/0.1.2/portable) |
| **macOS** | **0.6.0 Beta 2** | Native Swift + Apple Metal + MSL · Apple Silicon (arm64) & macOS 26 Tahoe or later | [macOS download page](https://ultimatevj.com/mac/) · [Direct ZIP](https://ultimatevj.com/download/mac/0.6.0) · [GitHub Releases](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.6.0) |

## Install

### Windows (0.1.2, Vulkan 1.3)

Requires **Windows 10 or later (64-bit x86)** with a physical **Vulkan 1.3** GPU (no Vulkan SDK required; ARM64 Windows is not supported).

- Download the signed Inno Setup installer or portable ZIP from [ultimatevj.com/windows/](https://ultimatevj.com/windows/).
- Verify SHA-256 hashes on [ultimatevj.com/releases/](https://ultimatevj.com/releases/) and read the [Windows manual](https://ultimatevj.com/docs/windows/).

### macOS (0.6.0 Beta 2, Apple Metal)

Requires **Apple Silicon** and **macOS 26 Tahoe or later** (Intel Macs are not supported).

```sh
brew update
brew tap weswalz/ultimatevj
brew install --cask weswalz/ultimatevj/ultimatevj
```

For a manual installation, download the arm64 ZIP from [ultimatevj.com/mac/](https://ultimatevj.com/mac/) or [Releases](https://github.com/weswalz/ULTIMATEVJ-releases/releases), extract it, and move `ULTIMATEVJ.app` into Applications. Public macOS builds are Developer ID signed and Apple notarized with SHA-256 checksums.

## Cross-platform capabilities

| Area | Windows 0.1.2 (Rust + Vulkan 1.3) | macOS 0.6.0 Beta 2 (Swift + Metal) |
| --- | --- | --- |
| Clip performance | Multi-bank clip matrix, multi-clip row editing, layers, nested groups, 52 transitions, A/B crossfader, cue points, autopilot | Multi-bank clip matrix, layers, nested groups, Fade/Dissolve/Wipe transitions, A/B crossfader, cue points, autopilot |
| Media & codecs | DXV3 (GPU compute), Hap / Hap Q / Hap Alpha, ProRes, D3D11VA H.264 / HEVC / AV1, GIF, APNG, stills, audio | DXV3, ProRes, H.264, HEVC, GIF, APNG, stills, synced file audio |
| Built-in GPU effects | **59 built-in Vulkan GPU effects** (up to 64 per scope) + 24 layer blend modes | **27 built-in Metal GPU effects** (up to 16 per scope) + saved effect presets + 14 blend modes |
| Generative & custom shaders | **28 built-in RenderWave Vulkan shaders** (OKLab pure white), Content Hub, Solid Color, plus runtime **ISF, GLSL, and HLSL** import | Built-in **RenderWave Metal shaders** with live controls and saved `.uvjshader` looks |
| Text | Editable animated text clips (font, RGBA color, alignment, scale/bounce) | Editable animated text clips (font, color, alignment, scale/bounce) |
| Outputs & projection mapping | Multi-display slices, 4-corner perspective, **24x24 curved mesh warp**, **soft-edge projector blending**, **Art-Net 4 LED** (`UDP 6454`) | Multi-display slices, rectangular crop, 4-corner perspective, built-in test card |
| App-to-app & network video | **Spout2** input & output, **NDI 6** input & output (via NDI 6 Runtime) | **Syphon** input & output (composition + layers), **NDI** input & output |
| Audio, control & API | Native **WASAPI** mic/line-in & system loopback, 3-band & 7-band FFT, Ableton Link, 18 MIDI profiles with LED feedback, OSC 1.0 UDP, localhost REST/WS/MCP | Live audio Bass/Mids/Highs modulation, Ableton Link, MIDI controller profiles with LED feedback, OSC, localhost REST/WS/MCP |
| Recording & sets | HW H.264 / HEVC `.mp4` with optional 48 kHz stereo AAC audio + ProRes `.mov`; cross-platform `.uvj` sets | Silent H.264 QuickTime `.mov`; cross-platform `.uvj` sets |

### RenderWave, built in

RenderWave sources generate frames on the GPU rather than playing a pre-rendered loop. Their controls and saved `.uvjshader` looks belong to the clip, so generated visuals can be arranged and processed alongside imported media.

<table>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/brass-tempest-4k.png"><img src="assets/renderwave/brass-tempest-preview.png" width="640" alt="Brass Tempest: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Brass Tempest</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/hypnotizer-4k.png"><img src="assets/renderwave/hypnotizer-preview.png" width="640" alt="Hypnotizer: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Hypnotizer</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/crop-circles-v2-4k.png"><img src="assets/renderwave/crop-circles-v2-preview.png" width="640" alt="Crop Circles V2: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Crop Circles V2</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/neon-wave-4k.png"><img src="assets/renderwave/neon-wave-preview.png" width="640" alt="Neon Wave: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Neon Wave</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/neural-constellation-4k.png"><img src="assets/renderwave/neural-constellation-preview.png" width="640" alt="Neural Constellation: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Neural Constellation</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/megalasers-4k.png"><img src="assets/renderwave/megalasers-preview.png" width="640" alt="MEGALASERS: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>MEGALASERS</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/grid-zoom-sandwich-v4-4k.png"><img src="assets/renderwave/grid-zoom-sandwich-v4-preview.png" width="640" alt="The Grid: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>The Grid</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/matrix-rain-3d-v3-4k.png"><img src="assets/renderwave/matrix-rain-3d-v3-preview.png" width="640" alt="Matrix Rain 3D V3: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Matrix Rain 3D V3</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/phantom-sigils-4k.png"><img src="assets/renderwave/phantom-sigils-preview.png" width="640" alt="Phantom Sigils: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Phantom Sigils</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/kaleido-flux-4k.png"><img src="assets/renderwave/kaleido-flux-preview.png" width="640" alt="Kaleido Flux: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Kaleido Flux</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/galactic-saturn-4k.png"><img src="assets/renderwave/galactic-saturn-preview.png" width="640" alt="GALACTIC SATURN: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>GALACTIC SATURN</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/disco-lines-4k.png"><img src="assets/renderwave/disco-lines-preview.png" width="640" alt="Disco Lines: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Disco Lines</strong></td>
  </tr>
</table>

<p align="center"><sub>Native 3840 x 2160 renders using built-in RenderWave shaders with selected control settings. Click an image to open its lossless 4K PNG.</sub></p>

## Technical overview

Ultimate VJ is built from scratch on Walz Media's independent RenderWave graphics architecture across two native engines:

- **Windows:** Written in **Rust** with **Vulkan 1.3** (`ash`), `egui`, `winit`, Win32 DirectComposition, GPU compute DXV3 and Hap decoding, D3D11VA hardware decode, bundled `shaderc_shared.dll` / `dxcompiler.dll` for runtime ISF/GLSL/HLSL shaders, Spout2, NDI 6, and Ultiverse Art-Net 4.
- **macOS:** Written in **Swift**, **SwiftUI/AppKit**, **Apple Metal**, and **Metal Shading Language (MSL)**, with AVFoundation/FFmpeg decoding, Syphon input and output, and NDI input and output.

Clip processing feeds layer processing, optional nested group stages, and then the master stage. Off-air clip audition uses an independent preview playhead while program output stays isolated.

## Updates

- **Windows:** Configure automatic update checks in **Control -> Preferences & Layouts** or download the latest installer/portable ZIP from [ultimatevj.com/windows/](https://ultimatevj.com/windows/).
- **macOS (Homebrew):** Use **Settings -> Updates -> Check for Updates** and **Update and Restart**, or quit Ultimate VJ and run:

```sh
brew update
brew upgrade --cask weswalz/ultimatevj/ultimatevj
```

The [official tap](https://github.com/weswalz/homebrew-ultimatevj/blob/main/Casks/ultimatevj.rb) specifies the macOS version, archive URL, and SHA-256 checksum.

## Release scope & documentation

- **Documentation:** [Windows manual](https://ultimatevj.com/docs/windows/) · [macOS manual](https://ultimatevj.com/docs/) · [System requirements](https://ultimatevj.com/system-requirements/) · [Ultimate VJ vs Resolume](https://ultimatevj.com/compare/resolume/)
- **Current boundaries:** Third-party FFGL plug-in hosting, direct capture-card input, MIDI Clock, and SMPTE timecode are not currently implemented. Ableton Link synchronizes tempo and bar phase rather than transport start/stop. macOS recordings are silent H.264 `.mov`; Windows supports optional 48 kHz AAC audio in hardware H.264/HEVC `.mp4`.
- **Source status:** Free binary distribution does not mean open source. Application and RenderWave source code are not published here.

## Feedback & community

Join the [Ultimate VJ Discord](https://ultimatevj.com/connect/) or [open an issue](https://github.com/weswalz/ULTIMATEVJ-releases/issues/new) with your platform (**Windows** or **macOS**), app version and build, GPU model, OS version, steps to reproduce, and expected versus observed behavior. Review logs for private information before attaching them, and never attach venue media or credentials.
