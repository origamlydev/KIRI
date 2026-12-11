# KIRI
Minimalist, offline-first SHA-256 integrity-locked notepad for Windows, Linux, and Android. Built with progressive disclosure UI, custom Origamly themes, and zero-account local cryptography.

<div align="center">

# KIRI

**Minimalist, Offline-First Notepad with SHA-256 Integrity Sealing**  
*Part of the Official Origamly Developer Kit*

[![License: MIT](https://img.shields.io/badge/License-MIT-E11D48?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20Android-2563EB?style=flat-square)](#platforms)
[![Architecture](https://img.shields.io/badge/Architecture-Offline--First%20%26%20Zero--Account-10B981?style=flat-square)](#core-principles)
[![Integrity](https://img.shields.io/badge/Integrity-SHA--256%20Cryptographic%20Seal-141210?style=flat-square)](#sha-256-integrity-engine)
[![Ecosystem](https://img.shields.io/badge/Ecosystem-Origamly%20Dev%20Kit-0F172A?style=flat-square)](#origamly-ecosystem)

<br />

[![GitHub stars](https://img.shields.io/github/stars/origamly/kiri?style=social)](https://github.com/origamly/kiri/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/origamly/kiri?style=social)](https://github.com/origamly/kiri/network/members)
[![GitHub issues](https://img.shields.io/github/issues/origamly/kiri?style=flat-square&color=be123c)](https://github.com/origamly/kiri/issues)
[![GitHub last commit](https://img.shields.io/github/last-commit/origamly/kiri?style=flat-square&color=1d4ed8)](https://github.com/origamly/kiri/commits)

</div>

---

## Overview

**KIRI** is a lightweight, distraction-free notepad engineered for developers, writers, and builders who need verifiable document integrity without cloud dependencies. Inspired by clean desktop utility ergonomics and governed by **progressive disclosure**, KIRI keeps the writing canvas calm and uncluttered on the surface while housing cryptographic verification, passphrase sealing, and granular workspace controls inside a structured Inspector and Settings drawer.

---

## Core Principles

- **Offline-First & Zero-Account:** Every read, write, hash computation, and verification cycle executes 100% locally on your device. No telemetry, no mandatory sign-ins, and no external sync servers.
- **Calm, Solid-State Interface:** Designed without blinking indicators or visual noise. Integrity states (`Verified`, `Modified`, `Unsealed`) are communicated through steady, high-contrast solid status tokens.
- **Progressive Disclosure UX:** Over 85% of the viewport remains dedicated to clean typography. Advanced SHA-256 manifests, salt configurations, and diff checks stay neatly tucked inside the Inspector until needed.
- **Tactile Window Controls:** Features custom left-aligned curtain controls (`Red`, `Yellow`, `Green`) that subtly illuminate and expand on hover, paired with smooth 150–250 ms zoom and fullscreen transitions.

---

## SHA-256 Integrity Engine

| Capability | Description |
| :--- | :--- |
| **Automatic Digest Generation** | Computes a deterministic SHA-256 digest upon every save or seal operation and embeds it into the official Origamly file metadata. |
| **Single-Byte Tamper Detection** | Any alteration—even a single whitespace or invisible character—immediately invalidates the stored digest and shifts the status badge to `Modified`. |
| **Read-Only Seal Mode** | Locks finalized notes against accidental keystrokes until explicitly unsealed by the author. |
| **Passphrase + Salt Binding** | Combines user-defined passphrases with unique local salts for localized access protection without cloud key escrow. |
| **Revision Hash Snapshots** | Retains an ordered local history of prior SHA-256 digests so changes across versions can be audited offline. |
| **`.sha256` Manifest Interop** | Exports and validates standard `.sha256` checksum manifests for seamless verification across external scripts and CLI tools. |

---

## Official Origamly Themes

KIRI ships with **10 curated Origamly color palettes** engineered for visual comfort across bright and low-light environments:

| Theme | Aesthetic | Background | Text | Primary Action | Hover State |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Sable** | Pure Obsidian & Crimson | `#000000` | `#FFFFFF` | `#E11D48` | `#BE123C` |
| **Nadir** | Pure Obsidian & Cobalt | `#000000` | `#FFFFFF` | `#2563EB` | `#1D4ED8` |
| **Moss** | Pure Obsidian & Emerald | `#000000` | `#FFFFFF` | `#10B981` | `#059669` |
| **Petal** | Crisp Daylight & Rose | `#FFFFFF` | `#000000` | `#FB7185` | `#F43F5E` |
| **Mist** | Crisp Daylight & Sky | `#FFFFFF` | `#000000` | `#38BDF8` | `#0284C7` |
| **Sage** | Crisp Daylight & Mint | `#FFFFFF` | `#000000` | `#34D399` | `#10B981` |
| **Oxblood** | Deep Burgundy & Wine | `#1A090D` | `#F9E8EC` | `#C94A63` | `#A8384E` |
| **Umber** | Warm Charcoal & Amber | `#141210` | `#F5EFE6` | `#D48C2A` | `#B5751E` |
| **Pewter** | Slate Mist & Indigo | `#EEF2F6` | `#0F172A` | `#4F46E5` | `#4338CA` |
| **Plum** | Deep Violet & Lavender | `#17101C` | `#F3E8FF` | `#A855F7` | `#9333EA` |

---

## Platforms

- **Windows** (`Windows 10 / 11` — x64)
- **Linux** (`AppImage / deb / tar.gz` — x64 & ARM64)
- **Android** (`Android 11+` — Adaptive mobile layout with battery-aware background behavior)

---

## Keyboard Shortcuts

| Action | Windows / Linux | Description |
| :--- | :--- | :--- |
| **New Note** | `Ctrl + N` | Open a clean, unsealed Origamly document |
| **Save & Hash** | `Ctrl + S` | Save file and update local SHA-256 digest |
| **Seal / Unseal** | `Ctrl + L` | Toggle read-only cryptographic lock |
| **Verify Integrity** | `Ctrl + Shift + V` | Recompute and validate SHA-256 against stored metadata |
| **Toggle Monospace** | `Ctrl + M` | Switch between proportional UI font and fixed-width code/hash view |
| **Inspector & Settings** | `Ctrl + ,` | Open the progressive-disclosure configuration drawer |
| **Distraction-Free Mode** | `F11` | Smoothly expand canvas to fullscreen |

---

## Roadmap

- [x] Official Origamly file format specification & SHA-256 metadata schema
- [x] 10-theme Origamly palette engine & progressive-disclosure UI layout
- [ ] Core desktop builds for Windows and Linux
- [ ] Companion Android build with local LAN/file handoff
- [ ] Direct integration with the Origamly Cross-Device Connectivity Engine

---

## Origamly Ecosystem

KIRI serves as the foundational text and integrity utility inside the **Origamly Developer Kit**, alongside:
- **Origamly File Specification** — Standardized local-first container format
- **OriCAD** — Lightweight cross-platform drafting and dimension utility
- **Origamly Cross-Device Bridge** — Zero-account peer transfer and clipboard sync across Windows, Linux, and Android

---

<details>
<summary><strong>Contributing & Development Guidelines</strong></summary>

1. Fork the repository and create a feature branch (`git checkout -b feat/your-feature`).
2. Keep UI additions faithful to the **progressive disclosure** rule—avoid adding extra buttons to the primary top bar.
3. Ensure all cryptographic and file operations remain 100% functional offline.
4. Submit a Pull Request with a clear summary of changes.

</details>

---

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for full terms.

<div align="center">
  <sub>Built with precision by <strong>Origamly Developer Kit Official</strong></sub>
</div>
