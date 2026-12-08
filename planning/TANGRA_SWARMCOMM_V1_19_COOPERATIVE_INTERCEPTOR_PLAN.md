# TANGRA SwarmComm V1.19 — Cooperative Interceptor Swarm Plan

## Status
PLANNED — implementation not started.

V1.18 remains the immediate protected software baseline. Its complete software candidate is recorded in the 2026-12-08 progress checkpoint; V1.18 Master↔Node physical communication and remaining hardware qualification are still NOT VERIFIED.

## Objective
Extend the universal SwarmComm Node/Master contract so TANGRA/Pi5 can later maintain command-aware virtual trajectories for multiple released interceptor Nodes and guide them as a moving formation/package toward a continuously predicted destination.

V1.19 prepares the ESP32 execution/telemetry/control-plane side. Mission intelligence, target prediction, virtual trajectory estimation, formation planning and high-level swarm guidance remain on TANGRA/Pi5.

## Operational model
- TANGRA is the carrier/reference system.
- Carrier working release altitude is expected to be >=120 m AGL; this is a design condition, not a hard-coded constant.
- Carrier cruise/release speed is expected around 55–70 km/h (15.3–19.4 m/s); actual release state must be supplied at runtime, not hard-coded.
- Nodes inherit an initial motion state from the moving carrier at release.
- Nodes are descending interceptors. Hover and altitude holding are not primary mission objectives.
- First physical swarm concept: GLIDER Nodes.
- QUAD Nodes are an alternate/later execution platform if glider controllability/formation accuracy is insufficient.
- The high-level swarm/navigation architecture must remain common across GLIDER and QUAD; actuator execution differs by airframe.

## Core concept
At release TANGRA/Pi5 initializes each Node from known/estimated release state. Thereafter it will maintain:
1. target predicted trajectory/state;
2. commanded/expected Node trajectory derived from release state, command history and Node dynamic model;
3. estimated Node trajectory corrected by available telemetry/measurements;
4. a virtual swarm state/centre and desired formation offsets.

TANGRA will compare expected and estimated movement and generate updated per-Node guidance toward the continuously updated predicted destination while keeping Nodes inside a permitted moving formation envelope.

This Pi5 estimator/guidance implementation is NOT part of the V1.19 ESP32 implementation campaign.

## Node V1.19 responsibilities
The ESP32-C3 Node remains an execution/sensing/safety endpoint. It must not become the mission planner.

V1.19 must inspect the exact V1.18 source first and add only the minimum missing contract/state required for:
- universal airframe/profile identification sufficient to distinguish GLIDER and QUAD execution semantics where required;
- receiving versioned per-Node guidance intent from Master/Pi5;
- preserving command identity, sequence/session semantics and timestamps/age needed to associate commands with later telemetry;
- reporting telemetry/state needed by a future Pi5 VirtualNodeStateEstimator;
- reporting measurement validity/availability/age rather than fabricating unavailable state;
- preserving local failsafe and safety behavior;
- preserving existing peer-state capability;
- preserving existing glider/single-motor/servo paths;
- preserving V1.18 motor abstraction and Quad-X capability;
- supporting optional GPS as a correction source, disabled/unavailable safely;
- reserving/supporting optional inter-Node ranging/UWB as a future correction source without making UWB a prerequisite for V1.19 operation.

Do not duplicate Pi5 trajectory estimation, target prediction or formation planning on the Node.

## Glider execution model
GLIDER is the first swarm test platform.
The glider is a descending interceptor, not an aircraft tasked with climbing or holding altitude.
Use the existing verified actuator architecture where possible. Guidance translation must respect the actual available glider control surfaces and motor configuration found in source.
Do not invent unavailable actuators.

## Quad execution model
QUAD is an alternate/later interceptor platform.
Its primary objective is controlled descending interception and formation tracking, not hover.
Preserve V1.18 Quad-X/motor abstraction.
Any additional local fast stabilization required for safe physical Quad execution must be identified from source/architecture evidence and kept local to the Node; do not move high-level swarm intelligence into the Node.
Do not claim physical Quad stabilization/flight validation without hardware evidence.

## Optional relative-ranging/UWB
UWB/inter-Node ranging is optional, analogous to optional GPS.
The first swarm experiment must be able to run without it.
If a clean generic ranging measurement interface can be added without speculative hardware coupling, expose a versioned optional measurement representation such as peer/range/age/quality/validity.
Do not bind V1.19 to a specific UWB chip/module unless separately selected and verified.
Do not claim range-only data provides full 3D relative position.

## Master V1.19 responsibilities
The Master is ESP32-S3 and remains the communications/control-plane bridge, not the swarm-navigation brain.

Inspect the exact V1.18 Master contract and make only changes required to:
- transport the V1.19 per-Node guidance contract between TANGRA/Pi5 and Nodes;
- transport Node telemetry/state/optional measurement data back toward Pi5;
- preserve addressing, identity, ACK, safety and control-plane semantics;
- preserve deterministic/bounded behavior;
- version the wire contract explicitly if layout changes.

Do not implement VirtualNodeStateEstimator, target Kalman, formation planner or mission logic in Master.

## Hardware profiles
Current intended hardware:
- Master: ESP32-S3 with external antenna.
- Nodes: ESP32-C3 SuperMini-compatible hardware, including variants with external antenna.

External-antenna Node variants must not create a separate application firmware branch unless source/hardware evidence proves a required RF-control difference.

Actual RF range is NOT VERIFIED and must not be inferred from antenna presence alone.

## Future TANGRA/Pi5 package — interface target only
V1.19 should expose what is necessary for a later Pi5 package containing, after active TANGRA repository inspection:
- ReleaseStateInitializer;
- per-Node command history;
- per-airframe dynamic model interface;
- VirtualNodeStateEstimator;
- commanded/expected trajectory;
- corrected estimated trajectory;
- VirtualSwarmState / virtual swarm centre;
- formation geometry/offsets/envelope;
- target predicted trajectory integration;
- per-Node guidance generation;
- authority gate using the existing TANGRA architecture where applicable.

Do not implement these Pi5 modules in WORKSHOP as part of this ESP32 campaign.

## Formation semantics
Formation means a moving 3D package/envelope, not stationary hover.
Candidate configurations include wedge/triangle, line, column and spread.
The formation controller belongs on Pi5. Nodes execute per-Node guidance and provide measurements/status.

## Protected behavior / compatibility
Before implementation:
1. inspect exact V1.18 Node and Master sources;
2. identify what is already implemented;
3. map exact wire structs and telemetry fields;
4. identify what V1.19 actually needs;
5. preserve validated Phase 2A peer-state behavior;
6. preserve V1.18 motor/GPS/safety behavior;
7. preserve rollback to the V1.18 candidate/checkpoint;
8. avoid broad refactors.

If a requested field/function already exists, reuse it instead of duplicating it.

## Validation
Software validation should include deterministic host/static tests where possible for:
- V1.19 wire-size/version agreement between Master and Node;
- backward/default-safe settings migration;
- GLIDER and QUAD profile selection;
- command sequence/session/time association;
- telemetry validity/age semantics;
- optional GPS absent/present semantics at software level;
- optional ranging absent semantics;
- failsafe/STOP/DISARM regression;
- peer-state regression;
- existing motor/servo regression;
- no unavailable measurement fabricated as valid.

Build exact Node and Master targets when toolchain is available.
Physical propulsion, GPS, UWB and RF-range validation remain separate hardware gates.

## Required output
Return:
- RESULT;
- exact inspected baseline;
- architecture/delta summary;
- files changed;
- wire/protocol changes and sizes;
- settings migration;
- tests and results;
- build results;
- compatibility statement;
- validation matrix: SOFTWARE VERIFIED / BOARD VERIFIED / HARDWARE VERIFIED / NOT VERIFIED;
- known limitations/blockers;
- rollback path;
- reviewed V1.19 source/archive and SHA-256 when campaign completion criteria are satisfied.

## Non-goals
- no Pi5/TANGRA production implementation in this campaign;
- no target-selection intelligence on ESP32;
- no formation planner on ESP32;
- no mandatory GPS;
- no mandatory UWB;
- no hover-centric design requirement;
- no separate firmware branches for glider/quad/external-antenna Node;
- no claim of physical flight or RF-range validation without evidence.
