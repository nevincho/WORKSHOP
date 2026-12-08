# TANGRA-SWARMCOMM-V1-19-01 — Engineering Evidence

DATE: 2026-12-08
STATUS: ENGINEERING_CANDIDATE_READY_FOR_INDEPENDENT_REVIEW

## Baseline
Exact source input: SwarmCommV1.18_COMPLETE_SOFTWARE_CANDIDATE.zip
SHA-256: ac21cdc812b694283849a2097601e87f6b9e457c1a82bc96f0b4191580100761
Repository progress authority: planning/TANGRA_SWARMCOMM_V1_18_PROGRESS_2026-12-08.md.
V1.18 Node flash/boot is recorded PASS on one ESP32-C3; V1.18 Master physical flash/boot and V1.18 Master<->Node communication remain NOT VERIFIED.

## Architecture delta
- Wire protocol explicitly versioned V1.19.
- Existing actuator intent reused; no parallel guidance actuator subsystem.
- Added guidance sequence and issue-time metadata while preserving cmd_id/session_id.
- Node command age uses local receive time; no unsynchronized clock subtraction.
- Added GLIDER/QUAD airframe profile semantics; GLIDER is migration/default.
- Added telemetry echo/correlation metadata and explicit validity/age semantics.
- GPS remains optional and default-safe.
- Added generic optional range-only measurement representation; no UWB chipset dependency and no fabricated relative XYZ.
- No Pi5 VirtualNodeStateEstimator, target prediction, formation planner, mission logic, PID/navigation or hover objective added.
- V1.18 peer-state files, motor mixer and GPS parser remain protected.

## Settings
Schema v3 -> v4. New airframe_profile field only. Migration branches by schemaVersion and copies all v3 fields; migrated/default airframe is GLIDER. Motor profile remains independent to avoid migration-side actuator changes.

## Validation
Deterministic source/host validation covers:
- Master/Node wire struct equality and exact packed sizes;
- V1.19 protocol version;
- v3->v4 settings migration/default GLIDER;
- GLIDER/QUAD profile parsing/validation;
- guidance sequence/session/cmd/time association;
- local command-age semantics;
- telemetry validity/age semantics;
- GPS absent/present semantics;
- range absent/valid semantics and range-only representation;
- STOP/DISARM/failsafe static regression;
- Phase 2A peer-state regression;
- existing servo/motor/mixer/GPS source protection;
- no unavailable measurement marked valid.

Target ESP32 build status: NOT VERIFIED if Arduino/PlatformIO toolchain unavailable in engineering environment.
Physical propulsion/GPS/UWB/RF validation: NOT VERIFIED.

## Known limitation
V1.18/V1.19 QUAD actuator distribution does not establish a local fast stabilization loop. Safe physical Quad flight therefore remains NOT VERIFIED and requires a separate architecture/hardware qualification gate. This does not block GLIDER-first V1.19 contract engineering.

## Rollback
Restore exact V1.18 archive SHA above. No board, runtime, production Pi5 or promoted source was mutated.

## Review requirement
Independent Reviewer must inspect actual candidate diff/tests/protected hashes before PASS. Engineering self-validation is not independent review.
