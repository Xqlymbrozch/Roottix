# roottix

**24/7 Encrypted Real-Time System Telemetry, Diagnostics & Security Sentinel for Linux Mint**

![Platform](https://img.shields.io/badge/Platform-Linux%20Mint-87CF3E?style=flat-square&logo=linuxmint&logoColor=white)
![Version](https://img.shields.io/badge/Version-1.2.2.4.12.2026.mt.xb-00BFFF?style=flat-square)
![Encryption](https://img.shields.io/badge/Security-AES--256--CBC%20%2B%20SHA--256-red?style=flat-square)
![Author](https://img.shields.io/badge/Creator-Xqlymbrozch-blueviolet?style=flat-square)

---

## Overview

**roottix** is a lightweight, modular, and encrypted system monitoring sentinel designed specifically for **Linux Mint** (Cinnamon / MATE / Xfce). Unlike traditional monitors that consume heavy background resources or only display raw numbers, **roottix** runs silently 24/7 in the background, watches real-time kernel and desktop error streams, diagnoses **probable root causes**, suggests fixes, and triggers instant desktop notifications.

Its core configuration and diagnostic engines are split into four **AES-256-CBC encrypted modules** guarded by a **SHA-256 anti-tamper integrity lock**, operating inside an isolated **Prefix runtime (`ROOTTIX_PREFIX`)**.

---

## Key Features

- **24/7 Real-Time Sentinel Daemon:** Continuously monitors `journalctl` and desktop/game error streams (`~/.xsession-errors`) to catch crashes, hardware faults, and critical errors within seconds.
- **Root-Cause Diagnostics:** Does not just log that an error occurred—identifies top CPU/RAM-consuming processes, high disk `I/O wait`, Linux Mint Timeshift snapshot bloat, DNS vs. gateway failures, and kernel I/O errors with actionable suggestions.
- **Hardware & Battery Health:** Tracks real-time CPU load, thermal sensors, memory/swap pressure, filesystem & inode usage, and actual laptop battery wear against factory design capacity.
- **Security & Peripheral Watchdog:** Detects repeated failed `sudo`/login authentication attempts, USB port over-current/descriptor faults, and zombie processes.
- **Isolated `ROOTTIX_PREFIX` Architecture:** Organizes all logs, hardware snapshots, daily summaries, and quarantine records cleanly inside `~/roottix/prefix/`.
- **Quad-Module Encryption & Anti-Tamper Lock:** Core modules (`B654.txt`, `K789.txt`, `M902.txt`, `S411.txt`) are encrypted with **AES-256-CBC (PBKDF2)** and verified via **SHA-256** checksums at runtime.
- **Zero-Hassle Autostart:** Automatically registers in Linux Mint Startup Applications and starts monitoring on login with minimal CPU/RAM overhead.

---

## Architecture

```text
/opt/roottix/                     # System-protected core & encrypted modules
├── roottix                       # Protected core loader & anti-tamper verifier
├── B654.txt                      # [AES-256] Configuration & Prefix matrix
├── K789.txt                      # [AES-256] Diagnostics & real-time stream engine
├── M902.txt                      # [AES-256] Hardware snapshot & quarantine module
├── S411.txt                      # [AES-256] Kernel baseline & summary generator
├── CHECKSUMS.sha256              # Integrity verification manifest
├── LICENSE                       # Official license
└── README.md                     # Documentation manifest

~/roottix/                        # Per-user workspace & isolated Prefix runtime
└── prefix/
    ├── telemetry/                # Daily full telemetry logs
    ├── incidents/                # Root-cause incident & error reports
    ├── snapshots/                # Hardware inventory & kernel baseline files
    ├── reports/                  # Daily executive health summaries
    ├── quarantine/               # Auth intrusion, crash & USB fault logs
    ├── vault/                    # Active runtime verification signature
    ├── runtime/                  # Daemon PID, lockfiles & notification cooldown
    ├── env.meta                  # Active prefix environment manifest
    └── prefix.conf               # Active threshold configuration reference
```

---

## Installation (`.deb` Package)

1. Download the latest `.deb` release and `.sha256` file from the **Releases** page.
2. *(Optional)* Verify package integrity before installing:
   ```bash
   sha256sum -c roottix_1.2.2.4.12.2026.mt.xb_*.deb.sha256
   ```
3. Install via terminal or double-click with GDebi / Mint Software Installer:
   ```bash
   sudo apt install ./roottix_1.2.2.4.12.2026.mt.xb_*.deb
   ```

The installer automatically initializes `~/roottix/prefix/`, creates your baseline hardware snapshot, enables Linux Mint Autostart, and starts the 24/7 Real-Time Sentinel.

---

## Usage

| Command | Description |
| :--- | :--- |
| `roottix --status` | Verify encrypted modules, inspect daemon state & run a live scan |
| `roottix --start` | Start the 24/7 real-time background sentinel daemon |
| `roottix --stop` | Stop the running background daemon |
| `roottix --report` | Display today's captured incident logs with causes & fixes |
| `roottix --version` | Show official version, author, and active Prefix details |
| `roottix --help` | Display command reference |

---

## Versioning & Author

- **Creator:** `Xqlymbrozch`
- **Current Version:** `1.2.2.4.12.2026.mt.xb`
- **Build Date:** December 4, 2026

> Version segments update sequentially with feature releases, patches, and Linux Mint (`mt`) builds by `Xqlymbrozch` (`xb`).

---

## License

Copyright © 2026 **Xqlymbrozch**. All Rights Reserved.  
Redistribution in original unmodified package form is permitted with proper attribution. Stripping author credit, modifying protected modules (`B654.txt`, `K789.txt`, `M902.txt`, `S411.txt`), or bypassing anti-tamper checks is prohibited.
