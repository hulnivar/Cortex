<div align="center">
  <img src="docs/cortex-icon.png" width="128" height="128" alt="Cortex v2 Icon" />

  <h1>Cortex v2</h1>

  <p><strong>Native FFXI Multi-Box Command Hub for Ashita v4</strong></p>

  <p>
    <a href="https://github.com/hulnivar/Cortex/releases/latest">
      <img src="https://img.shields.io/github/v/release/hulnivar/Cortex?style=for-the-badge&color=00d4ff" alt="Latest Release" />
    </a>
    <img src="https://img.shields.io/github/downloads/hulnivar/Cortex/total?style=for-the-badge&color=22c55e" alt="Total Downloads" />
    <img src="https://img.shields.io/badge/Platform-Windows%20x64-0ea5e9?style=for-the-badge&logo=windows" alt="Windows x64" />
    <img src="https://img.shields.io/badge/Stack-Tauri%20v2%20%2B%20Rust-f97316?style=for-the-badge&logo=rust" alt="Tauri v2 + Rust" />
    <img src="https://img.shields.io/badge/Target-Ashita%20v4-10b981?style=for-the-badge" alt="Ashita v4" />
  </p>

  <p>
    <a href="https://github.com/hulnivar/Cortex/releases/latest"><strong>⬇ Download Latest Installer</strong></a>
  </p>
</div>

---

**Cortex v2** is a standalone Windows desktop command hub built with **Tauri v2 + Rust** for Final Fantasy XI multi-boxers running **Ashita v4**. It connects up to **12 Ashita clients** over a local UDP bridge (`127.0.0.1:47821`) to unify live vitals telemetry, automated combat reactions, Sortie tracking, full-map warping, progression matrices, controller routing, and profile synchronization.

## Feature Architecture

| Module | Capabilities |
| :--- | :--- |
| **12-Box UDP Telemetry** | Real-time HP/MP/TP vitals, zone status, EKG activity, focus latency, and a 50y/100y/250y spatial radar across Party 1 & Party 2 over `127.0.0.1:47821`. |
| **3-Tier Combat Triggers** | `Pack → Group → Rule` reaction engine with searchable `zones.json` auto-arming, multi-condition `WHEN` / `THEN` steps, role-targeted execution, and live `Test Fire`. |
| **Interactive Sortie Companion** | Live Upper (`A–D`) and Basement (`E–H`) Outer Ra'Kaznar maps, squad pins, chest unlock rules, Auto-Track completion, and live Temps/Shards/Metals/Keys matrix. |
| **Multi-Box Warp Manager** | Full-zone entity scanner (`POIs`, `NPCs`, `Doors`, `Mobs`, `Favorites`), directional & elevation `Position Nudge`, and synchronized same-zone warping with squad spread. |
| **Account Roadmap & Key Items** | Cross-character Gear Matrix, Aeonic weapon readiness, Gallimaufry/Sparks/Accolades tracking, LootWhore `.lua` export, and Endgame KI parity. |
| **12-Slot Controller & Key Mapper** | XInput/DInput shift-layer routing (`Hold Trigger + Button`), live button capture, window focus actions, and direct `cortex.json` export to Ashita. |
| **Embedded Ashita Addon** | Bundled `cortex` Lua addon extracted directly into `<Ashita>\addons\cortex\` via **Sync Addon to Ashita**, with one-click live reload across all clients. |
| **Built-in Release Updater** | Native **Settings → Updates** checks `hulnivar/Cortex` Releases so the desktop app stays up to date automatically. |
| **Bring-Your-Own-Repo Profile Sync** | Sync `sage/`, `luashitacast/`, and `addon/cortex/` using your own public repo (Tokenless Public Mode) or private repo via `cortex-sync://v1/...` friend invite codes. |

---

## Interface Showcase

### 1. Cerebral Overview
Live 6-box (and Party 2) telemetry hub with neural axon links, active trigger reflexes, real-time neural feed, spatial radar, and instant squad commands (`WARP 6`, `STOP ALL`, `P1`, and `ECO Mode`).

![Cortex v2 Overview](docs/screenshots/01-overview.png)

### 2. Triggers Workbench
Three-pane reaction workbench with zone-scoped Trigger Packs (`IN ZONE` auto-arming), collapsible boss-pair groups, and a live Rule Editor for `WHEN` conditions, `THEN` spell/ability steps, and fallback actions.

![Cortex v2 Triggers Workbench](docs/screenshots/02-triggers.png)

### 3. Sortie Companion
Interactive Outer Ra'Kaznar (`[U1/U2/U3]`) map with Upper (`A–D`) and Basement (`E–H`) floor switching, color-coded Brown/Blue/Red/Aurum chest pins, live squad markers, and Auto-Track chest/boss completion.

![Cortex v2 Sortie Companion](docs/screenshots/03-sortie.png)

### 4. Warp Manager
Split-pane interactive zone map and full-map entity scanner with saved spot favorites, directional/elevation `Position Nudge` controls, `Auto-Follow`, and synchronized multi-box warping (`In Front` / `Approach` / `Squad Spread`).

![Cortex v2 Warp Manager](docs/screenshots/04-warp.png)

### 5. Account Roadmap
Unified squad progression radar displaying Master Levels, active gear milestones, Aeonic weapon progress, Gallimaufry/Beads readiness, Gear Matrix, Loot Queue (`LootWhore .lua` export), and Omen objective helpers.

![Cortex v2 Account Roadmap](docs/screenshots/05-roadmap.png)

### 6. Controller & Key Mapper
12-slot character roster paired with XInput/DInput shift-layer mapping, physical button capture, window focus bindings (`Slot`, `Character`, `Title Regex`), and one-click `cortex.json` export to Ashita.

![Cortex v2 Controller Mapper](docs/screenshots/06-mapper.png)

### 7. Settings & Profile Sync
Manage local PC paths, Eco Mode (`2 Hero + 4 Eco` FPS/RAM optimization), Ashita addon extraction/reload, and optional GitHub Profile Sync in **Subscriber (Pull)** or **Publisher (Push)** mode with automatic pre-pull zip backups.

![Cortex v2 Profile Sync](docs/screenshots/07-settings-sync.png)

---

## Quick Start

1. **Download & Install**
   Grab **`Cortex_2.0.0_x64-setup.exe`** from [**Releases**](https://github.com/hulnivar/Cortex/releases/latest) and run the installer.

   > [!NOTE]
   > Because Cortex is an unsigned indie build, Windows Defender SmartScreen may display *"Windows protected your PC"*. Click **More info → Run anyway** to continue. Microsoft Edge **WebView2 Runtime** is installed automatically if it is not already present.

2. **Configure Local Paths**
   Open **Settings → General & Paths** and set your **Ashita Root Folder** (e.g., `C:\Ashita-v4\`), **Sage Profiles Folder**, and **LuAshitacast Folder**, then click **Save Settings**.

3. **Install & Load the Ashita Addon**
   Open **Settings → Profile Sync**, click **Sync Addon to Ashita** to extract the embedded `cortex` addon into `<Ashita>\addons\cortex\`, and load it in-game (or in `default.txt`):
   ```text
   /addon load cortex
   ```

4. **Optional — Sync Profiles Across PCs or With Friends**
   `hulnivar/Cortex` hosts **app releases only** (no personal Lua profiles are stored here). To sync your own `sage/`, `luashitacast/`, and `addon/cortex/` configs across PCs or share them with friends:
   - Point **Profile Sync** at your own **public** GitHub repo (leave the PAT blank for **Tokenless Public Mode**) or **private** repo (using a Fine-Grained PAT for Publisher, or a read-only invite for Subscribers).
   - If a friend shared a `cortex-sync://v1/...` invite code, click **Paste Friend Invite**, apply it, and run **Check Updates** → **Pull & Apply (Backup First)**.

---

## Data Storage & Updates

- **`%APPDATA%\Cortex\`** — Stores your local settings, trigger packs, zone favorites, controller mappings, and roadmap snapshots.
- **`%LOCALAPPDATA%\Cortex\`** — Stores the application installation and timestamped pre-sync zip backups (`backups\`).
- **App Updates** — Built-in **Settings → Updates** checks `hulnivar/Cortex` Releases for new desktop installers.

---

## Codebase & Languages

<p align="center">
  <img src="docs/languages.svg" alt="Codebase Breakdown" />
</p>

| Language | Share | Lines | Role in Cortex v2 |
| :--- | :---: | :---: | :--- |
| **Rust** | `51.5%` | `26,738` | Tauri v2 desktop runtime, UDP bridge (`127.0.0.1:47821`), 3-tier trigger engine, GitHub sync & auto-updater. |
| **TypeScript** | `21.0%` | `10,435` | Reactive frontend views, live telemetry rendering, interactive Sortie/Warp maps, Triggers Workbench. |
| **Lua** | `14.4%` | `8,336` | Embedded Ashita v4 in-game companion addon (`addons/cortex`) for telemetry streaming, warping, eco mode, and live command execution. |
| **CSS** | `8.0%` | `6,835` | Responsive dark HUD design system, fluid layout grids, custom telemetry visuals. |
| **HTML** | `5.1%` | `1,578` | Application shell and semantic view templates. |

---

## Contributors & Development

| Contributor | Role |
| :--- | :--- |
| **Hulnivar** ([@hulnivar](https://github.com/hulnivar)) | Creator, Project Lead, FFXI Domain Design, Systems Direction & Live 6-Box Testing. |
| **Gemini** | Co-Architect, UX/Feature Specification, Workflow Design & Technical Review. |
| **Antigravity (AG)** | Autonomous Engineering, Full-Stack Rust/TypeScript/Lua Implementation & Automated Verification. |

---

Built for **[Ashita v4](https://www.ashitaxi.com/)**. *Final Fantasy XI* is a registered trademark of Square Enix Co., Ltd. This project is an independent third-party utility and is not affiliated with or endorsed by Square Enix.
