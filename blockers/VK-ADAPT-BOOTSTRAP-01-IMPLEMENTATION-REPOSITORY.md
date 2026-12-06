# BLOCKER — VK-ADAPT-BOOTSTRAP-01

- TASK_ID: VK-ADAPT-BOOTSTRAP-01
- PROJECT: VK_ADAPTIVE_ADMINISTRATOR
- BLOCKER_TYPE: ACCESS
- EXACT_BLOCKER: No dedicated implementation repository exists, and the available GitHub connector exposes no repository-creation operation. Campaign policy forbids placing application source in WORKSHOP and protects existing VK resources.
- EVIDENCE: GitHub search returned no VK_ADAPTIVE_ADMINISTRATOR repository/campaign; connector capability inventory contains repository read/search/write-to-existing-repo operations but no create-repository operation.
- ROOT_CAUSE: Required implementation authority boundary cannot be established with the currently available repository API.
- AFFECTED_DEPENDENCY_CHAIN: GEN-00; VK-01 through VK-14; release ZIP/tag/artifact production.
- SAFE_CURRENT_CHECKPOINT: WORKSHOP coordination state only; no application source changed.
- SMALLEST_REQUIRED_UNBLOCK_ACTION: Vlad creates an empty dedicated GitHub repository (recommended nevincho/VK_ADAPTIVE_ADMINISTRATOR) and grants the existing GitHub connection access.
- HUMAN_DECISION_REQUIRED: YES
- INDEPENDENT_WORK_ALLOWED: Coordination registration and repository-safe campaign documentation only. No application implementation may begin until the dedicated repository exists.
- NOT_VERIFIED_ITEMS: Windows runtime; physical GUI; local protected resources; release packaging on Windows.
