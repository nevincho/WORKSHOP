# TANGRA SwarmComm V1.18 — Progress Checkpoint — 2026-12-08

## Status

Current state: **V1.18 software-complete candidate; hardware validation in progress.**

Candidate reported:
- Archive: `SwarmCommV1.18_COMPLETE_SOFTWARE_CANDIDATE.zip`
- SHA-256: `ac21cdc812b694283849a2097601e87f6b9e457c1a82bc96f0b4191580100761`

## Software candidate

Reported complete Node software scope includes:
- protected Phase 2A peer-state baseline;
- universal motor output configuration;
- BRUSHLESS_ESC and BRUSHED;
- 1–4 motor outputs;
- DIRECT profile;
- Quad-X mixer;
- explicit yaw command transport;
- GPS NMEA acquisition/parser and telemetry;
- ARM/DISARM/STOP, fresh-command interlock and failsafe;
- V1.18 metadata/history.

Protocol change:
- V1.17 DroneCommand: 21 bytes.
- V1.18 DroneCommand: 22 bytes due to explicit int8_t yaw.
- V1.17 SensorTelemetry: 51 bytes.
- V1.18 SensorTelemetry: 61 bytes.
- V1.18 Master and V1.18 Nodes therefore form a paired wire-protocol set.

## Physical test completed today

One ESP32-C3 SuperMini Node was flashed with V1.18.

Observed serial boot:

```
TANGRA DRONE FIRMWARE v1.18
Hardware: ESP32-C3 SuperMini
[NVS] NOT_AVAILABLE; defaults active
[CONSOLE] Ready; use help
MAC Address: 0C:4E:A0:4D:AC:78
[ID] Initialized. Status: Waiting for Swarm assignment via ESP-NOW.
[HELLO] Sent to Master
[Actuator] Servo L=3 R=4 motor_type=BRUSHLESS_ESC motor_count=1 profile=DIRECT enabled=false
[Sensor] INIT
[I2C] Scanner started SDA=6 SCL=7
[I2C] No devices found
[MPU6050] NOT_PRESENT at 0x68
[BARO] NOT_PRESENT at 0x76
[SYSTEM] Setup Complete. Entering Loop.
```

Assessment:
- V1.18 Node flash/boot: **PASS**.
- No crash/reset loop observed in supplied boot log.
- Default motor state is safe: single BRUSHLESS_ESC, DIRECT, output disabled.
- No I2C sensors were attached/present in this test.
- NVS persistence is **NOT VERIFIED**; defaults on this newly flashed board are not evidence of a defect.

## Master state / current blocker

User reports the physical Master currently running is **V1.16**.

Because V1.18 intentionally changes the command wire contract, communication between the newly flashed V1.18 Node and the current V1.16 Master is not expected to be a valid compatibility test.

Master V1.18 must be compiled/verified and later flashed as part of the paired V1.18 protocol migration. Do not treat current lack of Node↔Master communication as a Node failure.

## Next session

1. Build/verify the exact complete V1.18 Node and paired V1.18 Master sources.
2. Preserve rollback copies/checkpoints before changing the working Master.
3. Flash the V1.18 Master in a controlled step.
4. Test V1.18 Master ↔ the already-flashed V1.18 Node with motors disconnected.
5. If communication is correct, proceed with remaining Nodes and board-level regression.
6. Physical motor/ESC/brushed-driver/GPS validation remains deferred until hardware is available.

## Explicit non-claims

- Full ESP32-C3 candidate build qualification: NOT VERIFIED from the earlier execution environment.
- V1.18 Master physical flash/boot: NOT VERIFIED.
- V1.18 Master↔Node communication: NOT VERIFIED.
- NVS persistence: NOT VERIFIED.
- Physical propulsion and GPS: NOT VERIFIED.
