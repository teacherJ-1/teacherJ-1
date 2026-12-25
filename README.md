<div align="center">

![teacherJ-1 Profile Banner](assets/profile-banner.jpg)

# teacherJ-1

**Systems, Network Security & Lightweight Native Tools**

Offline-first security · Zero-bloat dependencies · Native cross-platform engineering · Hand-drawn Sketchbook UI

</div>

---

Independent developer building deterministic network sandboxes, encrypted local transport utilities, and tiny single-binary desktop tools that run offline without telemetry, cloud lock-in, or bloated runtime frameworks.

## Featured Projects (`v1.0.0`)

| Project | Core Stack | Engineering Highlight | Entry |
| --- | --- | --- | --- |
| [**netsketch-arena**](https://github.com/teacherJ-1/netsketch-arena)<br />[![CI](https://github.com/teacherJ-1/netsketch-arena/actions/workflows/ci.yml/badge.svg)](https://github.com/teacherJ-1/netsketch-arena/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/teacherJ-1/netsketch-arena?color=2563eb)](https://github.com/teacherJ-1/netsketch-arena/releases/latest) | TypeScript · Electron · WebCrypto / OpenSSL · GB/T SM2/SM3/SM4 | Interactive sketchbook network protocol, real 3-stage cryptography, BGP/OSPF/NAT Red vs Blue, display filter + Hex dump & RFC-clean Wireshark `.pcap` sandbox. | [Live Web Demo](https://teacherj-1.github.io/netsketch-arena/) · [Release](https://github.com/teacherJ-1/netsketch-arena/releases/latest) |
| [**clipbridge**](https://github.com/teacherJ-1/clipbridge)<br />[![CI](https://github.com/teacherJ-1/clipbridge/actions/workflows/ci.yml/badge.svg)](https://github.com/teacherJ-1/clipbridge/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/teacherJ-1/clipbridge?color=2563eb)](https://github.com/teacherJ-1/clipbridge/releases/latest) | C# / .NET 10 · Kotlin · SwiftUI · BLE GATT · P-256 ECDH + AES-256-GCM | 100% offline BLE clipboard bridge from iPhone & Android to Windows with HKDF-derived stealth UUIDs, 1-RTT mutual auth (CBv2), and Win+V privacy exclusion. | [Release](https://github.com/teacherJ-1/clipbridge/releases/latest) · [CBv2 Spec](https://github.com/teacherJ-1/clipbridge/blob/main/docs/PROTOCOL.md) |
| [**type-tray**](https://github.com/teacherJ-1/type-tray)<br />[![CI](https://github.com/teacherJ-1/type-tray/actions/workflows/build.yml/badge.svg)](https://github.com/teacherJ-1/type-tray/actions/workflows/build.yml) [![Release](https://img.shields.io/github/v/release/teacherJ-1/type-tray?color=2563eb)](https://github.com/teacherJ-1/type-tray/releases/latest) | C# (.NET Framework 4.x `csc.exe`) · Win32 `SendInput` · GDI+ | Zero-dependency 53 KB Windows tray utility with Unicode & hardware Scancode (`KEYEVENTF_SCANCODE`) modes for paste-blocked fields and VM/KVM consoles, global `Ctrl+Alt+V` trigger, and real UIPI detection. | [Release](https://github.com/teacherJ-1/type-tray/releases/latest) |
| [**chapter-paste**](https://github.com/teacherJ-1/chapter-paste)<br />[![CI](https://github.com/teacherJ-1/chapter-paste/actions/workflows/ci.yml/badge.svg)](https://github.com/teacherJ-1/chapter-paste/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/teacherJ-1/chapter-paste?color=2563eb)](https://github.com/teacherJ-1/chapter-paste/releases/latest) | Python 3 Standard Library · Tkinter · Win32 `ctypes` | Zero-dependency desktop clipboard queue for novel & manuscript chapters with clipboard-ownership guard, `Win+V` exclusion, CJK numeral parsing, and atomic progress persistence. | [Release](https://github.com/teacherJ-1/chapter-paste/releases/latest) |

## Engineering Principles

- **Offline-first & verifiable**: Every binary is built directly from public source via GitHub Actions with `SHA256SUMS.txt`; local tools make zero unsolicited network requests.
- **Zero-bloat native stacks**: Rely on OS primitives, inbox compilers, and language standard libraries wherever practical instead of shipping heavy wrappers.
- **Unified Sketchbook aesthetic**: Warm paper / chalkboard surfaces, crisp ink borders, high-DPI awareness, and bilingual `EN / 中文` toggles across desktop and mobile.

---

## Licensing & Commercial Inquiries

- **Source Code**: `AGPL-3.0-only` (see each repository's `LICENSE`)
- **Original Artwork (`assets/`)**: `All Rights Reserved` (see each repository's `ASSETS_LICENSE.md`)
- **Commercial / Educational Licensing**: `cj698221@gmail.com`
