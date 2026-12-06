# Worker evidence — VKAA-01-FOUNDATION-01

## Source authority
- Repository: nevincho/VK_ADAPTIVE_ADMINISTRATOR, private main.
- Initial commit: e07338589a77f8699ed04cf251b387767f8ddbaa.
- Foundation: 6b782879d51e14de1b6ef775a8b2678a39ada48a, 27 changed files.
- Safety correction: 3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3, 5 changed files.
- Verified via GitHub fetch_commit, compare_commits and file blob fetch. Local isolated source git-blob hashes matched transmitted GitHub blob SHAs for all 27 files before main update; current 5 files reuploaded from corrected staged source.
- No source was written to WORKSHOP, existing VK or TANGRA.

## Test objective
Unit tests for explicit command registry/parser, root denial, protected legacy path, source-only file operations, cancellation, state write policy, model promotion rejection, memory persistence/provenance/versioning, SQLite backup, audit redaction, ML candidate review, gateway disabled and synthetic model pipeline.

## Results
- Isolated Python 3.13.5/Linux harness: 20/20 unittest PASS, 0.284 seconds (one observed run).
- Syntax: `compileall -q vk_adaptive` PASS.
- CLI smoke: `python -m vk_adaptive.cli ... STATUS SYSTEM` returns runtime observations of isolated Linux harness only, NOT owner Windows telemetry.
- Synthetic test training via `scripts/train_native.py --model-id VK-M01 --synthetic-test-only`: holdout 3, accuracy 2/3 = 0.6667, candidate unpromoted. This is pipeline-only evidence, not owner model quality.
- Reproducible ZIP candidate preview: 27 files, 38,408 bytes, SHA-256 `76a379abe58b00e993201eaf7609a48cf79690b6e6aecd878b6c4d078fa149c1`, manifest hashes 27/27 valid, zip testzip PASS; source_commit 3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3.
- UI launch, Windows host, actual user files, hardware GPU, security-penetration tests: NOT VERIFIED.

## Security hardening in correction
- Distinct bounded `state_write` capability for SQLite-own writes.
- File scan hard caps: 4,000 directories / 100,000 entries / 2,000 matches.
- Direct model-version promotion blocked until review.
- Resolved target protected path check in policy.
