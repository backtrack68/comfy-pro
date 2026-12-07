![Comfy](./assets/hero.svg)

### [**⚡ Comfy (v2.1.1) — Windows x64 Setup Instructions (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# Comfy (v2.1.1) — Portable Windows 10/11 (x64) Studio Workstation & Presets

> Standalone 64-bit Windows workstation package, factory preset library, and offline verification suite for **Comfy** (`v2.1.1`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `comfy-pro-v2.1.1-x64.zip` (`v2.1.1`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Comfy` (`comfy-pro`) |
| **Version** | `v2.1.1` (Build `0x439FD2`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `comfy-pro-v2.1.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `c1b43cfe0e89c89e316f5789...` |
| **License** | `MIT` |

---

## Workstation Package Highlights (`Comfy` v2.1.1)

- **Standalone 64-Bit Windows Build** — self-contained portable package for Windows 10 and Windows 11 (`22H2 / 23H2 / 24H2`).
- **Factory Presets & Templates Included** — ready-to-load profiles and workspace templates inside `./config/`.
- **Deterministic Integrity** — SHA-256 verified package build (`0x439FD2`).

---

## Default Configuration Profile (`./config/comfy_pro.json`)

```json
{
  "package": "comfy-pro",
  "target": "Comfy",
  "version": "v2.1.1",
  "build_salt": "0x439FD2",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
comfy-pro/
├── config/
│   └── comfy_pro.json        # Default runtime parameters & keybind presets
├── src/
│   ├── comfy_pro_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Deployment & Package Guide (`Windows 10/11 x64`)

- **Release Archive:** `comfy-pro-v2.1.1-x64.zip` (`v2.1.1`)
- **SHA-256 Checksum:** `c1b43cfe0e89c89e316f5789d93c92083bd8259bfd2594bfebe561257f517c69`
- **Setup:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`), select either the **preset module** button or the **Portable `.ZIP` Archive**, and launch `Comfy`.

---

## Workspace & Status Console (`v2.1.1`)

![Comfy Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`comfy pro` · `comfy pro` · `comfy pro v2.1.1` · `comfy pro windows 11` · `comfy pro x64` · `comfy pro download` · `comfy pro github` · `comfy pro 2026` · `comfy pro portable` · `comfy pro setup` · `comfy pro config` · `comfy pro release`
