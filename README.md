# MangroveGuard App

A field mangrove scanning application that turns on-device camera captures
into stability assessments. The app pairs a guided camera scan and YOLOv8
Nano TensorFlow Lite vision pipeline with SQLite persistence and background
sync to the MangroveGuard web dashboard.

## Features

- Guided camera scan workflow with on-device YOLOv8 Nano instance
  segmentation via TensorFlow Lite.
- Direct stability classification (`High`, `Moderate`, or `Low`) from model
  output and confidence score.
- Local persistence via `SqliteScanRepository` (`mangroveguard_scans.db`) with
  one-time migration from legacy `PrefsScanRepository` (`SharedPreferences`)
  and a 10,000-row retention cap.
- Device pairing via QR code, device registration, and session management.
- Per-scan sync tracking (`pending` → `syncing` → `synced` / `failed`) with
  single/batch uploads and exponential backoff retry.
- One-time onboarding flow that routes directly to the main navigation shell.

## System Architecture

Flutter Mobile App (this repo)     Web Dashboard (mangroveguardweb/)+----------------------------+     +----------------------------+| Camera & QR scan           |     | Express server (server.js) || YOLOv8 TFLite (isolate)    | --> | - SQLite persistence       || Stability classification   |     | - REST API + SSE streams   |+-------------+--------------+     +-------------+--------------+|                                  ^|  POST /api/scans                 | GET /api/scans|  POST /api/scans/batch           | GET /api/scans/events (SSE)|  POST /api/devices              | GET /api/devices|  POST /api/sessions             | GET /api/sessions|  GET  /api/pair/qr              | GET /api/pair/status|  POST /api/pair/confirm         | GET /api/health|  POST /api/pair/unpair          |v                                  |+----------------------------------------------+| Local Persistence & Sync Queue               || - SQLite (mangroveguard_scans.db)            || - SharedPreferences (legacy + pairing keys)  || - Image directory (scan_captures)            |+----------------------------------------------+
### Components

- **Flutter UI & Scanner** (`lib/views/`, `lib/widgets/`, `lib/theme/`) —
  Onboarding screen, bottom-navigation shell, camera scan view, scanner
  state machine, background inference isolate, stability metrics view, recent
  scans list, and about page.
- **Detection & Sync Services** (`lib/services/`) — Platform-conditional
  YOLOv8 TFLite detector (`mangrove_detector_native.dart` on Android/iOS,
  `mangrove_detector_web.dart` stub on web) and injectable `SyncClient`
  handling pairing, device/session lifecycle, image downscaling, and retries.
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
| `POST` | `/api/devices` | Register device (`device_id` + `device_name`) |
| `POST` | `/api/sessions` | Create or ensure session (`session_id` + `device_id`) |

### Scans & Health

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/scans` | Upload a single scan |
| `POST` | `/api/scans/batch` | Upload a batch of scans (up to 50 scans, 25 MB total) |
| `GET` | `/api/health` | Liveness probe (`GET /` also used to gate sync actions) |

## Local Setup

### Prerequisites

- Flutter / Dart (`sdk: ^3.10.7`)
- Android SDK (`minSdk` 26) or Xcode / iOS toolchain for mobile targets

### Install and run

```bash
flutter pub get
flutter run
Useful commandsBashflutter analyze
flutter test
flutter pub run flutter_launcher_icons
flutter pub run flutter_native_splash:create
Key Dependencies & Runtime NotesAreaPackage / SettingNotesInferencetflite_flutter, imageNNAPI (Android) / Metal (iOS) in release mode; 2 interpreter threads; fixed metersPerPixel = 0.003Camera & QRcamera, image_picker, mobile_scanner, permission_handlerGuided camera capture, gallery picker, and QR scanningSync & Identityhttp, device_info_plus3-attempt exponential backoff retry; images downscaled to 1200 px wide JPEG (quality 82, 8 MB cap)Local Storagesqflite, shared_preferences, path_provider, path10,000-row retention cap; WHERE sync_state != 'synced' queue; scan_captures image dirProject Layoutmangroveguardapp/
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
      onboarding_page.dart        First-run onboarding
      main_nav_page.dart          Shell with bottom nav
      scanner_page.dart           Camera scan screen
      scanner_camera.dart         Camera preview + capture
      scanner_controller.dart     Scanner state machine
      scanner_isolate.dart        Isolate for inference off main thread
      scanner_ui/                 Scanner overlay widgets
      metrics_page.dart           Stability metrics view
      recent_scan_page.dart       Recent scans list
      about_page.dart             App info
    widgets/                      Reusable UI widgets
StorageTwo repository implementations share the ScanRepository interface:RepositoryBackendStatusPrefsScanRepositorySharedPreferences StringList under recent_tree_scans_v1Legacy, still presentSqliteScanRepositorySQLite (mangroveguard_scans.db) with scans + meta tablesCurrentMigration from SharedPreferences to SQLite runs once and idempotently viaSqliteScanRepository.openMigratingFromPrefs(). It copies rows once (flaggedin meta(key='prefs_migrated')), keeps the legacy key as a rollback safetynet, and trims beyond 10,000 rows (newest kept).SharedPreferences keys used by the app:showHome — onboarding completion flagrecent_tree_scans_v1 — legacy scan listpaired_server_url — paired dashboard URLmangrove_device_id — stable device IDmangrove_session_id — stable session IDLicenseMIT