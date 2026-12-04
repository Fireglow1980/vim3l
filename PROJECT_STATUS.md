# Project status — Khadas VIM3L

Last updated: 2026-12-04

## Objective

Fix recurring Android 9 system_server ANRs on Khadas VIM3L build V251211. Prefer a narrowly scoped, auditable fix over a full OS rebuild. The user has stated that the required disk capacity for a full rebuild is not currently available.

## Reported device/build facts

| Item | Value |
|---|---|
| Board | Khadas VIM3L |
| SoC / GPU | Amlogic S905D3 / Mali-G31 |
| Android | 9 / API 28 / arm64 |
| Kernel | 4.9.113 |
| Build display | VIM3L-Android-9-64bit-V251211 |
| Vendor fingerprint | Khadas/kvim3l/kvim3l:9/PPR1.180610.011/20251211:userdebug/test-keys |
| System fingerprint | OnePlus/OnePlus6/OnePlus6:8.1.0/OPM1.171019.011/06140300:user/release-keys |
| Historical ADB serial | c8631471d530 |

The fingerprint mismatch is real in the collected output. The firmware installed during the November 22, 2026 ANR window remains UNKNOWN.

## Confirmed ANR mechanism

Thirteen ANR traces were collected from 2026-11-22. The recurring deadlock pattern appears in all 13; two representative traces received full-stack analysis, and the remaining traces were checked for the recurring pattern.

1. CertificateMonitor work executes on the shared Android BackgroundThread.
2. It calls KeyChain.bindAsUser() and blocks in LinkedBlockingQueue.take(), with no timeout in the examined Android 9 implementation.
3. The examined four-argument Context.bindServiceAsUser() path delivers ServiceConnection callbacks through the system-server main-thread handler.
4. The system-server main thread is simultaneously blocked in GnssGeofenceProvider.runOnHandlerThread(), waiting for a FutureTask on BackgroundThread.
5. BackgroundThread waits for a callback on main; main waits for BackgroundThread.

GNSS/geofence is part of the observed wait cycle; evidence does not establish GNSS as an independent initiating defect.

## Status table

| Work item | Status | Qualification |
|---|---|---|
| Mutual-wait mechanism | CONFIRMED | Traces plus examined Android 9 callback path |
| Exact V251211 framework source identity | PROBABLE / HIGH | frameworks/base was not pinned in firmware manifest |
| Stage72 dedicated CertificateMonitor thread patch | REVIEWED, NOT BUILD-READY | Apply-test passed against supplied DPMS source copy; no platform build/runtime test |
| Stage73 CompactDex patch | UNDER AUDIT | No patched binary approved |
| DISM_BASE_OFFSET = 0x14DF48 | UNPROVEN | Requires target method/code_item/file-offset mapping |
| VDEX repack correctness | UNPROVEN | Version-specific structure and integrity metadata need review |
| Device installation | NOT AUTHORIZED | No system writes or flash without explicit approval |

## Immediate task — Stage73.3

Read-only verification of:
- stage53_vdex_output/services_classes.cdex
- stage_device_V251211_framework/oat_arm64/services.vdex
- original disasm.log
- build_patch_v251211.py and related constants
- Stage73.1 and Stage73.2 reports, if present

Record absolute paths, sizes, SHA-256, provenance, VDEX version/layout, embedded CDex boundaries, all occurrences of the expected 34-byte sequence, and exact mapping to the target method/code_item.

A byte-pattern match alone cannot confirm the offset. Allowed verdicts: OFFSET CONFIRMED, OFFSET REJECTED, OFFSET UNPROVEN.

## Handoff checklist

- [ ] Obtain and review Stage73.2 audit report.
- [ ] Obtain Stage73.3 report and its evidence.
- [ ] Independently inspect pre_build_check.py, build_patch_v251211.py, and verify_patch_v2.py.
- [ ] Verify CDex/VDEX structure and target offset mapping.
- [ ] Decide whether Method C is viable or needs rework.
- [ ] Revisit source-level mitigation if binary patching is unsafe.

## Hard safety gates

Until explicitly approved:
- Do not run binary patch builders.
- Do not modify CDex, VDEX, ODEX, ART, boot, or system partitions.
- Do not repack firmware or create a flashable image.
- Do not write to the Khadas device, replace framework files, or flash.
- Do not publish proprietary firmware/binary payloads.

Read-only inspection and documentation are allowed. A new chat or agent must read this file and the evidence docs before proposing execution steps.
