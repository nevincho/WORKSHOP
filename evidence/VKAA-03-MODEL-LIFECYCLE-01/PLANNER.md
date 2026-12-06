# Planner — VKAA-03-MODEL-LIFECYCLE-01

1. Add SQLite v2 migration with dataset_versions only; preserve v1 rows and repeatability.
2. Strict string reviewed labels; distinguish owner-reviewed from synthetic fixtures.
3. Build versioned JSONL dataset and model candidate from reviewed records on explicit `LEARN TRAIN VK-Mxx` invocation; capped at 300 records/120 epochs.
4. Use existing small native neural fit/predict only, immutable candidate JSON and SHA check; no pickle loading or external network.
5. Add `LEARN REVIEW`, `LEARN DATASET`, `LEARN TRAIN` and `MODEL LIST/INFO/PREDICT` contracts.
6. UI Learning/Models shows candidate state, explicit commands and no production inference authority.
7. Validate with synthetic fixtures as synthetic-only, v1 SQLite migration, path integrity, policy denial. Review actual commit and checkpoint.
