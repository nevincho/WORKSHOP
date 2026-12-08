# TANGRA-SWARMCOMM-V1-19-01 — Engineering Evidence (reimplementation)

DATE: 2026-12-08
STATUS: IMMUTABLE_CANDIDATE_PERSISTED_FOR_REVIEW

## Lineage
Previous V1.19 engineering claim is NOT VERIFIED and is not used as implementation provenance.
Authoritative implementation baseline:
- SwarmCommV1.18_COMPLETE_SOFTWARE_CANDIDATE.zip
- SHA-256 ac21cdc812b694283849a2097601e87f6b9e457c1a82bc96f0b4191580100761
Baseline hash was independently recalculated before implementation and matched exactly.
Plan: planning/TANGRA_SWARMCOMM_V1_19_COOPERATIVE_INTERCEPTOR_PLAN.md

## Immutable candidate
Artifact: SwarmCommV1.19_COOPERATIVE_INTERCEPTOR_CANDIDATE.zip
SHA-256: bfe11468703fe340ca5fe435582f07e4998947ddec5d70b527535d306159d969
Persistent Library path: /TANGRA/SwarmComm/V1.19/SwarmCommV1.19_COOPERATIVE_INTERCEPTOR_CANDIDATE.zip
Library file id: file_0000000013508210862277f6c8b82524
Library stable id: libfile_34517055d2f4819187638d7896b4ed8d

Exact V1.18 -> V1.19 diff:
- /TANGRA/SwarmComm/V1.19/TANGRA_SwarmComm_V1.18_to_V1.19.diff
- SHA-256 aa991eef44f41418a057fbe9055e48eec4bf7161b1630e5d3e660590a11b0e5c
- Library file id file_00000000d79c821080f3efc044723b6d

Deterministic results:
- /TANGRA/SwarmComm/V1.19/RESULTS.txt
- SHA-256 7bddd335dedba9d6188ffdfd1efa274f1a38112e0b3d2b119a1d7ca48f1d0cea
- Library file id file_00000000de9482108db115178d6d02ec
Test sources and run_validation.sh are inside the immutable candidate under tests/v119/.

## Implemented delta
- SwarmComm wire protocol 0x19.
- DroneCommand: explicit protocol/profile + cmd_id/session_id/guidance_seq/issued_at_ms.
- SensorTelemetry: protocol/profile, accepted-command correlation, Node-local command age, measurement validity and ages.
- Generic RangeMeasurement: peer identity + range_mm + age_ms + quality + valid; no XYZ/velocity inference and no UWB chipset dependency.
- settings schema v4; v3 migration preserves motor/settings fields and defaults only airframe_profile=GLIDER.
- GLIDER/QUAD airframe semantics remain separate from DIRECT/QUAD_X motor profile.
- GPS sentence freshness counter; GPS remains optional/default disabled. Removed unintended V1.18 repeated GPS parser re-init from battery update path because it prevented coherent freshness semantics.
- Master transports matching V1.19 command/telemetry/range contracts only.
- No Pi5 estimator, formation, target prediction, trajectory planner or mission intelligence added.

## Wire sizes
Actual Node and Master headers host-compiled with minimal Arduino dependency stubs:
- DroneCommand 32 bytes
- SensorTelemetry 84 bytes
- RangeMeasurement 20 bytes
- protocol value 0x19 (decimal 25)

## Validation
run_validation.sh: V119_VALIDATION_PASS
- CONTRACT_V119_PASS
- REGRESSION_V119_PASS
- wire layout compile PASS
- settings migration fixture PASS
- GPS_NMEA_PASS
- MIXER_MATRIX_PASS
- actual Node header sizes PASS
- actual Master header sizes PASS
- inherited peer_logic PASS
Protected peer_state.cpp/.h, servo_controller.cpp/.h, motor_mixer.cpp/.h are byte-identical to V1.18 baseline.

ESP32-C3 target compilation: NOT VERIFIED — toolchain unavailable.
ESP32-S3 target compilation: NOT VERIFIED — toolchain unavailable.
Physical communication/propulsion/GPS/ranging/RF/flight: NOT VERIFIED.

## Rollback
Restore exact V1.18 archive SHA ac21cdc812b694283849a2097601e87f6b9e457c1a82bc96f0b4191580100761.

## Gate
Engineering PASS is limited to persisted deterministic host/source validation. Campaign is not COMPLETE until independent Reviewer inspects the immutable artifact/diff/test evidence and records PASS.
