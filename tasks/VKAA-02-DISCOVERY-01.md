# VKAA-02-DISCOVERY-01 — Local discovery and explicit GUI read-root

- TASK_ID: VKAA-02-DISCOVERY-01
- PROJECT: VK_ADAPTIVE_ADMINISTRATOR
- PRIORITY: HIGH
- STATUS: COMPLETE_REPOSITORY_SOURCE
- OBJECTIVE: Implement bounded offline read-only host/drive/process/application/GPU observation and user-controlled GUI folder selection for file/project discovery, without claiming owner-host execution.
- SOURCE_PLAN_OR_REQUEST: Vlad's 2026-12-06 VK ADAPTIVE ADMINISTRATOR campaign.
- CURRENT_STATE: VERIFIED source checkpoint `3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3` in private repository. Foundation tested 20/20 in isolated Python 3.13; physical Windows remains NOT VERIFIED.
- PREREQUISITES: VKAA-01 foundation source checkpoint and model/policy denial boundary.
- DEPENDENCIES: VKAA-01-FOUNDATION-01.
- AFFECTED_COMPONENTS: `vk_adaptive/tools.py`, new `discovery.py`, `engine.py`, `registry.py`, `desktop.py`, tests/docs only in independent repo.
- PROTECTED_COMPONENTS: all existing VK roots, approved memory/personality, TANGRA; no Windows-local authority, no external API, no mutation.
- EXECUTION_CLASS: AUTONOMOUS_REPOSITORY_SAFE
- CODEX_ALLOWED: NO
- ACCEPTANCE_CRITERIA:
  1. Host probes return observation, source, explicit availability/uncertainty and bounded data.
  2. Windows installed-app inventory registry read-only with limits and access-denied handling; non-Windows explicitly unsupported.
  3. GPU optional discovery via fixed vendor command only, no arbitrary shell or network.
  4. Desktop offers human-chosen read-only folder, validates against policy, and exposes file/project discovery without implicit broad access.
  5. Commands UI filters registry; all 15 pages remain; unavailable functions explicitly marked.
  6. Isolated tests and negative safety tests pass; separate reviewer-role inspection and checkpoint.
- VALIDATION_METHOD: isolated unittest/compileall, optional GUI import only; static code inspection, GitHub blob verification.
- PRE_CHANGE_CHECKPOINT: `3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3`.
- ROLLBACK_METHOD: git revert new source commit(s), no force push.
- EVIDENCE_PATHS: evidence/VKAA-02-DISCOVERY-01/SCOUT.md; evidence/VKAA-02-DISCOVERY-01/WORKER.md; review/VKAA-02-DISCOVERY-01.md; checkpoints/VKAA-02-DISCOVERY-01.md.

- SOURCE_COMMIT: 5073b2ee4eaa30a59672f80cc3dcaa7d9fa2f040
- TESTS: 23/23 isolated PASS; ZIP integrity 28/28 verified.
- REVIEW: review/VKAA-02-DISCOVERY-01.md (source-only PASS).
- CHECKPOINT: checkpoints/VKAA-02-DISCOVERY-01.md.
- WINDOWS_RUNTIME: NOT VERIFIED.
