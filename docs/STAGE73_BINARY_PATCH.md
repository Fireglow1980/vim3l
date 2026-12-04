# Stage73 — CompactDex/VDEX patch investigation

## Objective

Determine whether a narrowly scoped binary patch can implement the reviewed CertificateMonitor isolation fix on exact V251211 framework artifacts without a full Android rebuild.

This method is experimental and is not approved for execution or installation.

## Reported inputs

- stage53_vdex_output/services_classes.cdex
- stage_device_V251211_framework/oat_arm64/services.vdex
- build_patch_v251211.py
- verify_patch_v2.py
- disasm.log

The files themselves are not currently stored in this repository. Their provenance must be verified before analysis.

## Critical unresolved constant

DISM_BASE_OFFSET = 0x14DF48 was carried forward as an assumption from an older Stage67 workflow. It is not a verified V251211 offset.

A disassembly column was interpreted as DEX 16-bit code-unit offsets based on instruction-width transitions. That may explain the column's unit, but it does not establish the mapping from a method-relative code-unit offset to a CDex file offset.

Keep these address spaces distinct:
1. disassembler display address;
2. DEX code-unit offset within the instruction stream;
3. byte offset within a code_item;
4. file offset within CompactDex;
5. offset within an embedded VDEX payload.

A correct mapping requires structural identification of the target method and its code_item, not a blind byte-pattern search.

## Why a 34-byte match is insufficient

Finding EXPECTED_ORIG (34 bytes) at a candidate offset only proves that the sequence exists there. It does not prove that:
- the bytes belong to the intended method;
- the candidate is the method's code_item;
- disassembler-base arithmetic is correct;
- code_item boundaries and register/ins/outs metadata are valid;
- replacement instructions are semantically correct;
- CompactDex auxiliary tables, offsets, and VDEX metadata remain valid after modification.

If multiple occurrences exist, enumerate and structurally classify all of them.

## Required Stage73.3 checks

Read-only:
1. Record absolute path, byte size, SHA-256, and provenance for each input.
2. Identify VDEX version from actual header bytes.
3. Parse VDEX layout and identify embedded DEX/CDex boundaries using the matching Android 9 format.
4. Verify whether standalone CDex corresponds to embedded payload or document the exact transformation.
5. Enumerate every EXPECTED_ORIG occurrence and show surrounding bytes.
6. Identify the target method and code_item using a parser/disassembler independent of the builder.
7. Reconcile address spaces and derive or reject 0x14DF48.
8. Review verifier; byte-search-only checks are insufficient to establish structural correctness.

Allowed offset verdicts:
- OFFSET CONFIRMED — target method and code_item mapping proven.
- OFFSET REJECTED — evidence proves the value is wrong.
- OFFSET UNPROVEN — available evidence is insufficient.

## Additional requirements before any offline patch test

Even if the offset is confirmed, review:
- CompactDex header and auxiliary-section handling;
- method/code_item boundaries and instruction encoding;
- registers, invoke forms, method/field/string references;
- string_ids and string_data_item encoding, including ULEB128 lengths;
- map/list and offset consistency;
- try/catch and debug-info references;
- VDEX header, embedded payload boundaries, checksums, and version-specific metadata;
- legality of code growth and all affected offsets;
- output verification with an independent parser and disassembler.

A valid offset is necessary but far from sufficient for a safe binary patch.

## Legacy Stage67 warning

An older build_patch.py was reviewed and found to contain serious issues: assumptions about flat string/pointer tables, unproven CompactDex offset mapping, questionable VDEX splice logic, omitted integrity-metadata handling, and an apparent undefined/capitalization variable error path. That script was described as V200918-specific and must not be reused for V251211.

These findings apply to the legacy Stage67 script, not automatically to build_patch_v251211.py. The new builder must be audited independently.

## Execution gate

Do not run pre_build_check.py if it mutates scripts or other files. Do not run build_patch_v251211.py until a controlled offline test is explicitly authorized after structural review.

No device writes, system partition replacement, firmware repack, or flashing is authorized.
