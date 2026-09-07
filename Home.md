# Welcome to Antigravity Usage Intelligence Wiki

<p align="center">
  <strong>The complete, in-depth documentation and technical reference for Antigravity Usage Intelligence.</strong>
</p>

<p align="center">
  <a href="https://open-vsx.org/extension/nirbhay-hiwse/antigravity-usage-intelligence"><img src="https://img.shields.io/badge/Open%20VSX-v1.0.6-9C27B0?style=flat-square&logo=eclipse-ide&logoColor=white" alt="Open VSX" /></a>
  <a href="https://github.com/Nir-Bhay/antigravity-usage-intelligence/releases"><img src="https://img.shields.io/badge/Release-v1.0.6-007ACC?style=flat-square&logo=github&logoColor=white" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local-10b981?style=flat-square" alt="Privacy: 100% Local" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License: MIT" />
</p>

---

## 📸 Extension Preview

<p align="center">
  <img src="https://raw.githubusercontent.com/Nir-Bhay/antigravity-usage-intelligence/main/assets/demo.png" alt="Antigravity Usage Intelligence Dashboard & Sidebar Preview" width="100%" />
</p>

---

## 📖 Wiki Sections

Explore the documentation pages using the links below or the sidebar:

### 1. [[User Guide & Dashboard|User-Guide-&-Dashboard]]
* **Model Quota Monitor**: Live server-side pool quotas, dynamic reset timer countdowns, and subscription tier detection.
* **Activity Heatmap**: GitHub-canonical 7-day weekday grid with 4-level emerald density, click-to-filter, and streak tracking.
* **Circadian Rhythm**: 24-hour peak coding distribution showing when you and your agents do your heaviest work.
* **Token Intelligence**: Breaking down input context, prompt cache hits, generation tokens, and reasoning/thinking tokens.
* **Deep Session Inspector**: Slide-out drawer tracking tool executions, session UUIDs, and exportable Markdown summaries.

### 2. [[Architecture & Internals|Architecture-&-Internals]]
* How the Python telemetry ledger parser (`collector.py`) safely queries SQLite databases in read-only WAL mode without file contention.
* Connect-RPC client integration with the local Antigravity language server (`language_server_windows_x64.exe`).
* Atomic disk caching strategy guaranteeing sub-80ms dashboard load times.
* Zero-telemetry, 100% offline privacy architecture.

### 3. [[Troubleshooting & FAQ|Troubleshooting-&-FAQ]]
* How to troubleshoot Python executable auto-detection.
* Understanding rolling sliding windows vs live subscription pool limits.
* Fixing missing database paths or permissions.
* Rebuilding your analytics cache in 1 click.

### 4. [[Publishing & Development|Publishing-&-Development]]
* Setting up the development environment.
* How the automated GitHub Actions CI/CD pipeline packages and deploys releases.
* Publishing to Visual Studio Code Marketplace and Open VSX Registry.

---

## 🚀 Quick Install

### Via Open VSX Registry (Cursor, VSCodium, Windsurf, Trae, Gitpod)
```bash
ovsx get nirbhay-hiwse.antigravity-usage-intelligence
```

### Via Direct VSIX (Any VS Code / Antigravity IDE)
1. Download `antigravity-usage-intelligence-1.0.6.vsix` from [GitHub Releases](https://github.com/Nir-Bhay/antigravity-usage-intelligence/releases).
2. Install via command line:
   ```bash
   code --install-extension antigravity-usage-intelligence-1.0.6.vsix
   ```
