# Evidence, provenance, and change-control rules

## Evidence labels

- CONFIRMED — directly supported by primary artifacts or reproducible checks.
- PROBABLE / HIGH — strong evidence, but an identity/provenance link remains unproven.
- UNPROVEN — plausible claim without enough evidence.
- REJECTED — evidence contradicts the claim.
- UNKNOWN — no reliable evidence either way.
- NOT TESTED — no build/runtime/device validation has been performed.

Do not turn absence of evidence into proof of absence.

## Artifact provenance

For every report, script, source file, dump, image, or binary added, record:
- original filename and path;
- source (device pull, firmware extraction, source checkout, generated, or user-provided);
- device/build identity where applicable;
- extraction/capture procedure and date, if known;
- byte size and SHA-256;
- whether original, transformed, or generated;
- review status and limitations.

Never invent missing provenance. Use UNKNOWN.

## Firmware identity cautions

The reported build display is VIM3L-Android-9-64bit-V251211 and the vendor fingerprint identifies Khadas Android 9, while the collected system fingerprint identifies OnePlus 6 / Android 8.1. The firmware used during the November 22, 2026 ANR window is not proven to be V251211. Reported device RTC and file timestamps were anomalous and must not be used as sole provenance evidence.

## Binary patch review rules

- A byte-pattern match does not prove method identity or file-offset correctness.
- A successful script exit does not prove output validity.
- A byte-level verifier is not a substitute for independent parsing and disassembly.
- Validate exact binary format/version before applying offsets.
- Preserve originals and hashes; never overwrite source artifacts.
- Keep patch experiments offline and in separate output paths.
- Do not publish proprietary firmware payloads or binaries without confirming redistribution rights.

## Device safety gates

Explicit user approval is required before:
- running a patch builder that creates or modifies binary artifacts;
- replacing framework files or system partitions;
- changing boot, dtbo, vendor, or system partitions;
- repacking firmware;
- rebooting into recovery/bootloader for modification;
- flashing or installing a patched image.

No action on the device is authorized by a documentation update. Read-only inspection is allowed within the agreed scope.

## Git repository hygiene

- Commit reviewed reports, source diffs, scripts, and hash manifests when provenance is clear and licensing permits.
- Do not commit firmware images, extracted proprietary ODEX/VDEX/ART/CDex, boot images, device backups, private keys, access tokens, or personal data.
- Avoid unreviewed/generated binaries.
- Keep experimental changes clearly labelled.
- Commit messages should state whether content is evidence, analysis, or experiment.
