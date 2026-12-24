<div align="center">

# FocaFrame (专业摄影边框水印 FocaFrame)

**Cross-platform EXIF photo border & watermark tool — 55 built-in gallery & film framing styles, one pure-Rust engine across Web, Desktop & Mobile**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/try%20online-mark.lenscript.cn-brightgreen)](https://mark.lenscript.cn/en/)
[![App Store](https://img.shields.io/badge/App%20Store-FocaFrame%20iOS%20v1.1.5-0D96F6?logo=apple&logoColor=white)](https://apps.apple.com/app/id6832382348)
[![QQ Group](https://img.shields.io/badge/QQ%20Group-824558022-12B7F5)](#community--support)

**中文版说明请看 [README.md](README.md)**

**This is the showcase repository for FocaFrame** (README and images only, no source code).
Questions, feedback and sample sharing go to **[this repository's Issues](https://github.com/zhousodo/MarkLenscript/issues)**.

**Try online (English): [mark.lenscript.cn/en/](https://mark.lenscript.cn/en/)** ([中文版](https://mark.lenscript.cn/)) · **iOS / iPadOS (v1.1.5): [Apple App Store](https://apps.apple.com/app/id6832382348)** · **Global Hub: [cameraworkflow.com](https://cameraworkflow.com/)** · **10 Free Film LUTs: [LUTsHub](https://lutshub.com/free-luts)** · **18+ Free Lab Tools: [cameraworkflow.com/lab/](https://cameraworkflow.com/lab/)** · **AI/C2PA Metadata Remover: [cameraworkflow.com/lab/ai-metadata-remover/](https://cameraworkflow.com/lab/ai-metadata-remover/)**

<img src="images/hero.jpg" width="640" alt="FocaFrame photo EXIF border example: cream caption style with camera model, lens, exposure parameters, date, signature and brand mark">

</div>

## What it does

FocaFrame frames your photos with a refined EXIF caption bar or gallery mat — camera model,
lens, aperture/shutter/ISO, timestamp, your signature, and camera mark. All **55 built-in styles** are
driven by one pure-Rust engine. It never overwrites your source file and
never downscales the output: JPEG is re-encoded at quality 100 with 4:4:4 (no chroma
subsampling), PNG is pixel-lossless, and Display P3 / Adobe RGB ICC color profiles are preserved end-to-end (`APP2` / `iCCP`).

JPEG / PNG / **11 camera RAW formats** (`ARW, CR2, CR3, NEF, DNG, RAF, RW2, ORF, SRW, PEF, TIF`) are supported (convert HEIC to JPEG first on Web; HEIC metadata is preserved natively on Mobile). Load many photos at once to
batch-process them and export at full resolution. The five displayed
fields — camera, lens, exposure settings, date & credit, brand logo — can be switched on or
off individually where supported by each style, and Chinese camera names and credits render correctly on
every style. All fixed text in the watermark is English; only the credit and camera model
you type yourself can be Chinese.

Feature-comparable to [Semi-Utils](https://github.com/leslievan/semi-utils), built as a
Rust rewrite with more styles and multi-platform support (Apache-2.0).

## Multi-platform clients, one engine

- **Browser (WebAssembly)** — nothing to install, all 55 styles free online: **[mark.lenscript.cn](https://mark.lenscript.cn/)** ([English](https://mark.lenscript.cn/en/))
- **Desktop app (`FocaFrame`)** (Windows / macOS / Linux, built with Tauri)
- **Local web app** — start a small local server and use it from your browser
- **Command-line tool** — batch processing and scripting
- **iOS & iPadOS app (v1.1.5)** — **[Download on Apple App Store](https://apps.apple.com/app/id6832382348)** (all 55 styles live preview, 9 classic styles free forever with no login, native HEIC EXIF retention, and responsive iPad darkroom)
- **Android app** (`FocaFrame` / `专业摄影边框水印`)

All clients share the same rendering engine and style catalog. Same output, different
interfaces.

## Your photos never leave your device

**Nothing is uploaded.** Browser, desktop, mobile, or CLI — every client renders locally, and no
photo ever touches a server. GPS location data is stripped from the output by default.

FocaFrame's optional **anonymous usage statistics follow a consent-based (`consent_based`) policy**: off by default, enabled only with your explicit opt-in consent (and switchable off anytime in settings). Only feature-usage counts are sent — never photos, filenames, or shooting
metadata, and no device identifier is stored on your machine.

## Style gallery (55 built-in styles, all rendered from the same test photo)

| | | |
|:---:|:---:|:---:|
| <img src="images/styles/matte-glass.jpg" alt="photo watermark style: frosted matte glass bar extending from the photo edge"> **Matte Glass** | <img src="images/styles/press-proof.jpg" alt="photo watermark style: prepress proof sheet with crop marks, registration targets and CMYK bars"> **Press Proof** | <img src="images/styles/contact-proof.jpg" alt="photo watermark style: black film contact-sheet rebate with red grease-pencil crop marks"> **Contact Proof** |
| <img src="images/styles/morandi-plinth.jpg" alt="photo watermark style: oat-gray gallery wall paired with a sage-toned plinth bar"> **Morandi Plinth** | <img src="images/styles/gallery-glow.jpg" alt="photo watermark style: dark graphite gallery room with warm glow, hairline rule and ivory caption"> **Gallery Glow** | <img src="images/styles/shade-canopy.jpg" alt="photo watermark style: pine-green caption bar with light typography and centered logo"> **Shade Canopy** |
| <img src="images/styles/frost-keyline.jpg" alt="photo watermark style: cool frost-gray paper border with graphite typography"> **Frost Keyline** | <img src="images/styles/indigo-shadow.jpg" alt="photo watermark style: deep slate-indigo bar with crisp light text"> **Indigo Shadow** | <img src="images/styles/standard-watermark.jpg" alt="photo watermark style: standard watermark bar with camera model, lens, exposure and brand logo"> **Standard** |
| <img src="images/styles/standard-watermark-2.jpg" alt="photo watermark style: rounded corners, shadow and padding for social sharing"> **Standard 2** | <img src="images/styles/cream-caption.jpg" alt="photo watermark style: cream caption bar with model, lens, parameters, date and signature"> **Cream Caption** | <img src="images/styles/midnight-gold.jpg" alt="photo watermark style: midnight gold bar for night street photography"> **Midnight Gold** |
| <img src="images/styles/editorial-topline.jpg" alt="photo watermark style: restrained editorial top bar, photo never cropped"> **Editorial Topline** | <img src="images/styles/technical-plate.jpg" alt="photo watermark style: dark technical plate with exposure parameters"> **Technical Plate** | <img src="images/styles/blurred-background.jpg" alt="photo watermark style: blurred background with centered frame"> **Blurred Background** |
| <img src="images/styles/soft-focus.jpg" alt="photo watermark style: rounded photo card floating on an enlarged blurred backdrop"> **Soft Focus** | <img src="images/styles/bottom-right-parameters.jpg" alt="photo watermark style: minimal parameters printed at the bottom right corner"> **Corner Parameters** | <img src="images/styles/centered-logo.jpg" alt="photo watermark style: centered brand logo with camera info"> **Centered Logo** |
| <img src="images/styles/dark-border.jpg" alt="photo watermark style: dark border with white text for night scenes"> **Dark Border** | <img src="images/styles/polaroid.jpg" alt="photo watermark style: polaroid paper with white margins and bottom caption"> **Polaroid** | <img src="images/styles/black-gallery.jpg" alt="photo watermark style: black gallery mat with white text, portfolio look"> **Black Gallery** |
| <img src="images/styles/minimal.jpg" alt="photo watermark style: light typeface with generous whitespace"> **Minimal** | <img src="images/styles/film-stamp.jpg" alt="photo watermark style: orange film date stamp at the bottom right"> **Film Stamp** | <img src="images/styles/magazine.jpg" alt="photo watermark style: minimal bar with generous whitespace, magazine cover look"> **Magazine** |
| <img src="images/styles/centered-caption.jpg" alt="photo watermark style: white frame with centered caption like a gallery label"> **Centered Caption** | <img src="images/styles/dark-polaroid.jpg" alt="photo watermark style: warm dark polaroid paper with cream text, vintage film mood"> **Dark Polaroid** | <img src="images/styles/floating-label.jpg" alt="photo watermark style: floating label printed subtly at the bottom left"> **Floating Label** |
| <img src="images/styles/corner-label.jpg" alt="photo watermark style: small model and date label at the top left corner"> **Corner Label** | <img src="images/styles/minimal-centered.jpg" alt="photo watermark style: brand logo and model centered at the photo bottom"> **Minimal Centered** | <img src="images/styles/centered-two-line.jpg" alt="photo watermark style: logo and model on one line, parameters on the second, centered"> **Centered Two-Line** |
| <img src="images/styles/minimal-zine.jpg" alt="photo watermark style: indie zine poster layout with oversized camera model and vermilion block"> **Minimal Zine** | <img src="images/styles/zine-cutout.jpg" alt="photo watermark style: small letterpressed paper card at the lower left with a vermilion index bar"> **Zine Cutout** | <img src="images/styles/kodak-35mm-film.jpg" alt="photo watermark style: 35mm film strip with sprocket holes and Kodak yellow edge print"> **Kodak 35mm Film** |
| <img src="images/styles/medium-format-film.jpg" alt="photo watermark style: 120 medium format rounded black frame with vertical KODAK edge and frame number"> **Medium-Format Film** | <img src="images/styles/indigo-night.jpg" alt="photo watermark style: deep indigo bar with amber monospaced exposure data"> **Indigo Night** | <img src="images/styles/darkroom.jpg" alt="photo watermark style: near-black mat with safelight-red monochrome type"> **Darkroom** |
| <img src="images/styles/museum-label.jpg" alt="photo watermark style: warm paper with a left-aligned four-line gallery caption"> **Museum Label** | <img src="images/styles/keyline-print.jpg" alt="photo watermark style: cool baryta-white mat with a black keyline around the photo"> **Keyline Print** | <img src="images/styles/cine-subtitle.jpg" alt="photo watermark style: letterbox bars with a subtitle-style date line as the hero element"> **Cine Subtitle** |
| <img src="images/styles/slim-bar.jpg" alt="photo watermark style: ultra-thin light bar, camera on the left, settings and credit on the right"> **Slim Bar** | <img src="images/styles/slim-bar-dark.jpg" alt="photo watermark style: ultra-thin dark bar, camera on the left, settings and credit on the right"> **Slim Bar Dark** | <img src="images/styles/split-bar.jpg" alt="photo watermark style: terracotta colour block holds the camera and lens, cream side carries settings and date"> **Split Bar** |
| <img src="images/styles/seal-note.jpg" alt="photo watermark style: moon-white paper with double hairlines and a tiny blank vermilion seal following the signature"> **Seal Note** | <img src="images/styles/viewfinder-osd.jpg" alt="photo watermark style: corner brackets and a green focus dot, camera and credit in the top corners, exposure centred below"> **Viewfinder** | <img src="images/styles/generic-film-rebate.jpg" alt="photo watermark style: unbranded 35mm rebate with sprocket holes, edge print and frame number"> **Film Rebate** |
| <img src="images/styles/book-cover.jpg" alt="photo watermark style: deep green cover bands top and bottom, camera name letterspaced like a paperback title"> **Book Cover** | <img src="images/styles/sage-line.jpg" alt="photo watermark style: cool sage paper with one centred caption line beneath a short accent rule"> **Sage Line** | <img src="images/styles/receipt.jpg" alt="photo watermark style: thermal-receipt table of labels and values with monospaced exposure figures and a barcode footer"> **Receipt** |
| <img src="images/styles/blueprint.jpg" alt="photo watermark style: deep navy drawing sheet with an engineering title block holding model, lens and four spec cells"> **Blueprint** | <img src="images/styles/day-stamp.jpg" alt="photo watermark style: calendar-page bottom bar with the shooting day in large ink numerals and the month in vermilion"> **Day Stamp** | <img src="images/styles/obi-strip.jpg" alt="photo watermark style: Japanese obi band down the left edge with a persimmon year block above a slim column of exposure data"> **Obi Strip** |
| <img src="images/styles/side-panel.jpg" alt="photo watermark style: light spec ledger on the right, body and lens on top, four exposure readings row by row"> **Side Panel** | <img src="images/styles/side-panel-dark.jpg" alt="photo watermark style: the side panel in charcoal, made for high-key frames and darker sets"> **Side Panel Dark** | <img src="images/styles/spec-chips.jpg" alt="photo watermark style: four rounded chips carry the exposure data, the focal-length chip inverted for emphasis"> **Spec Chips** |
| <img src="images/styles/palette-strip.jpg" alt="photo watermark style: white bar with five colour swatches sampled from the photo, plus camera, settings and credit"> **Palette Strip** | | |

> Gallery images are compressed previews; actual exports are full-resolution at original
> quality. All samples were rendered by the CLI from the same test photo.

## Try it online & official links

- **Free Web App (WebAssembly)**: **[https://mark.lenscript.cn/en/](https://mark.lenscript.cn/en/)** ([中文](https://mark.lenscript.cn/)) — open in any browser, no install needed, all 55 styles processed locally with zero uploads ([Honest 6-Tool EXIF Frame Comparison](https://mark.lenscript.cn/en/compare/)).
- **iOS / iPadOS App (v1.1.5)**: **[Apple App Store (`id6832382348`)](https://apps.apple.com/app/id6832382348)** — native HEIC EXIF retention, multi-photo batch export, and 9 free-forever classic styles (no login required; global storefronts outside Mainland China).
- **Official Product Page & Global Hub**: **[cameraworkflow.com](https://cameraworkflow.com/)** ([简体中文官网](https://lenscript.cn/)) · **[FocaFrame Product Guide](https://cameraworkflow.com/products/mark/)** — full platform availability, privacy details, and framing guides.
- **Companion Film LUT Studio**: **[LUTsHub (`lutshub.com`)](https://lutshub.com/)** ([10 Free `.cube` LUTs — No Sign-Up](https://lutshub.com/free-luts) · [Live Browser LUT Preview](https://lutshub.com/lut-preview)) & **[ToneDeck 2.0 (CN)](https://tonedeck.lenscript.cn/zh)** — 100% browser-local WebGL2 film darkroom (182 film & camera Log looks, 45 camera Log spaces, 21 export formats; optional **`$4.99` Creator Pack / `$19.99` Founder Lifetime** one-time buyout, CN `¥9.9 / ¥59.9`, zero subscriptions).
- **18+ Free Zero-Upload Photography Lab Tools**: **[cameraworkflow.com/lab/](https://cameraworkflow.com/lab/)** — [AI Metadata & C2PA Lossless Remover](https://cameraworkflow.com/lab/ai-metadata-remover/), [Browser Shutter Count Checker](https://cameraworkflow.com/lab/shutter-count/), [EXIF/GPS Privacy Inspector](https://cameraworkflow.com/lab/exif/), [Nikon `.NP3/.YF4` Recipe Converter](https://cameraworkflow.com/lab/nikon-np3/), [Custom Shutter Sound Creator](https://cameraworkflow.com/lab/shutter-sound/), [166-Camera Wireless Protocol Study (CC-BY-4.0)](https://cameraworkflow.com/lab/camera-protocols-2026/), and [SolPin NOAA Sun & Milky Way Planner](https://cameraworkflow.com/products/solpin/sun/).

## Lenscript Ecosystem (9 Mobile Apps + LUTsHub / ToneDeck)

FocaFrame is part of the **[Lenscript / CameraWorkflow.com](https://cameraworkflow.com/)** local-first software matrix ([all products](https://cameraworkflow.com/products/) — **8 mobile apps live** on global Apple App Store storefronts outside Mainland China; 1 currently pending Apple App Store review with Android available):

| App | What it does | iOS / Platform Status | Official Links |
|---|---|---|---|
| **FocaFrame** | 55 gallery & film EXIF photo borders via pure-Rust engine with mandatory GPS strip | Live on Global App Store (`v1.1.5`) · Web / Android | [Web](https://mark.lenscript.cn/en/) · [App Store](https://apps.apple.com/app/id6832382348) |
| **Zlens** | 166-camera wireless remote, live view LUT monitor & full-size RAW transfer (`1/166` Sony α7C II E0 hardware-verified + 165 protocol-archived) | Live on Global App Store (`v0.0.57`) · Android | [Product Page](https://cameraworkflow.com/products/zlens/) · [App Store](https://apps.apple.com/app/id6829698468) |
| **Zimuth** | Apache-2.0 Nikon Z Wi-Fi / USB-C / UVC field monitor (hardware-verified on ZR, Z9, Z5II) | Live on Global App Store (`v1.0.1`) · Android | [Product Page](https://cameraworkflow.com/products/zimuth/) · [App Store](https://apps.apple.com/app/id6840709103) |
| **Zpocket** | Independent wireless monitor, teleprompter & LUT studio for Osmo Pocket 4 Pro/4/3/Nano | Live on Global App Store (`v0.4.5`) · Android | [Product Page](https://cameraworkflow.com/products/zpocket/) · [App Store](https://apps.apple.com/app/id6840709651) |
| **SolPin** | Offline NOAA sun/golden hour/Milky Way planner, 3D compass horizon & 133 photo spots | Live on Global App Store (`v1.2.4`) · Web & Android | [Product Page](https://cameraworkflow.com/products/solpin/) · [App Store](https://apps.apple.com/app/id6839016077) |
| **KataPose** | 108 live AR portrait pose guides across 34 scenes, 459 offline voice cues & film darkroom | Live on Global App Store (`v1.3.4`) · Android | [Product Page](https://cameraworkflow.com/products/katapose/) · [App Store](https://apps.apple.com/app/id6839091223) |
| **PopWalk** | Offline 3D miniature street photo-walk journal & 60fps reels from camera roll EXIF | Live on Global App Store (`v1.1.4`) · Android | [Product Page](https://cameraworkflow.com/products/buji/) · [App Store](https://apps.apple.com/app/id6840709245) |
| **PinWake** | Saved-place map (30+ platform link parsing + 10-screenshot OCR) & 200m walking radar | Live on Global App Store (`v1.0.6`) · Android | [Product Page](https://cameraworkflow.com/products/pinwake/) · [App Store](https://apps.apple.com/app/id6839090366) |
| **OvaNote** | Standalone local-first personal wellness journal isolated from photography apps (non-diagnostic) | Pending iOS Review (`v0.2.4`) · Android Live | [Product Page](https://cameraworkflow.com/products/ovanote/) |
| **LUTsHub / ToneDeck** | 60fps browser-local WebGL2 film darkroom & 3D LUT gallery (10 free `.cube` LUTs, 182 looks, 45 camera Logs · `$4.99/$19.99` buyout) | Live on Web | [lutshub.com](https://lutshub.com/) · [Free LUTs](https://lutshub.com/free-luts) · [ToneDeck CN](https://tonedeck.lenscript.cn/zh) |

## Community & support

FocaFrame is built and maintained by **[Lenscript (光子方程) / CameraWorkflow.com](https://cameraworkflow.com/)**, an independent developer team focused on local-first photography software with zero cloud uploads and zero mandatory subscriptions.

- **Issues & Feedback**: Open a thread in **[GitHub Issues](https://github.com/zhousodo/MarkLenscript/issues)** or email `donaldkuke@gmail.com`.
- **QQ Community (CN)**: `824558022` — questions, feedback, troubleshooting, and sample sharing.
- **Support Independent Development**:
  - Star **[github.com/zhousodo/MarkLenscript](https://github.com/zhousodo/MarkLenscript)** ⭐ to help other photographers discover the tool.
  - Try the optional one-time buyout in **[FocaFrame iOS (`id6832382348`)](https://apps.apple.com/app/id6832382348)** or grab **[10 Free Film LUTs on LUTsHub](https://lutshub.com/free-luts)** (`$4.99` Creator Pack / `$19.99` Founder Lifetime, zero subscriptions).

The web and CLI editions stay free to use. Optional tipping (China regional WeChat / Alipay) unlocks nothing — every free feature stays available either way. Minors should ask a guardian first.

<div align="center">

| WeChat | Alipay |
|:---:|:---:|
| <img src="support/wechat.jpg" width="180" alt="WeChat tipping QR code"> | <img src="support/alipay.jpg" width="180" alt="Alipay tipping QR code"> |

</div>

## Acknowledgements

**[Semi-Utils](https://github.com/leslievan/semi-utils)** (Apache-2.0) — the blueprint and
starting point for this project. Thanks to leslievan and every contributor for the
groundwork.

## About this repository & Disclaimer

This repository is the user-facing showcase for FocaFrame: README and images only,
**no source code**. The source code and development docs are not public; this repository
only carries the user-facing introduction and sample renders.

FocaFrame's core engine is an Apache-2.0 derivative work (based on Semi-Utils, Apache-2.0). The text and
images in this showcase repository are
likewise provided under the [Apache-2.0 license](LICENSE).

> **Disclaimer**: This application reads EXIF shooting metadata locally on your device solely to generate framed photo borders. It is an independent third-party photography utility and has no official affiliation with, endorsement from, or sponsorship by any camera or lens manufacturer. Camera and lens names or logos are trademarks of their respective owners and are shown solely to illustrate local EXIF metadata rendering.
