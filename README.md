# YBM Picker & Packer

<p align="center">
  <img src="images/ybm-app-mark.png" alt="YBM Picker & Packer app icon" width="115">
  <img src="images/warehouse-login-yourbuildmart.png" alt="YourBuildMart warehouse login artwork" width="190">
</p>

Official Android APK distribution for authorized YourBuildMart warehouse employees. This repository hosts signed production APKs and authenticated update information. Application source code and private signing credentials are kept separately.

## Current production release

Release record: 19 December 2026.

| | |
| --- | --- |
| Version | **1.0.6** |
| Android version code | 100123 |
| Availability | Live, optional, 100% of eligible production devices |
| APK size | 53.44 MB (53,441,690 bytes) |
| Android | 7.0+ (API 24) |
| Device architectures | arm64-v8a, armeabi-v7a, x86, x86_64 |
| SHA-256 | `f1d0779e58a0df6d29ff3f4ec76dab201cf45fdd04f5b769624b88afbb7c1a35` |

**[Download YBM Picker & Packer 1.0.6](https://github.com/Aaditya-kumar-singh/Picker-Packer-Releases/releases/download/production-build-100123/app.apk)**

[View release notes](https://github.com/Aaditya-kumar-singh/Picker-Packer-Releases/releases/tag/production-build-100123) · [All releases](https://github.com/Aaditya-kumar-singh/Picker-Packer-Releases/releases) · [Signed production channel](channels/production.json)

The current signed channel determines the eligible version. Use the official link or the in-app updater; do not install APKs forwarded from unverified sources.

## What the app does

| Role or tool | Workflow |
| --- | --- |
| Picker | Sign in, go on duty, select assigned orders, scan items, confirm quantities and finish picking |
| Packer | Confirm packing, use the package barcode and print labels |
| Dispatch | Prepare packed orders for authorized rider assignment |
| History | Review completed work and reprint confirmed package barcodes |
| Profile | Manage duty status, check for updates and review install history where available |
| Bluetooth printer | Search/select a paired supported printer and print labels on demand |
| Camera scanner | Scan and validate product or package barcodes |

```mermaid
flowchart LR
  A[Assigned order] --> B[Picking and barcode scan]
  B --> C[Packing]
  C --> D[Package label]
  D --> E[Physical barcode scan]
  E --> F[Dispatch]
```

The artwork at the top is included in the APK. The diagram describes the warehouse workflow, not a device screenshot.

## Installing and updating

For an approved first installation, download the APK on your Android phone, open it and follow Android's installation prompt. If Android requests permission to install from your chosen source, allow it only for the trusted installation. Sign in using your own authorized production account.

If the existing app has its in-app updater, use **Profile > CHECK FOR UPDATES**. The new APK replaces the previous compatible version after verification and Android confirmation. Do not uninstall the existing app just to apply a normal update.

```mermaid
flowchart TD
  A[Open app or check for updates in Profile] --> B[Check current signed release]
  B --> C{New compatible version?}
  C -->|No| D[Continue using app]
  C -->|Yes| E[Show release notes and size]
  E --> F[Download APK]
  F --> G[Verify download and app identity]
  G --> H{Work saved and off duty?}
  H -->|No| I[Finish work and return to Profile]
  I --> H
  H -->|Yes| J[Consent and Android install confirmation]
  J --> K[Open updated app]
```

### What if you skip an update?

| Installed version | What the active 1.0.6 release offers |
| --- | --- |
| 1.0.4 | Update directly to 1.0.6 |
| 1.0.5 | Update directly to 1.0.6 |
| 1.0.6 | No newer update |
| Older app without the production updater | Contact the administrator for a compatible manual installation |

The update is a complete APK, so you do not need to install 1.0.5 first. An in-place upgrade with the same signing certificate is designed to retain compatible app data. The specific signed 1.0.4-to-1.0.6 device upgrade and data-retention path still needs independent device confirmation.

### Why can't I tap Update now?

Versions 1.0.4 and 1.0.5 require the user to finish work and go off duty before starting the update. In 1.0.6, downloading can start while on duty, but installation still requires a safe checkpoint.

1. Finish and save picking, packing, printing and any pending submissions.
2. Open Profile and tap **GO OFF DUTY**.
3. Select **APP UPDATE AVAILABLE** or **CHECK FOR UPDATES**.
4. Follow the download and installation instructions; tick the acknowledgement when prompted.
5. Approve Android's installer and reopen the app.

Optional updates can be postponed. If a download is interrupted, retry from the app. It will resume when safe or restart the transfer. Keep the current app installed if an update fails; do not delete app data as a troubleshooting step.

## What's new in 1.0.6

- Rust raster processing for barcode label printing, with a Java initialization fallback.
- Clearer Bluetooth printer errors and manual recovery from an interrupted print, without automatic duplicate prints.
- Download updates while working, then install after completing current work and going off duty.
- Improved session restoration and protection against overlapping duplicate submissions.
- Verified update history and install outcome reconciliation.

## Printing a package barcode

The supported ZP401 direct Bluetooth workflow uses a paired printer, the label preview, and an on-demand connection when you press Print. For the 60 × 40 mm default label, use the correct 2 mm gap stock; the larger centered YourBuildMart logo is included in production. Other paper settings may be selected in the label editor.

```mermaid
flowchart LR
  A[Open package label] --> B[Check paper size and preview]
  B --> C[Select paired ZP401]
  C --> D[Print label]
  D --> E[Scan physical barcode]
```

If your printer is off, turn it on, verify paper and check whether a previous attempt printed anything before retrying. You do not need to manually disconnect it after each print. Pairing alone does not prove that an arbitrary Bluetooth or BLE-only printer is compatible. Physical paper-out detection is not verified.

## How releases reach devices

The maintainer builds and tests the app locally, signs the APK, validates it and publishes an approved release asset. The production channel announces the eligible version using a signed manifest. Each supported app checks that announcement and verifies the APK's identity and checksum before asking Android to install. The developer's laptop does not need to remain running after publication.

The 1.0.6 release was built and its signed public asset verified. Development-device printing and scanning were operator-confirmed; exact signed production pilot and saved-data retention were not independently verified before the approved optional release.

If a release is withdrawn, the administrator can stop new update offers. Android does not support an ordinary downgrade over an already installed newer app. A corrected release requires a higher version code and another verified signed APK.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| Update not showing | Check internet, device date/time and Profile > CHECK FOR UPDATES |
| Update control disabled | Finish and save work, go off duty, return to Profile |
| Download interrupted | Retry in the updater; make sure enough storage is available |
| Android installation denied | Review official Android prompts; contact the administrator if still blocked |
| APK rejected | Do not use a different source or bypass signature checks; contact the administrator |
| Printer unavailable | Check power, Bluetooth permission, pairing and paper; retry manually after checking physical output |
| Login or sync problem | Verify connection and authorized account; report the message without sharing passwords or codes |

## Distribution files

- [Production manifest](channels/production.json): signed current update metadata, including eligible version and expiry.
- [Production ledger](channels/production-ledger.json): release version/revision tracking.
- [GitHub Releases](https://github.com/Aaditya-kumar-singh/Picker-Packer-Releases/releases): immutable APK assets and release notes.

Do not hand-edit channel or ledger files. The current 1.0.6 signed manifest must be refreshed or replaced by the authorized release operator before 17 January 2027, 18:07 IST.
