# VKAA-03-MODEL-LIFECYCLE-01 — controlled native learning candidates and versioned datasets

- TASK_ID: VKAA-03-MODEL-LIFECYCLE-01
- PROJECT: VK_ADAPTIVE_ADMINISTRATOR
- PRIORITY: HIGH
- STATUS: COMPLETE_REPOSITORY_SOURCE
- OBJECTIVE: Persist owner-review labels, version reproducible dataset evidence, manually train one of seven small native neural candidates, register unpromoted weights and permit read-only diagnostic inference separate from command execution.
- SOURCE_PLAN_OR_REQUEST: Vlad 2026-12-06 VK ADAPTIVE ADMINISTRATOR campaign.
- CURRENT_STATE: Source checkpoint 5073b2ee4eaa30a59672f80cc3dcaa7d9fa2f040, 23/23 isolated tests PASS. Model specs exist but no in-app dataset review/training/inference workflow.
- PREREQUISITES: VKAA-01 foundation storage and policy, VKAA-02 discovery source checkpoint, dataset provenance and review.
- DEPENDENCIES: VKAA-01-FOUNDATION-01; VKAA-02-DISCOVERY-01.
- AFFECTED_COMPONENTS: New model_manager, storage additive migration, engine/registry, desktop learning UI text, tests/docs only in implementation repo.
- PROTECTED_COMPONENTS: existing VK models/approved memory and identity; no auto promotion, no external providers, no owner-scoped datasets, no source edits to legacy paths.
- EXECUTION_CLASS: AUTONOMOUS_REPOSITORY_SAFE
- CODEX_ALLOWED: NO
- ACCEPTANCE_CRITERIA:
  1. Captured examples remain REVIEW_REQUIRED until a separate explicit owner label action.
  2. Dataset revision carries content SHA, provenance and stable record count; no silent overwrite.
  3. Training is explicit and resource bounded, weights are JSON-only, small candidate neural model, NOT a production model; synthetic fixtures marked SYNTHETIC_TEST_ONLY.
  4. Read-only model prediction cannot grant tool or policy authority, includes unknown/uncalibrated semantics.
  5. Existing SQLite v1 application DB migrates safely and preserves memory, audit and candidate rows.
  6. Unit/negative/model tests PASS in isolated environment. Windows perf/model accuracy on owner data NOT VERIFIED.
  7. GitHub source/diff review and checkpoint with rollback.
- VALIDATION_METHOD: 23 existing tests + new v1-to-v2 migration, controlled label/training/predict, synthetic-only gating, path-boundness, resource limits and no promotion.
- PRE_CHANGE_CHECKPOINT: 5073b2ee4eaa30a59672f80cc3dcaa7d9fa2f040.
- ROLLBACK_METHOD: revert source commit; do not automatically downgrade SQLite v2 after user data saved; restore from pre-migration SQLite snapshot if needed.
- EVIDENCE_PATHS: evidence/VKAA-03-MODEL-LIFECYCLE-01/SCOUT.md; evidence/VKAA-03-MODEL-LIFECYCLE-01/WORKER.md; review/VKAA-03-MODEL-LIFECYCLE-01.md; checkpoints/VKAA-03-MODEL-LIFECYCLE-01.md.

- SOURCE_COMMIT: 92cd80912eff6db5784ceabd106509cb9db5a732.
- ISOLATED_TESTS: 27/27 PASS; ZIP manifest/checksums 29/29 PASS.
- REVIEW: review/VKAA-03-MODEL-LIFECYCLE-01.md (source scope PASS, no third-party audit).
- CHECKPOINT: checkpoints/VKAA-03-MODEL-LIFECYCLE-01.md.
- REAL_WINDOWS_RUNTIME: NOT VERIFIED.
- OWNER_SPECIFIC_TRAINED_MODELS: NOT VERIFIED (no production weights).
