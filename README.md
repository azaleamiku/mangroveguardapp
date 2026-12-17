# MangroveGuard App

A field mangrove scanning application that turns on-device camera captures
into stability assessments. The app pairs a guided camera scan and a YOLOv8
Nano TensorFlow Lite object-detection pipeline with SQLite persistence and
background sync to the MangroveGuard web dashboard.

## Features

- Guided camera scan workflow with on-device YOLOv8 Nano object detection
  via TensorFlow Lite (NNAPI on Android, Metal on iOS in release builds).
- Stability classification (`High`, `Moderate`, or `Low`) from model output
  and confidence score, with the detected tree bounding box retained for
  the overlay.
- Local persistence via `SqliteScanRepository` (`mangroveguard_scans.db`) with
  one-time, idempotent migration from the legacy `PrefsScanRepository`
  (`SharedPreferences`) and a 10,000-row retention cap (newest kept).
- Device pairing via QR code, device registration, and session management.
- Per-scan sync tracking (`pending` → `syncing` → `synced` / `failed`) with
  single/batch uploads, per-id failure tracking, and retry with backoff
  (3 attempts, 1s base delay).
- One-time onboarding and feature walkthrough that route into the main
  navigation shell.

## System Architecture

```text
Flutter app (this repo)                        Web dashboard (mangroveguardweb/)
┌────────────────────────────┐   HTTPS/JSON    ┌────────────────────────────────┐
│ Camera capture / QR pairing│ ──────────────► │ Express API (server.js)        │
│ YOLOv8 Nano (TFLite)       │                 │ SQLite (better-sqlite3)        │
│ Stability classification   │                 │ REST endpoints + SSE streams   │
└──────────────┬─────────────┘                 └──────────────┬─────────────────┘
               │ local SQLite + sync queue                    │
               └──── pending scans upload ────────────────────┘
```

### Components

- **Flutter UI & Scanner** (`lib/views/`, `lib/widgets/`, `lib/theme/`) —
  onboarding and feature walkthrough, bottom-navigation shell, camera scan
  view, QR pairing, scanner state machine, background inference isolate,
  stability metrics view, recent scans list, and about page.
- **Detection & Sync Services** (`lib/services/`) — platform-conditional
  YOLOv8 TFLite detector (`mangrove_detector_native.dart` on Android/iOS,
  `mangrove_detector_web.dart` stub on web) and injectable `SyncClient`
  handling device/session registration, image downscaling, uploads, and
  retries.
- **Persistence & Domain Layer** (`lib/data/`, `lib/domain/`, `lib/models/`) —
  `ScanRepository` contract with `SqliteScanRepository` (current) and
  `PrefsScanRepository` (legacy), plus `Scan`, `SyncState`, `MangroveTree`,
  `RecentTreeScan`, `Result`, and `SyncError`.

## API & Sync Reference

Full wire protocol details (camelCase vs snake_case aliases, idempotency,
error envelopes) are documented in `mangroveguardweb/CONTRACT.md`.

### Pairing, Devices & Sessions

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/pair/qr` | Fetch pairing token + QR data URL from server |
| `POST` | `/api/pair/confirm` | Confirm device pairing with server |
| `POST` | `/api/pair/unpair` | Unpair device from server |
| `GET` | `/api/pair/status` | Check pairing status |
| `POST` | `/api/devices` | Register or update device (`device_id` + `device_name`) |
| `POST` | `/api/sessions` | Create or ensure session (`session_id` + `device_id`) |
| `POST` | `/api/sessions/:sessionId/end` | End a session (sets `endedAt`) |

### Scans & Health

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/scans` | List recorded scans (newest first) |
| `POST` | `/api/scans` | Upload a single scan |
| `POST` | `/api/scans/batch` | Upload a batch (up to 50 scans, 25 MB total, 5 MB per scan) |
| `GET` | `/api/scans/events` | SSE stream of scan updates |
| `GET` | `/api/health` | Liveness probe (`GET /` is also used to gate sync actions) |

## Local Setup

### Prerequisites

- Flutter / Dart (`sdk: ^3.10.7`)
- Android SDK (`minSdk` 26) or Xcode / iOS toolchain for mobile targets
  (web and desktop targets build, but web detection is a stub)

### Install and run

```bash
flutter pub get
flutter run
```

### Useful commands

```bash
flutter analyze
flutter test
flutter pub run flutter_launcher_icons
flutter pub run flutter_native_splash:create
```

### Key dependencies & runtime notes

| Area | Packages / settings | Notes |
|---|---|---|
| Inference | `tflite_flutter`, `image` | YOLOv8 Nano TFLite model; NNAPI (Android) / Metal (iOS) in release mode; 2 interpreter threads |
| Camera & QR | `camera`, `image_picker`, `mobile_scanner`, `permission_handler` | Guided camera capture, gallery picker, and QR scanning |
| Sync & identity | `http`, `device_info_plus` | 3 attempts with backoff; images downscaled to 1200 px wide JPEG (quality 82) and skipped if over 8 MB |
| Local storage | `sqflite`, `shared_preferences`, `path_provider`, `path` | 10,000-row retention cap; `WHERE sync_state != 'synced'` queue; `scan_captures` image directory |

### Project layout

```text
mangroveguardapp/
  lib/
    main.dart                     App entry; onboarding vs home gate
    constants/
      app_constants.dart          Storage keys and API path constants
    data/
      scan_repository.dart        Abstract persistence contract
      prefs_scan_repository.dart  SharedPreferences-backed repo (legacy)
      sqlite_scan_repository.dart SQLite-backed repo with migration from prefs
    domain/
      scan.dart                   Scan entity + SyncState enum + JSON (de)serialization
    models/
      mangrove_tree.dart          TreeBounds, StabilityAssessment, MangroveTree
      recent_tree_scan.dart       UI view-model with stable scanId
      result.dart                 Ok/Err sealed result type
      sync_error.dart             Sync error types with retry semantics
    services/
      mangrove_detector.dart      Platform-conditional export (native/web)
      mangrove_detector_native.dart TFLite YOLOv8 detector (Android/iOS)
      mangrove_detector_web.dart  Web stub (unsupported)
      sync_client.dart            Injectable sync client: upload, retry, pairing, lifecycle
      sync_dependencies.dart      DI abstractions (EndpointProvider, DeviceIdentityProvider, ImageEncoder, ScanHttpClient)
    theme/
      colors.dart                 App color palette
    views/
      onboarding_page.dart        Onboarding + feature walkthrough
      main_nav_page.dart          Shell with bottom nav
      scanner_page.dart           Camera scan screen + QR pairing
      scanner_camera.dart         Camera preview + capture
      scanner_controller.dart     Scanner state machine
      scanner_isolate.dart        Isolate for inference off main thread
      scanner_ui/                 Scanner overlay widgets
      metrics_page.dart           Stability metrics view
      recent_scan_page.dart       Recent scans list
      about_page.dart             App info
    widgets/                      Reusable UI widgets
  assets/models/                  mangroveModel.tflite
  images/                         Launcher and splash assets
  test/                           Unit and widget tests
```

## Storage

Two repository implementations share the `ScanRepository` interface:

| Repository | Backend | Status |
|---|---|---|
| `PrefsScanRepository` | `SharedPreferences` StringList under `recent_tree_scans_v1` | Legacy, still present |
| `SqliteScanRepository` | SQLite (`mangroveguard_scans.db`, `scans` + `meta` tables) | Current |

Migration from `SharedPreferences` to SQLite runs once and idempotently via
`SqliteScanRepository.openMigratingFromPrefs()`. It copies rows once (flagged
in `meta` key `prefs_migrated`), keeps the legacy key as a rollback safety
net, and trims beyond 10,000 rows (newest kept).

SharedPreferences keys used by the app:

| Key | Purpose |
|---|---|
| `showHome` | Onboarding completion flag |
| `recent_tree_scans_v1` | Legacy scan list |
| `paired_server_url` | Paired dashboard URL |
| `mangrove_device_id` | Stable device ID |
| `mangrove_session_id` | Stable session ID |

## License

Copyright (c) 2026 Ivan Kly B. Lamason, Elzen Rein Marco Maceda, Dan Coby G. Tabao, and Vincent N. Pensader. All rights reserved.

This repository is made available for viewing and evaluation purposes only. No permission is granted to copy, modify, distribute, or use this software or its associated assets, trademarks, or designs without prior written permission from the copyright holders.