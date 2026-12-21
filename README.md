<p align="center">
  <img src="assets/ultimatevj.svg" width="112" height="112" alt="Ultimate VJ">
</p>

<h1 align="center">Ultimate VJ</h1>

<p align="center"><strong>Free live VJ software for Windows.</strong><br>
Native Rust + Vulkan 1.3. No account, watermark, or license fee.</p>

<p align="center">
  <a href="https://ultimatevj.com/windows/"><img src="https://img.shields.io/badge/Windows-0.1.6%20Public%20Beta-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 0.1.6 Public Beta"></a>
  <a href="https://ultimatevj.com/"><img src="https://img.shields.io/badge/Free-No%20Watermark-2ea44f?style=for-the-badge" alt="Free and no watermark"></a>
  <a href="https://ultimatevj.com/windows/"><img src="https://img.shields.io/badge/Rust%20%2B%20Vulkan-1.3-dea584?style=for-the-badge" alt="Rust + Vulkan 1.3"></a>
  <a href="https://ultimatevj.com/releases/"><img src="https://img.shields.io/badge/macOS-0.6.0%20Beta%202-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS 0.6.0 Beta 2"></a>
  <a href="https://discord.gg/TAHWzMyUCB"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord community"></a>
</p>

<p align="center">
  <a href="https://ultimatevj.com/download/windows/0.1.6/installer"><img src="https://img.shields.io/badge/Download-Signed%20Windows%20Installer-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Download the signed Windows installer"></a>
  &nbsp;
  <a href="https://ultimatevj.com/download/windows/0.1.6/portable"><img src="https://img.shields.io/badge/Download-Portable%20ZIP-24292f?style=for-the-badge" alt="Download the portable Windows ZIP"></a>
</p>

<p align="center">
  <a href="https://ultimatevj.com/download/windows/0.1.6/installer"><strong>ULTIMATEVJ-0.1.6-Setup.exe</strong></a> ·
  <a href="https://ultimatevj.com/download/windows/0.1.6/portable">ULTIMATEVJ-0.1.6-windows-x64.zip</a> ·
  <a href="https://ultimatevj.com/windows/">Windows page</a> ·
  <a href="https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.1.6">Release notes</a> ·
  <a href="https://ultimatevj.com/docs/windows/">Windows manual</a> ·
  <a href="https://discord.gg/TAHWzMyUCB">Discord</a> ·
  <a href="https://www.facebook.com/groups/2548783355626629">Facebook Group</a>
</p>

<p align="center">The signed installer checks your GPU and drivers before setup. <code>ultimatevj.exe</code> then selects Vulkan 1.3 DirectComposition, a hybrid-laptop swapchain fallback, or Vulkan 1.2 compatibility mode, with automatic crash recovery.</p>

<p align="center">
  <img src="assets/uvj-windows-ui.png" width="100%" alt="Ultimate VJ Windows Console UI with the five-layer clip matrix, effects, Preview, and Program">
</p>

<p align="center"><sub>Windows 0.1.6 Console UI: five-layer Starter Template, clip matrix, RenderWave FX, Preview, and Program.</sub></p>

Ultimate VJ is free live video mixing software and a free Resolume alternative. The Windows edition is the current flagship: mix clips, stacked GPU effects, editable animated text, and 28 built-in RenderWave shaders for personal projects, live shows, or paid gigs. Windows and macOS share the cross-platform `.uvj` show file format.

Developed and published by [Wesley Walz](https://github.com/weswalz) at [ultimatevj.com](https://ultimatevj.com/). This repository distributes public binaries and release checksums; application and RenderWave source code are not published here.

## Current releases

| Platform | Current release | Engine & requirements | Downloads |
| --- | --- | --- | --- |
| **Windows** | **0.1.6 (Public Beta)** | Native Rust + Vulkan 1.3 · Windows 10 or later (64-bit x64) with a physical GPU | [Windows page](https://ultimatevj.com/windows/) · [Signed installer](https://ultimatevj.com/download/windows/0.1.6/installer) · [Portable ZIP](https://ultimatevj.com/download/windows/0.1.6/portable) · [Release notes](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.1.6) |
| **macOS** | **0.6.0 Beta 2** | Native Swift + Apple Metal · Apple Silicon (arm64) & macOS 26 Tahoe or later | [Direct ZIP](https://ultimatevj.com/download/mac/0.6.0) · [Release notes](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.6.0) |

## Install on Windows (0.1.6 Public Beta)

Start with the **signed GPU-checking installer**. It inspects your GPU and drivers before setup, and if an update is needed it opens the official driver pages for [NVIDIA](https://www.nvidia.com/en-us/drivers/), [AMD](https://www.amd.com/en/support/download/drivers.html), and [Intel](https://www.intel.com/content/www/us/en/download/785597/intel-arc-iris-xe-graphics-windows.html).

After install, `ultimatevj.exe` picks the best graphics route at launch:

1. **Vulkan 1.3 DirectComposition** — preferred path on supported GPUs
2. **Vulkan 1.3 swapchain fallback** — keeps the discrete GPU active on hybrid laptops
3. **Vulkan 1.2 compatibility mode** — older GPUs that cannot run the Vulkan 1.3 path

If a launch fails, Ultimate VJ applies automatic crash recovery and shows driver guidance. No Vulkan SDK is required.

| | Signed installer | Portable ZIP |
| --- | --- | --- |
| **File** | [`ULTIMATEVJ-0.1.6-Setup.exe`](https://ultimatevj.com/download/windows/0.1.6/installer) | [`ULTIMATEVJ-0.1.6-windows-x64.zip`](https://ultimatevj.com/download/windows/0.1.6/portable) |
| **Best for** | Daily machines and venue rigs | USB drives, side-by-side testing, restricted PCs |
| **GPU check** | Checks GPU and drivers before install | Same engine; launch `ultimatevj.exe` after extracting |
| **Updates** | Automatic check + signed **Update and Restart** | Notification; extract the new ZIP manually |

**Requirements:** Windows 10 or later, 64-bit x64. ARM64 Windows is not supported. Use a physical discrete or integrated GPU; virtual software rasterizers and remote headless adapters are not supported.

1. Download the [signed installer](https://ultimatevj.com/download/windows/0.1.6/installer) from [ultimatevj.com/windows/](https://ultimatevj.com/windows/).
2. Run `ULTIMATEVJ-0.1.6-Setup.exe` and follow the GPU check prompts.
3. Launch Ultimate VJ from the Start menu. Fresh installs open the five-layer Starter Template.

For portable use, extract the entire ZIP to a permanent folder and run `ultimatevj.exe`. Keep the bundled DLLs beside the executable.

Verify SHA-256 hashes on [ultimatevj.com/releases/](https://ultimatevj.com/releases/) or in the [v0.1.6 release assets](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.1.6):

- Installer: `21759ffb0883aaf22d04e976b1831308e23aa27eb13edd3f9e48c6077b85f5b6`
- Portable ZIP: `b01cc2b0be3695faf19936431230120f5aaafdb92e967166215c747226f937d3`

NDI 6 input and output need the free NDI 6 Runtime installed on the same PC. Read the [Windows manual](https://ultimatevj.com/docs/windows/) and [system requirements](https://ultimatevj.com/system-requirements/).

## Windows 0.1.6 capabilities

### Native Rust + Vulkan 1.3 engine

GPU compute DXV3, Hap / Hap Q / Hap Alpha, ProRes, D3D11VA H.264 / HEVC / AV1, GIF, APNG, stills, and audio. Runtime shader compilers ship with the app.

### Console UI

- Five-layer Starter Template
- Multi-bank clip matrix, up to 1024 columns
- First-class Layer Groups with group FX
- Blank adjustment clips
- Stage Tower A/B crossfader
- 52 transitions, cue points, and autopilot

### Effects and shaders

- **59** built-in Vulkan GPU effects, up to 64 per scope
- **24** blend modes
- **28** built-in RenderWave shaders with OKLab color controls and Content Hub
- Runtime **ISF**, **GLSL**, and **HLSL** import with no Vulkan SDK required

### Output Manager Pro

Multi-display slices, 4-corner perspective, polygon slices (3–32 vertices), smooth Bézier curves, 24×24 curved mesh warp, soft-edge projector blending, and Art-Net 4 LED (`UDP 6454`).

### Routing, audio, and control

- Spout2 and NDI 6 input/output
- WASAPI mic/line-in and system loopback audio modulation (3-band and 7-band FFT)
- Ableton Link
- 18 MIDI controller profiles with LED feedback and Pad LED color picker
- OSC 1.0 UDP
- Localhost REST / WebSocket / MCP API

### Recording and sets

Hardware H.264/HEVC `.mp4` with optional 48 kHz stereo AAC audio, plus ProRes `.mov`. Save portable cross-platform `.uvj` sets.

## Live stage and multi-display outputs

<p align="center">
  <img src="assets/uvj-venue-install.png" width="100%" alt="Live club and bar LED wall installation running Ultimate VJ across multiple screens">
</p>

<p align="center"><sub>Live multi-screen club and bar LED wall installation running Ultimate VJ.</sub></p>

Map independent displays from Output Manager Pro, warp and blend projectors, drive Art-Net 4 LED fixtures, and share the mix locally with Spout2 or over the network with NDI 6.

## RenderWave, built in

RenderWave sources generate frames on the GPU rather than playing a pre-rendered loop. Their controls and saved `.uvjshader` looks belong to the clip, so generated visuals sit in the same mix as imported media.

<table>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/megalasers-4k.png"><img src="assets/renderwave/megalasers-preview.png" width="640" alt="MEGALASERS: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>MEGALASERS</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/hypnotizer-4k.png"><img src="assets/renderwave/hypnotizer-preview.png" width="640" alt="Hypnotizer: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Hypnotizer</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/brass-tempest-4k.png"><img src="assets/renderwave/brass-tempest-preview.png" width="640" alt="Brass Tempest: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Brass Tempest</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/kaleido-flux-4k.png"><img src="assets/renderwave/kaleido-flux-preview.png" width="640" alt="Kaleido Flux: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Kaleido Flux</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/galactic-saturn-4k.png"><img src="assets/renderwave/galactic-saturn-preview.png" width="640" alt="GALACTIC SATURN: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>GALACTIC SATURN</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/neural-constellation-4k.png"><img src="assets/renderwave/neural-constellation-preview.png" width="640" alt="Neural Constellation: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Neural Constellation</strong></td>
  </tr>
</table>

<details>
<summary><strong>More built-in RenderWave 4K renders</strong></summary>

<table>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/crop-circles-v2-4k.png"><img src="assets/renderwave/crop-circles-v2-preview.png" width="640" alt="Crop Circles V2: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Crop Circles V2</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/neon-wave-4k.png"><img src="assets/renderwave/neon-wave-preview.png" width="640" alt="Neon Wave: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Neon Wave</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/grid-zoom-sandwich-v4-4k.png"><img src="assets/renderwave/grid-zoom-sandwich-v4-preview.png" width="640" alt="The Grid: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>The Grid</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/matrix-rain-3d-v3-4k.png"><img src="assets/renderwave/matrix-rain-3d-v3-preview.png" width="640" alt="Matrix Rain 3D V3: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Matrix Rain 3D V3</strong></td>
  </tr>
  <tr>
    <td width="50%" align="center"><a href="assets/renderwave/phantom-sigils-4k.png"><img src="assets/renderwave/phantom-sigils-preview.png" width="640" alt="Phantom Sigils: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Phantom Sigils</strong></td>
    <td width="50%" align="center"><a href="assets/renderwave/disco-lines-4k.png"><img src="assets/renderwave/disco-lines-preview.png" width="640" alt="Disco Lines: RenderWave output; open the 3840 x 2160 PNG"></a><br><strong>Disco Lines</strong></td>
  </tr>
</table>

</details>

<p align="center"><sub>Native 3840 x 2160 renders using built-in RenderWave shaders with selected control settings. Click an image to open its lossless 4K PNG.</sub></p>

## macOS (0.6.0 Beta 2)

macOS is a separate native edition: **Swift + Apple Metal**, Apple Silicon, and **macOS 26 Tahoe or later**. Intel Macs are not supported.

Download the arm64 ZIP from [ultimatevj.com/download/mac/0.6.0](https://ultimatevj.com/download/mac/0.6.0) or [GitHub Releases](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.6.0), extract it, and move `ULTIMATEVJ.app` into Applications. Public macOS builds are Developer ID signed and Apple notarized, with SHA-256 checksums on the release page.

macOS includes multi-display slices, Syphon and NDI routing, 27 Metal GPU effects, built-in RenderWave shaders, and silent H.264 `.mov` recording. Read the [macOS manual](https://ultimatevj.com/docs/).

<details>
<summary>Optional: Install via Homebrew</summary>

```sh
brew update
brew tap weswalz/ultimatevj
brew install --cask weswalz/ultimatevj/ultimatevj
```

The [official tap](https://github.com/weswalz/homebrew-ultimatevj/blob/main/Casks/ultimatevj.rb) specifies the macOS version, archive URL, and SHA-256 checksum.

</details>

## Windows and macOS at a glance

| Area | Windows 0.1.6 (Rust + Vulkan) | macOS 0.6.0 Beta 2 (Swift + Metal) |
| --- | --- | --- |
| Clip performance | Five-layer Starter Template, multi-bank clip matrix up to 1024 columns, Layer Groups with group FX, 52 transitions, Stage Tower A/B crossfader, cue points, autopilot | Multi-bank clip matrix, layers, nested groups, Fade/Dissolve/Wipe transitions, A/B crossfader, cue points, autopilot |
| Media & codecs | DXV3 (GPU compute), Hap / Hap Q / Hap Alpha, ProRes, D3D11VA H.264 / HEVC / AV1, GIF, APNG, stills, audio | DXV3, ProRes, H.264, HEVC, GIF, APNG, stills, synced file audio |
| Built-in GPU effects | **59** Vulkan GPU effects (up to 64 per scope) + 24 blend modes | **27** Metal GPU effects (up to 16 per scope) + saved effect presets + 14 blend modes |
| Generative & custom shaders | **28** RenderWave Vulkan shaders, Content Hub, plus runtime ISF, GLSL, and HLSL import | Built-in RenderWave Metal shaders with live controls and saved `.uvjshader` looks |
| Outputs & mapping | Output Manager Pro: multi-display slices, polygon slices, Bézier curves, 24×24 mesh warp, soft-edge blending, Art-Net 4 LED | Multi-display slices, rectangular crop, 4-corner perspective, built-in test card |
| App-to-app & network video | Spout2 input & output, NDI 6 input & output | Syphon input & output, NDI input & output |
| Audio, control & API | WASAPI mic/line-in & loopback, 3-band & 7-band FFT, Ableton Link, 18 MIDI profiles with LED feedback, OSC 1.0, localhost REST/WS/MCP | Live audio Bass/Mids/Highs modulation, Ableton Link, MIDI profiles with LED feedback, OSC, localhost REST/WS/MCP |
| Recording & sets | HW H.264 / HEVC `.mp4` with optional 48 kHz stereo AAC + ProRes `.mov`; cross-platform `.uvj` sets | Silent H.264 QuickTime `.mov`; cross-platform `.uvj` sets |

## Technical overview

Ultimate VJ is built from scratch on the independent RenderWave graphics architecture across two native engines:

- **Windows:** Written in **Rust** with **Vulkan** (`ash`), `egui`, `winit`, Win32 DirectComposition, GPU compute DXV3 and Hap decoding, D3D11VA hardware decode, bundled `shaderc_shared.dll` / `dxcompiler.dll` for runtime ISF/GLSL/HLSL shaders, Spout2, NDI 6, and Ultiverse Art-Net 4.
- **macOS:** Written in **Swift**, **SwiftUI/AppKit**, **Apple Metal**, and **Metal Shading Language (MSL)**, with AVFoundation/FFmpeg decoding, Syphon input and output, and NDI input and output.

Clip processing feeds layer processing, optional nested group stages, and then the master stage. Off-air clip audition uses an independent preview playhead while program output stays isolated.

## Updates

- **Windows:** Configure automatic update checks in **Control → Preferences & Layouts**, or download the latest [signed installer](https://ultimatevj.com/download/windows/0.1.6/installer) or [portable ZIP](https://ultimatevj.com/download/windows/0.1.6/portable) from [ultimatevj.com/windows/](https://ultimatevj.com/windows/). Installer copies can apply signed updates with **Update and Restart**.
- **macOS:** Save your set and quit Ultimate VJ, then install the latest [direct ZIP](https://ultimatevj.com/download/mac/0.6.0) from [GitHub Releases](https://github.com/weswalz/ULTIMATEVJ-releases/releases/tag/v0.6.0). Use **Settings → Updates → Check for Updates** when the app offers an in-app check.

## Release scope & documentation

- **Documentation:** [Windows manual](https://ultimatevj.com/docs/windows/) · [macOS manual](https://ultimatevj.com/docs/) · [System requirements](https://ultimatevj.com/system-requirements/) · [Ultimate VJ vs Resolume](https://ultimatevj.com/compare/resolume/) · [Website](https://ultimatevj.com/) · [All releases](https://github.com/weswalz/ULTIMATEVJ-releases/releases)
- **Current boundaries:** Third-party FFGL plug-in hosting, direct capture-card input, MIDI Clock, and SMPTE timecode are not currently implemented. Ableton Link synchronizes tempo and bar phase rather than transport start/stop. macOS recordings are silent H.264 `.mov`; Windows supports optional 48 kHz AAC audio in hardware H.264/HEVC `.mp4`.
- **Source status:** Free binary distribution does not mean open source. Application and RenderWave source code are not published here.

## Community, support & bug reporting

All bug reports, troubleshooting, and feature requests happen in our **Discord** — we do not track bugs via GitHub Issues:

- **Bug Reporting (Discord):** [Report a bug](https://discord.gg/n5KePMKzWY) — please include your platform (**Windows** or **macOS**), app version, GPU model and driver version, steps to reproduce, and expected vs. observed behavior. Review logs for private information before attaching them, and never attach venue media or credentials.
- **Feature Requests (Discord):** [Suggest a feature](https://discord.gg/XUM4jmD6sU)
- **Setup & Technical Support (Discord):** [Get help in Support](https://discord.gg/W2pgKbDHva)
- **General Community (Discord):** [Join the Discord](https://discord.gg/TAHWzMyUCB) · [All channels](https://ultimatevj.com/connect/)
- **Facebook Group:** [Join the Ultimate VJ Facebook Group](https://www.facebook.com/groups/2548783355626629) — share stage rigs, show photos, shader looks, controller layouts, and catch new release updates in your feed.
