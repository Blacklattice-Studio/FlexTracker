# FlexTracker Standard 1.0 — Disguise Designer Plugin

**Automated live-camera window tracking for Disguise Designer — by Blacklattice.**

FlexTracker automatically detects animated picture-in-picture windows in broadcast and live-show graphic overlays (`HAP`, `HAP Alpha`, `NotchLC`, and `ProRes .mov`), binds live `Video In` feeds or numbered preview cards, and generates clean, playback-ready **Disguise native layers** with strict aspect-ratio preservation, occlusion-resilient stabilization, and one-click dynamic alpha masks — **100% locally and offline**, with **zero external render engines** (no Notch, no RenderStream, zero playback overhead).

> **FlexTracker Standard 1.0** is released **free** for the Disguise community.

---

## Screenshots

### Main Workspace (Planar 2D Tracking & Camera Assignment)
![FlexTracker Standard 1.0 Main UI](screenshots/01-flextracker-standard-ui.png)

### Multi-Window Workflow Showcase
![FlexTracker Multi-Window Showcase](screenshots/03-flextracker-multi-window-showcase.png)

### Built-in About & Support Panel
![FlexTracker About & Support](screenshots/02-flextracker-about-support.png)

---

## Main Features

- **Flexible Local Window Detection**: Automatically detects moving picture-in-picture windows across transparent (`Auto alpha`, `Enclosed cutouts`, `Alpha cutouts`, `Outlines`), luminance (`White` / `Black`), and color-keyed broadcast overlays.
- **100% Native Disguise Playback**: Outputs clean native Disguise keyframes with strict aspect-ratio lock, per-channel framing (`Fill` / `Fit`), `Live X / Live Y` anchors, offsets, zoom, and direct `Video In` or preview-card assignment — zero plugin runtime overhead during show playback.
- **Occlusion-Resilient Stabilization**: Smooths unwanted edge jitter when foreground titles or animated elements pass across window edges, while preserving crisp cuts and real motion.
- **One-Click Dynamic Alpha Masks**: Generates per-channel in-place alpha mattes (`Standard 1280` / `1920 (Rec)`) with adjustable inset, inner feathering, and unused-mask cleanup.
- **Show-Safe Workflow Controls**:
  - **Uninterrupted Background Execution**: If the plugin panel is accidentally closed, active jobs continue cleanly in the background and automatically reattach or load completed results when reopened.
  - **Instant Pause / Resume**: Pause heavy background jobs with zero idle CPU usage during live rehearsals and resume seamlessly.
  - **Non-Destructive Backup & Restore**: Automatically backs up original camera parameters before writing and restores cleanly in one click.
- **100% Offline & Bilingual UI**: Self-contained Windows x64 runtime with zero cloud uploads; defaults to English with instant `English / 中文` switching.

> **About FlexTracker Pro**: Blacklattice also maintains an extended **FlexTracker Pro** edition with Native **2.5D Layer** and **MR / StageRender** spatial workflows (including live-unlocked 2D framing controls inside 2.5D/MR, 3D perspective tracking for tilted/curved stage screens, and 2560/Full-Resolution masks). Contact us via email if you'd like to learn more.

---

## Supported Designer Versions & Requirements

| Requirement | Specification |
| :--- | :--- |
| **Disguise Designer** | **r31 or newer** (tested through **r34.4.1**) |
| **Operating System** | Windows 10 / 11 (64-bit x64) |
| **Supported Overlay Media** | `.mov` (`HAP`, `HAP Alpha`, `NotchLC`, `ProRes 4444`) in project `objects/VideoFile` |
| **Designer Settings** | Local HTTP API & Python Execution enabled |
| **External Dependencies** | None — 100% offline self-contained runtime (no Notch / RenderStream required) |

---

## Download (Release)

Download the latest release package from the **Releases** tab on the right:

- **Version**: `v1.0.0` (`FlexTracker Standard 1.0`)
- **File**: `Blacklattice-FlexTracker-Standard-1.0-x64.zip`
- **File Size**: `162.3 MB` (`170,169,241 bytes`)
- **SHA-256**: `579729bf7cd733c057b2774d9da010a08bfc008c1c356e277e6a61265df576cc`

---

## Installation Steps

1. Download **`Blacklattice-FlexTracker-Standard-1.0-x64.zip`** from the [Releases](https://github.com/Blacklattice-Studio/FlexTracker/releases/tag/v1.0.0) page.
2. Extract the archive and copy the entire `FlexTracker` folder into your Disguise Designer project's `plugins\` directory (alongside `objects\`), so the entry file is located at:
   ```text
   <YourProject>\plugins\FlexTracker\index.html
   ```
3. Open your project in **Disguise Designer** (r31+) and make sure **Local HTTP API** and **Python Execution** are enabled.
4. Click **Plugins** in the top menu bar and select **FlexTracker**.
5. *(When upgrading)* Keep your project's `FlexTrackerRuntime\Data` folder to preserve detection caches and parameter backups.

---

## Support & Contact

- **Developer**: Blacklattice
- **Email (Support)**: `t.c@blacklattice.cn`
- **Instagram**: `@blacklattice_tc`
- **WeChat**: `T.C` *(scannable QR code included in the plugin's **About** dialog)*

---

## License

FlexTracker Standard 1.0 is freeware distributed by Blacklattice for personal and commercial Disguise productions. See [LICENSE](LICENSE) for full terms.

## Third-Party Open-Source Notices

This package bundles unmodified third-party open-source components as separate runtime tools/libraries, with full license texts included in `Runtime\Notices\`:
- **FFmpeg** (GPLv3, unmodified standalone CLI binaries) — source available at [ffmpeg.org](https://ffmpeg.org) and [gyan.dev/ffmpeg/builds](https://www.gyan.dev/ffmpeg/builds/)
- **OpenCV** (`opencv-python-headless`, Apache 2.0)
- **NumPy** (BSD 3-Clause) · **Python** (PSF License)
