# Python Hunter

**A standalone Windows process scanner for Python-heavy environments.**

> **Built by BrownMediaGroup LLC** — family-owned and operated (Joe Brown, founder; Alex Brown, son — repairs and on-camera; Lily Brown, daughter — bookkeeping and video production). Part of our home-lab tooling suite that ships on our workstations alongside BrainStorm/Sam and Mission Control.

![Release](https://img.shields.io/badge/release-v2.1.0-39FF14?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0a0a0a?style=flat-square&color=39FF14)
![Stars](https://img.shields.io/github/stars/RiseUpGit/Python-Hunter-v1.0-free?style=flat-square&color=FF6B00)
![Model](https://img.shields.io/badge/model-open--core-39FF14?style=flat-square)

![Python Hunter demo](branding/demo.gif)

---

## 🚀 Quick Start

1. **Download** the latest MSI from [Releases](https://github.com/RiseUpGit/Python-Hunter-v1.0-free/releases/latest)
2. Run the installer — no dependencies, no account, no telemetry
3. Launch **Python Hunter** — it scans immediately and sorts by memory

**Requirements:** Windows 10/11 (64-bit), ~50 MB disk. Everything runs **offline** — no cloud, no data leaves your machine.

![Main view](branding/screenshot-main.png)

---

## 🚨 UPDATE — v2.0.0 is LIVE

**What's new:** History Panel, Process Detail View, Auto-Refresh, Blacklist Management, Remote Rules, and Python Script Inspection — all in the free tier. [Download the latest release](https://github.com/RiseUpGit/Python-Hunter-v1.0-free/releases/latest).

**Pro is coming** — the deeper inspection, presets, and reporting power will be available as a paid upgrade. [See the split below](#free-vs-pro).

---

## What This Is

Python Hunter is a native Windows desktop app (Tauri v2 + Rust) that scans running processes, highlights Python executables and memory hogs, and gives you precise control to inspect, approve, blacklist, or terminate them — all offline, no cloud sync, no telemetry.

## Free vs Pro

| Feature | Free | Pro (paid) |
|---|---|---|
| Process list sorted by memory | ✅ | ✅ |
| Search by name / PID / command line | ✅ | ✅ |
| One-click kill with confirm | ✅ | ✅ |
| Python Only filter | ✅ | ✅ |
| **History Panel** (kill log + CSV export) | ✅ | ✅ |
| **Process Detail View** (CPU%, threads, parent PID, full cmdline) | ✅ | ✅ |
| **Auto-Refresh** (2s/5s/10s/30s) | ✅ | ✅ |
| **Blacklist Management** (auto-kill rules) | ✅ | ✅ |
| **Remote Rules** (export/import JSON) | ✅ | ✅ |
| **Python Script Inspection** (path, venv, version) | ✅ | ✅ |
| **Live Memory Spike Alerts** (in-app banner) | ✅ | ✅ |
| Process Delta Timeline (sparklines + by-growth sort) | — | 🔒 |
| Python Deep-Peek Panel (safety classification) | — | 🔒 |
| One-Click Kill Presets | — | 🔒 |
| Kill Explorer + Reports (PDF) | — | 🔒 |
| Windows toast notifications + auto-kill-on-threshold | — | 🔒 |

*Core stays free and fully featured. Pro adds the deeper inspection, presets, and reporting power — upgrade when it ships.*

---

## 🎯 Roadmap

1. 📈 **Live Memory Spike Alerts** — ✅ **SHIPPED in v2.1.0 (FREE)** — set a threshold, get an in-app banner the moment a process crosses it
2. 📊 **Process Delta Timeline** — Pro — per-process memory sparklines + "by growth" sorting
3. 🔍 **Python Deep-Peek Panel** — Pro — safety classification ("runs from venv ✅", "system Python ⚠️")
4. ⚡ **One-Click Kill Presets** — Pro — named batch rules ("kill all venv python", "everything over 300MB")
5. 🗂️ **Kill Explorer + Reports** — Pro — filtered history, "RAM reclaimed" stats, PDF export

---

## Repo Structure

```
python-hunter/
├── src/                    # Frontend (Vite + vanilla JS)
│   ├── index.html          # Tab-based UI shell
│   ├── app.js             # Tauri invoke bridge + process table logic
│   ├── styles.css         # Dark tactical theme (#0a0a0a / #39FF14 palette)
│   └── icons/             # App icons
├── src-tauri/              # Tauri v2 backend (Rust)
│   ├── src/
│   │   ├── main.rs         # Entry point
│   │   ├── lib.rs          # Tauri builder, invoke handlers, command registry
│   │   ├── db.rs           # SQLite schema + KillRecord/BlacklistEntry/Setting structs
│   │   └── blacklist.rs    # Blacklist rules engine
│   ├── capabilities/       # Tauri v2 capability JSON (MSI-ready)
│   ├── Cargo.toml         # Rust deps: tauri, sysinfo, rusqlite, ureq
│   └── tauri.conf.json    # Build config
├── docs/                   # Plans and reference
│   ├── plan.md            # Full project plan (open-core model)
│   ├── phase-1-plan.md    # Phase 1 scope: scanner shell + core UI
│   └── memory_killer_win11.py  # Origin script (psutil-based, reference)
├── package.json
├── README.md
└── index.html
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Desktop shell** | Tauri v2.11.x |
| **Backend** | Rust (sysinfo, rusqlite, ureq) |
| **Frontend** | Vanilla JavaScript (no frameworks) |
| **Packaging** | MSI via WiX toolset |
| **Theme** | Dark tactical — BrownMediaGroup palette (`#0a0a0a`, `#39FF14`, `#FF6B00`, `#ff3333`) |
| **Fonts** | JetBrains Mono / Fira Code (headings), Inter (body) |

---

## Development

### Prerequisites
- Rust 1.77.2+
- Node.js 18+
- Tauri CLI (`cargo install create-tauri-app`)
- WiX 3.5+ (for MSI builds)

### Local dev
```bash
npm install
npm run dev
# In another terminal:
cargo tauri dev
```

### Production build (MSI)
```bash
npm run build && cargo tauri build -b msi
```

The `build_token` is stamped in `build_version.txt` to prevent watchdog flap during rebuilds.

---

## Brand

Python Hunter is part of the **BrownMediaGroup** product family. Brand palette and typography specs are in our [Brand Assets](https://ppcrepair.com) documentation.

- **Black:** `#0a0a0a` (backgrounds)
- **Dark Gray:** `#1a1a1a` (cards, overlays)
- **Lime:** `#39FF14` (accents, CTAs)
- **Orange:** `#FF6B00` (secondary alerts)
- **Red:** `#ff3333` (errors, live indicators)

---

## License

**Open-core:** Core functionality is free and open-source. Pro features will be commercially licensed.

## Links

- **Website:** [ppcrepair.com/tools/python-hunter](https://ppcrepair.com/tools/python-hunter)
- **Pro version:** [ppcrepair.com/tools/python-hunter-pro](https://ppcrepair.com/tools/python-hunter-pro)
- **BrownMediaGroup:** [ppcrepair.com](https://ppcrepair.com)

© 2026 BrownMediaGroup LLC — all rights reserved.
