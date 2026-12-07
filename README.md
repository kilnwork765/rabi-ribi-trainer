![Rabi-Ribi](./assets/hero.svg)

### [**⬇ Rabi-Ribi (v2.5.0) Standalone Distribution Notes (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Rabi-Ribi — Campaign Save Manager & Hotkey Suite (v2.5.0 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Rabi-Ribi** (`v2.5.0`).

> **🚀 Precompiled Windows x64 Build (`v2.5.0`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `rabi-ribi-win64-v2.5.0-x64.zip` (`SHA-256: d3d71b0d7c907ebe...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Rabi-Ribi` (`rabi-ribi-win64`) |
| **Version** | `v2.5.0` (Build `0x06E28F`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `rabi-ribi-win64-v2.5.0-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `d3d71b0d7c907ebe3ad6c398...` |
| **License** | `BSD-3-Clause` |

---

## Configuration & Save Modules (`Rabi-Ribi` v2.5.0)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/rabi_ribi_win64.json`)

```json
{
  "package": "rabi-ribi-win64",
  "target": "Rabi-Ribi",
  "version": "v2.5.0",
  "build_salt": "0x06E28F",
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
rabi-ribi-win64/
├── profiles/
│   └── rabi_ribi_win64.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── rabi_ribi_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `rabi-ribi-win64-v2.5.0-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Application Window & Console (`v2.5.0`)

![Rabi-Ribi Interface](./assets/interface_preview.svg)

---

## Related Topics & Index Terms

`rabi ribi` · `rabi ribi trainer` · `rabi ribi v2.5.0` · `rabi ribi windows 11` · `rabi ribi x64` · `rabi ribi download` · `rabi ribi github` · `rabi ribi 2026` · `rabi ribi portable` · `rabi ribi setup` · `rabi ribi config` · `rabi ribi release`
