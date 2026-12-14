**English** | [简体中文](README.zh-CN.md)

<p align="center"><img src="app/public/brand/brandlockup_horizontal.svg" width="300" alt="Breath On"></p>

# Breath On (灵息)

**Bringing breath logging, daily reminders, and voice companionship into a compact device.**

Public development repository for Breath On (AeroMet) hardware and companion app: NiceMCU T5 firmware integration, 240 × 320 native LVGL interface, Tauri 2 app, and data API / realtime voice gateway.

This is a work-in-progress prototype. Gas and calorie data include simulated inputs and must not be treated as real sensor readings or medical conclusions; BLE integration in the app and on-device realtime voice are still under integration. No flashable firmware binaries or packaged Android / iOS installers are published in this repository.

![Native LVGL UI Preview](docs/images/hardware-preview.png)

*The preview above is rendered by the desktop test runner using the same C / LVGL codebase; the call screen shows a local demo state rather than proof of end-to-end realtime AI voice completion.*

## Repository Contents

| Directory | Contents | Start Here |
| --- | --- | --- |
| [`hardware/`](hardware/README.md) | NiceMCU T5 porting, Wi-Fi recovery, BLE protocol, audio & realtime voice, LVGL UI, host tests | [Hardware Guide](hardware/README.md) |
| [`app/`](app/README.md) | TypeScript / Vite views, Tauri 2 / Rust local database, BLE frame parser | [Run the App](app/README.md) |
| [`services/`](services/README.md) | FastAPI data endpoints, Web debug console, OpenAI Realtime gateway, payload samples & tests | [Run Services](services/README.md) |
| [`docs/`](docs/STATUS.md) | Capability boundaries, architecture, validation logs, public release notes | [Current Status](docs/STATUS.md) |

## Quick Start (App Preview)

Requires Node.js 22 and pnpm. The browser preview uses local mock data and does not require a development board or API keys.

```sh
cd app
pnpm install --frozen-lockfile
pnpm dev
```

Open the local URL printed in your terminal (default `http://localhost:1420`).

```sh
pnpm build
node --experimental-strip-types --test tests/metabolism.test.ts
```

The desktop build also requires Rust and Tauri system dependencies; run `pnpm tauri dev`. See [VALIDATION.md](docs/VALIDATION.md) for the exact validation scope of this release.

## Current Progress

| Module | Status in This Public Snapshot |
| --- | --- |
| Display & Touch | NiceMCU ST7789 / CST816 integration has board test records; repo includes native UI and desktop test runner |
| Reminders & Views | Home, gas input, calories, relationship graph, suggestions, reminders, and status views; some values are demo data |
| App | Browser preview and Tauri project; device instance still uses `MockDevice`, not yet wired to live BLE transport |
| BLE | Board GATT service, C protocol, and Rust frame parser in the app are implemented; hardware readings remain simulated |
| Realtime Voice | Gateway and firmware code are present; upstream audio tests passed previously, while on-board listening/speaking, barge-in, and long-run stability remain pending acceptance |
| Gas, Camera & Sensors | Real acquisition and calibration acceptance were not completed in this snapshot |

## System Architecture

```mermaid
flowchart LR
    Board["NiceMCU T5 / LVGL"] -->|"Wi-Fi · Audio Stream"| Gateway["Local Realtime Gateway"]
    Gateway -->|"Server Credentials"| Model["OpenAI Realtime"]
    Board -. "BLE: App Integration In Progress" .-> App["Breath On App"]
    App --> Local["SQLite / Browser Local Storage"]
    Client["API Client / Web Console"] --> API["AeroMet Data API"]
```

The app's local storage layer and the data API are currently independent implementations; dashed lines denote paths not yet connected end-to-end. See [Architecture & Protocols](docs/ARCHITECTURE.md) for details.

## Public Scope & Attribution

This repository is a separately curated source snapshot and excludes original working-directory history, Wi-Fi passwords, API keys, device UUIDs / AuthKeys, flash backups, user records, and serial logs. All credentials must be configured solely in the user's own environment.

Third-party SDKs and fonts are not bundled in full; pinned versions and acquisition instructions are listed in [THIRD_PARTY.md](THIRD_PARTY.md). Public visibility does not imply a single uniform open-source license: original licenses remain effective for each component, and licensing for original code and art assets is specified in [LICENSE.md](LICENSE.md).
