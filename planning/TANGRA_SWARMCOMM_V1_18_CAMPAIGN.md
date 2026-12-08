# TANGRA SwarmComm V1.18 — Consolidated Campaign Brief

## Status

PHASE 2A NODE BASELINE — PHYSICALLY VALIDATED AND PROMOTED (2026-12-08).

Phase 2A is closed for the ESP32-C3 Node peer-state/control-plane scope. This does NOT mark the complete V1.18 campaign finished; Pi5 coordination integration and later hardware gates remain open.

Promoted Arduino-ready artifact:
- SwarmCommV1.18_Phase2A_ARDUINO_READY.zip
- SHA-256: e8a05a05d5e5656a9fd200fe3ef264c3969897dd9fbd4b20dbb6190f124fac2f

Physical Phase 2A evidence:
- three ESP32-C3 Nodes operated simultaneously with distinct identities;
- Node-to-Node peer-state discovery and two-peer visibility observed;
- FRESH -> STALE -> LOST -> REJOIN transitions observed;
- reboot detection/rejoin observed;
- no identity conflict observed in the test;
- Pi5 -> Master -> individually addressed N1/N2/N3 neutral commands confirmed by ACK while peer-state traffic was active;
- observed ACK latencies were 1065 ms, 1362 ms, and 1184 ms for three samples only; no broader latency/performance claim is made.

Phase 2A Node firmware is now a protected baseline. Do not modify it without a verified integration defect or separately approved later hardware phase.

## Objective

Produce one consolidated SwarmComm V1.18 source archive from the supplied current V1.17 baseline. V1.18 remains one universal Node firmware. Hardware behavior is selected in settings before flashing; do not create separate glider, quad, brushed, brushless, GPS, or swarm firmware branches/variants.

The campaign should be executed as one coherent Workshop production effort with internal decomposition/review handled by WORKSHOP, and one final reviewed V1.18 deliverable returned for bench validation.

## Authoritative baseline

Before implementation, inspect the exact V1.17 archive supplied for the campaign. The archive, current target repository/runtime evidence, and WORKSHOP policies override this planning note if they conflict.

Do not infer missing implementation details from this document.

## Protected behavior

Preserve validated V1.17 behavior and compatibility unless repository/source evidence proves a change is required:

- existing ESP-NOW Node/Master transport;
- existing Node identity/addressing;
- command/ACK/telemetry semantics;
- failsafe behavior;
- existing servo support;
- existing single brushless ESC/motor capability;
- existing IMU and barometer capability;
- existing settings/configuration mechanism.

Master firmware is protected: NO CHANGE by default. If V1.18 cannot satisfy the objective without a Master protocol/firmware change, STOP and report the exact evidence/blocker instead of changing Master autonomously.

## Universal compile-time hardware configuration

One V1.18 source tree must support hardware profiles selected in settings before flashing.

Capabilities to support/configure include, subject to source inspection:

- servos enabled/disabled and supported count;
- IMU enabled/disabled;
- barometer enabled/disabled;
- GPS enabled/disabled;
- camera capability optional/disabled unless explicitly configured;
- motor type;
- motor count;
- swarm peer/group capability enabled/disabled.

Do not create separate firmware projects for different airframes.

## Motor subsystem

Preserve the existing single brushless ESC path.

Generalize motor output behind a common motor abstraction:

1. BRUSHLESS_ESC
   - configurable 1–4 ESC/motor outputs;
2. BRUSHED
   - configurable 1–4 PWM motor-driver outputs.

The Quad-X mixer must operate above the motor-output abstraction and must not depend on brushed vs brushless technology.

Disabled/unconfigured motor outputs must remain inactive and safe.

Brushed motors are driven through an external suitable motor-driver/MOSFET power stage; ESP32 GPIO must not be treated as a motor power source.

### Quad capability

Add configurable Quad-X mixing for four-motor configurations. Preserve compatibility with single-motor/glider configurations.

Exact yaw/control-field mapping must be derived from the inspected V1.17 command contract; do not assume an existing field means yaw without evidence.

## GPS

V1.17 is expected to contain an optional GPS setting/capability, but implementation completeness must be inspected.

Reuse existing GPS implementation if present. Complete only verified missing functionality; do not duplicate it.

Physical GPS integration/bench validation is NOT VERIFIED and is not a prerequisite for producing V1.18. It remains a later hardware gate.

## Node-to-Node swarm peer layer

Add direct Node peer/group communication using the existing ESP-NOW architecture where technically compatible.

The goal is bounded distributed swarm state, not replacement of TANGRA/Pi5 mission intelligence.

Each Node should be able to participate in group membership/state exchange, including:

- peer discovery/known-member tracking;
- heartbeat/state beacon;
- last-seen/age tracking;
- lost-node detection;
- rejoin detection;
- local peer table;
- health/status exchange;
- bounded safe group behavior when appropriate.

Define a compact versioned NODE_STATE_BEACON or equivalent contract based on available state. Candidate fields include:

- swarm_id;
- node_id;
- timestamp/sequence;
- estimated position when available;
- velocity when available;
- heading/attitude information when available;
- altitude/barometric state when available;
- health;
- uncertainty/validity flags.

Do not fabricate unavailable position/state measurements. State validity and uncertainty must distinguish measured, estimated, stale, and unavailable data.

### Authority boundary

ESP32 Nodes may perform bounded peer/group functions such as membership, heartbeat, peer-state exchange, loss/rejoin detection, local safety, and explicitly authorized formation-support behavior.

They must not independently invent missions, targets, or replace Pi5/TANGRA high-level target/mission intelligence.

## Relationship to Pi5 work

Pi5 VirtualNodeStateEstimator, release-state initialization, sensor correction, SwarmControlEpoch, and per-Node guidance/controller are a separate later integration/software package.

SwarmComm V1.18 should expose clean telemetry/state interfaces that can support that future Pi5 layer without requiring the Node firmware to duplicate Pi5 intelligence.

Codex is reserved for later Raspberry Pi integration. Do not spend Codex on this V1.18 firmware campaign unless separately authorized.

## Initial bench acceptance target

The first physical acceptance run may use three bare ESP32-C3 Node boards plus the existing Master path.

No motors, ESCs, servos, GPS, IMU, or barometer are required for this first board-only swarm test unless the inspected implementation requires a specific sensor to boot, which should be treated as a defect/constraint to report.

Board-only test should verify, where supported by the implemented contract:

- all three Nodes boot with distinct identity;
- existing Master communication remains functional;
- individually addressed commands still work;
- ACK/telemetry regression check;
- Node-to-Node peer discovery/group membership;
- heartbeat/state-beacon exchange;
- peer-table freshness;
- deliberate disappearance of one Node is detected;
- returning Node is detected/rejoined;
- no duplicate IDs or obvious command reordering/regression;
- disabled hardware capabilities do not cause unsafe outputs or prevent board-only operation.

Physical timing/atomic simultaneous actuation is not claimed by this test.

## Existing hardware evidence / later gates

User-reported prior bench evidence:
- single ESC + brushless motor tested individually;
- servos tested individually;
- IMU/gyro tested individually;
- barometer tested individually.

These prior tests do not by themselves validate the combined V1.18 configuration.

Later hardware gates:
- combined sensor/servo/ESC V1.18 bench;
- GPS wiring + acquisition + telemetry/state integration;
- four-output brushless ESC/Quad-X bench when four ESCs are available;
- brushed motor-driver bench when suitable external driver hardware is available.

Do not mark these hardware modes physically verified from software tests alone.

## Required Workshop process

Control Room should receive this as one campaign objective. WORKSHOP may internally decompose implementation, tests, evidence, Worker/Reviewer activity, and checkpoints according to repository policy.

Before changing code:
1. inspect exact supplied V1.17;
2. verify each requested capability is still required and not already implemented;
3. map affected files/interfaces;
4. identify GPIO/PWM/resource conflicts;
5. identify compatibility risks;
6. checkpoint the baseline.

Prefer the smallest compatible extension over redesign/refactor.

## Final deliverable

Return one reviewed V1.18 package/archive suitable for user bench flashing, plus:

- change summary;
- exact settings/profile instructions;
- protocol changes, if any;
- files changed;
- tests executed and results;
- independent review result;
- compatibility statement;
- hardware validation matrix separating SOFTWARE VERIFIED / BOARD-ONLY VERIFIED / HARDWARE VERIFIED / NOT VERIFIED;
- known blockers/limitations;
- rollback path to supplied V1.17.

Do not claim V1.18 COMPLETE until WORKSHOP review/checkpoint requirements are satisfied.

## Explicit non-goals

- no separate firmware branches by airframe;
- no redesign of validated Master transport;
- no Pi5 production integration in this campaign;
- no autonomous mission/target intelligence on ESP32 Nodes;
- no claim that GPS, four-ESC Quad-X, or brushed-motor hardware is physically validated until corresponding hardware tests exist;
- no broad TANGRA master-settings refactor.


## Architectural candidate — hierarchical swarm leader topology

Workshop must evaluate this candidate against the current direct-per-Node topology before implementation. It is NOT pre-approved as the final architecture.

Original TANGRA swarm concept:
- Pi5/TANGRA -> existing Master -> one active SWARM LEADER.
- The Leader receives the swarm-level command/epoch and coordinates the remaining Nodes as FOLLOWERS.
- Followers receive their local/relative formation commands from the Leader.
- Prefer one universal SwarmComm V1.18 firmware with a settings-selected role (LEADER/FOLLOWER, and optionally later AUTO) rather than separate firmware branches.
- Preserve the ability of every Node to communicate with the Master where technically feasible, so Leader loss does not permanently remove the surviving Nodes from the TANGRA command path.
- Evaluate heartbeat, peer table, leader-loss detection, bounded leader election/re-election, follower rejoin, and safe behavior during command-path interruption.
- Evaluate whether one swarm epoch delivered to the Leader and locally distributed to followers can reduce inter-node command skew compared with three sequential Pi/Master deliveries. Do not claim atomic/simultaneous application unless measured/protocol-supported.
- Mission, target selection, interception intelligence, and high-level authority remain on Pi5/TANGRA. ESP32 Leader coordination must remain bounded swarm execution/coordination, not autonomous mission intelligence.
- Assess compatibility with VirtualNodeStateEstimator, VML state/uncertainty concepts, external Swarm-Autobots references, range/RSSI/FTM observations, and later formation/interception control.
- Compare this topology explicitly against direct Pi/Master -> N1/N2/N3 addressing for latency, synchronization, failure modes, complexity, recovery, telemetry/ACK semantics, and preservation of existing validated V1.17 behavior.
- Prefer the smallest architecture that satisfies the measured requirements.

### Additional evidence expected before final selection

The user may provide older minimal Leader/Node firmware representing the original concept. Workshop must inspect those archives as historical implementation evidence and extract reusable protocol/role ideas where compatible; do not assume they are production-ready or authoritative over current V1.17.

### Synthesis requirement

Before implementing the swarm-control architecture, Workshop must synthesize the supplied V1.17 source, VML archive, any historical Leader/Node archives, and the external reference sources under references/external/. The goal is not to combine everything. Select only the smallest compatible mechanisms that fit TANGRA's existing workflow, interfaces, safety boundaries, and validation strategy. Avoid duplicate subsystems and unnecessary rewrites.


## Phase 2B integration direction

Next work moves to Pi5/TANGRA mission/guidance/swarm coordination. Preserve the promoted Phase 2A Node baseline.

Required authority model for the future coordination path:
- DISABLED/SAFE: planning/observation may continue, but no Node execution command is released;
- MANUAL_APPROVAL: TANGRA produces the complete plan, but execution remains pending until operator approval;
- AUTO: the same planning path may release execution without per-plan operator approval when its configured safety/mission conditions are satisfied.

Use one planning pipeline with an authority gate; do not implement separate MANUAL and AUTO planning algorithms.

Target architecture:
Target state -> existing mission/guidance -> swarm coordinator -> authority gate -> existing Master/control plane -> individual Nodes.

Before implementation, inspect and reuse the existing Pi5 mission/guidance infrastructure. Do not duplicate existing passive guidance/command contracts. Exact production integration state remains NOT VERIFIED until active Pi5 source/runtime inspection is completed.

The existing physical chain enable/disable switch must be integrated during the appropriate Pi5/TANGRA integration phase, after its exact current implementation is verified.