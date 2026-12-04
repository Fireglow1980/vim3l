# Investigation and patch history

This is a handoff summary, not a replacement for original stage reports. Add original reports and scripts when they are available and their provenance is clear.

## Stage42–43 — framework source workspace

- Stage42: D:\khadas\frameworks_base_stage42
- Stage43: D:\khadas\frameworks_base_stage43
- Both reported HEAD: 9799ac6004d0c6264f88de41f01737a509599c55.
- Stage42 origin: https://github.com/khadas/android_frameworks_base.git
- Stage43 was cloned locally from Stage42 and had no remote configured.
- Stage42 modified DevicePolicyManagerService.java used LF; Stage43 used CRLF. After CR-at-EOL normalization, their logical diff was empty.
- Comparing the working tree against the .bak original while ignoring CR-at-EOL reduced meaningful changes to one DPMS.java change (reported +10/-2); other apparent file diffs were EOL noise.
- Exact source correspondence to V251211 is not proven because frameworks/base was not pinned in the firmware manifest.

## Stage71 — ANR and source correlation

Reported workstation path: D:\khadas\STAGE71_ANR_AND_SOURCE_CORRELATION_REPORT.md.

Corrections and limitations:
- Recurring deadlock pattern in 13/13 traces; only two representative full traces were deeply checked.
- The 13 files are not established as whole-file byte-identical.
- ANR line numbers aligned with supplied original framework source copies, supporting source lineage but not exact firmware identity.
- Device-side SHA checks were reported, but independent PC-side verification of every transferred file was not established due to a separate MCP filesystem/path issue.
- Historical firmware at the ANR time remains unknown.
- Missing files in a partial source mirror do not prove that Khadas never modified them.

## Stage72 — dedicated CertificateMonitor thread patch review

Reported artifacts:
- D:\khadas\STAGE72_CERTIFICATE_MONITOR_FINAL_PATCH_REVIEW.md
- D:\khadas\STAGE72_DPMS_CERTMON_UNIFIED.patch

Summary:
- Clarified that the relevant class is com.android.internal.os.BackgroundThread, not a nonexistent com.android.server.BackgroundThread.
- Reviewed isolating CertificateMonitor work on a dedicated HandlerThread.
- Apply-test against a copy of the supplied original DPMS source passed.
- No platform build or device test was performed; patch was not declared READY FOR BUILD.
- Lifecycle and integration details remain to be reviewed.
- A separate older patch under GLOBAL_ANR_RESEARCH/patches was reported incomplete/broken and must not be applied.

## Stage73 — CompactDex/VDEX binary patch exploration

Reported Stage73.1 artifacts:
- D:\khadas\STAGE73_1_BINARY_PATCH_ARTIFACT_REVIEW.md
- D:\khadas\build_patch_v251211.py
- D:\khadas\verify_patch_v2.py

Stage73.2 audit scope:
- Independently audit builder and verifier.
- Verify artifact provenance, CDex/VDEX structures, offsets, method/code_item mapping, instruction semantics, string pools, VDEX repack, and integrity metadata.
- No builder execution, binary mutation, device write, repack, flash, or GitHub publication.

Stage73.3 task:
- Verify whether DISM_BASE_OFFSET = 0x14DF48 is actually the file offset of the target method's code_item in V251211 CDex.
- Inspect stage53_vdex_output/services_classes.cdex, stage_device_V251211_framework/oat_arm64/services.vdex, original disasm.log, and scripts.
- A 34-byte expected-byte search is only a locator aid; it cannot alone prove the offset.
- Required verdict: OFFSET CONFIRMED, OFFSET REJECTED, or OFFSET UNPROVEN.

## History policy

When adding stage artifacts, record original filename/path, source and extraction method, device/build identity, date if known, byte size, SHA-256, whether original/transformed/generated, and review status. Do not reconstruct missing reports and present them as original artifacts.
