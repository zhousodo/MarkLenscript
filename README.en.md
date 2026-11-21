<div align="center">

# FocaFrame (专业摄影边框水印 FocaFrame)

**Cross-platform EXIF photo border & watermark tool — gallery & film framing styles, one pure-Rust engine across Web, Desktop & Mobile**

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Website](https://img.shields.io/badge/try%20it%20online-mark.lenscript.cn-brightgreen)](https://mark.lenscript.cn)
[![QQ Group](https://img.shields.io/badge/QQ%20Group-824558022-12B7F5)](#community--support)

**中文版说明请看 [README.md](README.md)**

**This is the showcase repository for FocaFrame** (README and images only, no source code).
Questions, feedback and sample sharing go to **[this repository's Issues](https://github.com/zhousodo/MarkLenscript/issues)**.

**Try it online: [mark.lenscript.cn](https://mark.lenscript.cn)**

<img src="images/hero.jpg" width="640" alt="FocaFrame photo EXIF border example: cream caption style with camera model, lens, exposure parameters, date, signature and brand mark">

</div>

## What it does

FocaFrame frames your photos with a refined EXIF caption bar or gallery mat — camera model,
lens, aperture/shutter/ISO, timestamp, your signature, and camera mark. All styles are
driven by one pure-Rust engine. It never overwrites your source file and
never downscales the output: JPEG is re-encoded at quality 100 with 4:4:4 (no chroma
subsampling), PNG is pixel-lossless.

JPEG / PNG / RAW are supported (convert HEIC to JPEG first on Web; HEIC metadata is preserved natively on Mobile). Load many photos at once to
batch-process them and export at full resolution. The five displayed
fields — camera, lens, exposure settings, date & credit, brand logo — can be switched on or
off individually where supported by each style, and Chinese camera names and credits render correctly on
every style. All fixed text in the watermark is English; only the credit and camera model
you type yourself can be Chinese.

Feature-comparable to [Semi-Utils](https://github.com/leslievan/semi-utils), built as a
Rust rewrite with more styles and multi-platform support (Apache-2.0).

## Multi-platform clients, one engine

- **Browser (WebAssembly)** — nothing to install, just open **[mark.lenscript.cn](https://mark.lenscript.cn)**
- **Desktop app (`FocaFrame`)** (Windows / macOS / Linux, built with Tauri)
- **Local web app** — start a small local server and use it from your browser
- **Command-line tool** — batch processing and scripting
- **iOS & Android mobile app** (`FocaFrame` / `专业摄影边框水印`)

All clients share the same rendering engine and style catalog. Same output, different
interfaces.

## Your photos never leave your device

**Nothing is uploaded.** Browser, desktop, mobile, or CLI — every client renders locally, and no
photo ever touches a server. GPS location data is stripped from the output by default.

FocaFrame's optional **anonymous usage statistics follow a consent-based (`consent_based`) policy**: off by default, enabled only with your explicit opt-in consent (and switchable off anytime in settings). Only feature-usage counts are sent — never photos, filenames, or shooting
metadata, and no device identifier is stored on your machine.

## Style gallery (47 built-in styles, all rendered from the same test photo)

| | | |
|:---:|:---:|:---:|
| <img src="images/styles/standard-watermark.jpg" alt="photo watermark style: standard watermark bar with camera model, lens, exposure and brand logo"> **Standard** | <img src="images/styles/standard-watermark-2.jpg" alt="photo watermark style: rounded corners, shadow and padding for social sharing"> **Standard 2** | <img src="images/styles/cream-caption.jpg" alt="photo watermark style: cream caption bar with model, lens, parameters, date and signature"> **Cream Caption** |
| <img src="images/styles/midnight-gold.jpg" alt="photo watermark style: midnight gold bar for night street photography"> **Midnight Gold** | <img src="images/styles/editorial-topline.jpg" alt="photo watermark style: restrained editorial top bar, photo never cropped"> **Editorial Topline** | <img src="images/styles/technical-plate.jpg" alt="photo watermark style: dark technical plate with exposure parameters"> **Technical Plate** |
| <img src="images/styles/blurred-background.jpg" alt="photo watermark style: blurred background with centered frame"> **Blurred Background** | <img src="images/styles/soft-focus.jpg" alt="photo watermark style: rounded photo card floating on an enlarged blurred backdrop"> **Soft Focus** | <img src="images/styles/bottom-right-parameters.jpg" alt="photo watermark style: minimal parameters printed at the bottom right corner"> **Corner Parameters** |
| <img src="images/styles/centered-logo.jpg" alt="photo watermark style: centered brand logo with camera info"> **Centered Logo** | <img src="images/styles/dark-border.jpg" alt="photo watermark style: dark border with white text for night scenes"> **Dark Border** | <img src="images/styles/polaroid.jpg" alt="photo watermark style: polaroid paper with white margins and bottom caption"> **Polaroid** |
| <img src="images/styles/black-gallery.jpg" alt="photo watermark style: black gallery mat with white text, portfolio look"> **Black Gallery** | <img src="images/styles/minimal.jpg" alt="photo watermark style: light typeface with generous whitespace"> **Minimal** | <img src="images/styles/film-stamp.jpg" alt="photo watermark style: orange film date stamp at the bottom right"> **Film Stamp** |
| <img src="images/styles/magazine.jpg" alt="photo watermark style: minimal bar with generous whitespace, magazine cover look"> **Magazine** | <img src="images/styles/centered-caption.jpg" alt="photo watermark style: white frame with centered caption like a gallery label"> **Centered Caption** | <img src="images/styles/dark-polaroid.jpg" alt="photo watermark style: warm dark polaroid paper with cream text, vintage film mood"> **Dark Polaroid** |
| <img src="images/styles/floating-label.jpg" alt="photo watermark style: floating label printed subtly at the bottom left"> **Floating Label** | <img src="images/styles/corner-label.jpg" alt="photo watermark style: small model and date label at the top left corner"> **Corner Label** | <img src="images/styles/minimal-centered.jpg" alt="photo watermark style: brand logo and model centered at the photo bottom"> **Minimal Centered** |
| <img src="images/styles/centered-two-line.jpg" alt="photo watermark style: logo and model on one line, parameters on the second, centered"> **Centered Two-Line** | <img src="images/styles/minimal-zine.jpg" alt="photo watermark style: indie zine poster layout with oversized camera model and vermilion block"> **Minimal Zine** | <img src="images/styles/zine-cutout.jpg" alt="photo watermark style: small letterpressed paper card at the lower left with a vermilion index bar"> **Zine Cutout** |
| <img src="images/styles/kodak-35mm-film.jpg" alt="photo watermark style: 35mm film strip with sprocket holes and Kodak yellow edge print"> **Kodak 35mm Film** | <img src="images/styles/medium-format-film.jpg" alt="photo watermark style: 120 medium format rounded black frame with vertical KODAK edge and frame number"> **Medium-Format Film** | <img src="images/styles/indigo-night.jpg" alt="photo watermark style: deep indigo bar with amber monospaced exposure data"> **Indigo Night** |
| <img src="images/styles/darkroom.jpg" alt="photo watermark style: near-black mat with safelight-red monochrome type"> **Darkroom** | <img src="images/styles/museum-label.jpg" alt="photo watermark style: warm paper with a left-aligned four-line gallery caption"> **Museum Label** | <img src="images/styles/keyline-print.jpg" alt="photo watermark style: cool baryta-white mat with a black keyline around the photo"> **Keyline Print** |
| <img src="images/styles/cine-subtitle.jpg" alt="photo watermark style: letterbox bars with a subtitle-style date line as the hero element"> **Cine Subtitle** | <img src="images/styles/slim-bar.jpg" alt="photo watermark style: ultra-thin light bar, camera on the left, settings and credit on the right"> **Slim Bar** | <img src="images/styles/slim-bar-dark.jpg" alt="photo watermark style: ultra-thin dark bar, camera on the left, settings and credit on the right"> **Slim Bar Dark** |
| <img src="images/styles/split-bar.jpg" alt="photo watermark style: terracotta colour block holds the camera and lens, cream side carries settings and date"> **Split Bar** | <img src="images/styles/seal-note.jpg" alt="photo watermark style: moon-white paper with double hairlines and a tiny blank vermilion seal following the signature"> **Seal Note** | <img src="images/styles/viewfinder-osd.jpg" alt="photo watermark style: corner brackets and a green focus dot, camera and credit in the top corners, exposure centred below"> **Viewfinder** |
| <img src="images/styles/generic-film-rebate.jpg" alt="photo watermark style: unbranded 35mm rebate with sprocket holes, edge print and frame number"> **Film Rebate** | <img src="images/styles/book-cover.jpg" alt="photo watermark style: deep green cover bands top and bottom, camera name letterspaced like a paperback title"> **Book Cover** | <img src="images/styles/sage-line.jpg" alt="photo watermark style: cool sage paper with one centred caption line beneath a short accent rule"> **Sage Line** |
| <img src="images/styles/receipt.jpg" alt="photo watermark style: thermal-receipt table of labels and values with monospaced exposure figures and a barcode footer"> **Receipt** | <img src="images/styles/blueprint.jpg" alt="photo watermark style: deep navy drawing sheet with an engineering title block holding model, lens and four spec cells"> **Blueprint** | <img src="images/styles/day-stamp.jpg" alt="photo watermark style: calendar-page bottom bar with the shooting day in large ink numerals and the month in vermilion"> **Day Stamp** |
| <img src="images/styles/obi-strip.jpg" alt="photo watermark style: Japanese obi band down the left edge with a persimmon year block above a slim column of exposure data"> **Obi Strip** | <img src="images/styles/side-panel.jpg" alt="photo watermark style: light spec ledger on the right, body and lens on top, four exposure readings row by row"> **Side Panel** | <img src="images/styles/side-panel-dark.jpg" alt="photo watermark style: the side panel in charcoal, made for high-key frames and darker sets"> **Side Panel Dark** |
| <img src="images/styles/spec-chips.jpg" alt="photo watermark style: four rounded chips carry the exposure data, the focal-length chip inverted for emphasis"> **Spec Chips** | <img src="images/styles/palette-strip.jpg" alt="photo watermark style: white bar with five colour swatches sampled from the photo, plus camera, settings and credit"> **Palette Strip** | |

> Gallery images are compressed previews; actual exports are full-resolution at original
> quality. All samples were rendered by the CLI from the same test photo.

## Try it online

**[mark.lenscript.cn](https://mark.lenscript.cn)** — open it in any browser, no install
needed. Your photos are processed inside your own browser and never leave your device.

## Community & support

FocaFrame is built and maintained by a single student who loves photography.

- **QQ group: 824558022** — questions, feedback, troubleshooting, and sample sharing.
- If you find it useful, please star this repository
  [github.com/zhousodo/MarkLenscript](https://github.com/zhousodo/MarkLenscript) ⭐ — that is
  the most direct way to support an independent developer.

The web and CLI editions stay free to use. If FocaFrame ever helped you share a photo you were proud
of, an optional tip helps cover servers, domains, test devices, and multi-platform work.
Tipping unlocks nothing — every feature stays available either way. Minors should ask a
guardian first.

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
