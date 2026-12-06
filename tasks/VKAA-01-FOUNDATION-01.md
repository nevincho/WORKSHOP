# VKAA-01-FOUNDATION-01 — VK Adaptive Administrator v0.1.0 bounded source foundation

- TASK_ID: VKAA-01-FOUNDATION-01
- PROJECT: VK_ADAPTIVE_ADMINISTRATOR
- PRIORITY: HIGH
- STATUS: COMPLETE_REPOSITORY_SOURCE
- OBJECTIVE: Establish new separate offline-first Windows administrator source skeleton with real bounded deterministic commands, a persistent SQLite store, denial policy, UI source and isolated validation tests.
- SOURCE_PLAN_OR_REQUEST: Vlad 2026-12-06 full campaign authorization; WORKSHOP campaign control file.
- CURRENT_STATE: GitHub private repo `nevincho/VK_ADAPTIVE_ADMINISTRATOR`, baseline main `e07338589a77f8699ed04cf251b387767f8ddbaa`. Existing README/.gitignore only. No original VK modification.
- PREREQUISITES: Repository access/write verified; baseline recorded; no legacy VK dependencies.
- DEPENDENCIES: VK-ADAPT-BOOTSTRAP-01 repo gate resolved by human creation.
- AFFECTED_COMPONENTS: Independent app repo only; WORKSHOP records for governance.
- PROTECTED_COMPONENTS: D:\Store\AI; F:\VK_LIVE_LEGACY; F:\VK_MIGRATION_TEMP; F:\HOME_AI_Evidence_rollback_20261004; F:\AI_Models\MicroTransformer_v1; VK Core/personality/approved memory; TANGRA/unrelated.
- EXECUTION_CLASS: AUTONOMOUS_REPOSITORY_SAFE
- CODEX_ALLOWED: NO
- ACCEPTANCE_CRITERIA:
  1. Source committed in dedicated repo with blob hashes matched to isolated tested sources.
  2. Fully offline command registry/parser/executor and deny-first boundary; no unrestricted shell, deletion or network.
  3. SQLite persistence with provenance, identity, audit, candidate review and backup contract.
  4. 15 desktop navigation sections in source, no fictitious capabilities or runtime claims.
  5. Seven explicitly untrained native model specs, deterministic candidate trainer and synthetic test distinction.
  6. Tests pass in isolated harness; negative policy tests and ZIP integrity tested.
  7. Reviewer inspects actual commit/tests/limits; source checkpoint and rollback route captured.
- VALIDATION_METHOD: Re-run bundled tests in isolated Python 3.13 harness; check Git blob SHAs; GitHub commit diff; ZIP manifest.
- PRE_CHANGE_CHECKPOINT: `e07338589a77f8699ed04cf251b387767f8ddbaa` in implementation repo main.
- ROLLBACK_METHOD: Git revert implementation commit with reviewed change set; never reset unrelated work.
- EVIDENCE_PATHS: `evidence/VKAA-01-FOUNDATION-01/SCOUT.md`; `evidence/VKAA-01-FOUNDATION-01/WORKER.md`; `review/VKAA-01-FOUNDATION-01.md`; `checkpoints/VKAA-01-FOUNDATION-01.md`.
- SOURCE_COMMIT: 3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3.\n- ISOLATED_TESTS: 20/20 PASS; ZIP 27 files integrity PASS.\n- REVIEW: review/VKAA-01-FOUNDATION-01.md, SOURCE_FOUNDATION_PASS_WITH_LIMITATIONS.\n- CHECKPOINT: checkpoints/VKAA-01-FOUNDATION-01.md.\n- THIRD_PARTY_REVIEW: NOT VERIFIED.\n- WINDOWS_RUNTIME: NOT VERIFIED.
