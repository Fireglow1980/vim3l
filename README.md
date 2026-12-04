# Khadas VIM3L — Android 9 stability investigation

This repository is the durable project notebook for diagnosing and fixing recurring ANRs on a Khadas VIM3L running Android 9 (64-bit).

## Objective

Resolve the confirmed system_server deadlock involving CertificateMonitor and KeyChain.bindAsUser() on the V251211 build, preferably without a full Android rebuild.

## Current status

- ANR mechanism: CONFIRMED from collected traces and Android 9 source-path analysis.
- Exact frameworks/base source correspondence to V251211: PROBABLE / HIGH, not proven.
- Stage72 source mitigation: reviewed, not declared build-ready.
- Stage73 CompactDex/VDEX patch: under audit, not build-ready.
- DISM_BASE_OFFSET = 0x14DF48: UNPROVEN pending structural Stage73.3 verification.
- No patched binaries are approved for installation. No device write, repack, build, or flash is authorized.

See PROJECT_STATUS.md and docs/ for the technical handoff.

## Device summary

- Board: Khadas VIM3L
- SoC: Amlogic S905D3; GPU: Mali-G31
- Android 9 / API 28 / arm64
- Kernel 4.9.113
- Reported build display: VIM3L-Android-9-64bit-V251211
- Historical ADB serial: c8631471d530

The collected system fingerprint identifies OnePlus 6 / Android 8.1, while the vendor fingerprint identifies Khadas Android 9. Do not ignore this mismatch. The firmware installed during the historical ANR window is not conclusively known.

## Evidence discipline

Label claims CONFIRMED, PROBABLE, UNPROVEN, REJECTED, UNKNOWN, or NOT TESTED. A matching byte sequence or successful script exit is not proof of binary structural correctness.

## Repository hygiene

Commit reviewed documentation, source diffs, scripts, and provenance manifests. Do not commit proprietary firmware images, extracted ODEX/VDEX/ART/CDex payloads, device backups, credentials, private keys, or personal data. A documentation commit never authorizes a build, install, or flash.
