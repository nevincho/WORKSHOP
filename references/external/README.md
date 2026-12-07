# External swarm-control reference sources

These files are external upstream reference material for the TANGRA SwarmComm V1.18 / later Pi5 swarm-control engineering campaign. They are NOT TANGRA production code and are NOT validated for TANGRA.

## Sources

### Maaz-qureshi98/Swarm-Autobots
Upstream: https://github.com/Maaz-qureshi98/Swarm-Autobots
Captured files:
- sim/core.py (upstream blob bb3694a9529fce65126685a6a4ad462870446752)
- firmware/swarm_agent/SwarmAgent.h (upstream blob a03545a4b0e7104538f13212cdb1ca173c509f23)
Purpose: ESP-NOW swarm agent, heartbeat/leader/formation/prediction reference.
License: preserved in LICENSE.upstream.

### shushuai3/multi-robot-localization
Upstream: https://github.com/shushuai3/multi-robot-localization
Captured files:
- relativeEKF.py (upstream blob ee3a13b1a4201d2dab199f3c2c8dc91e143e0056)
- main_simulation.py (upstream blob b520d0ddea3ff1bce812db1ea6bdbe15d0edb018)
- realWorld.py (upstream blob 8fc4b581866305126fe8d1278aabd6c84e495dc5)
Purpose: range-based relative localization / EKF reference.
License: preserved in LICENSE.upstream.

### ctu-mrs/difec-ron
Upstream: https://github.com/ctu-mrs/difec-ron
Captured files:
- src/formation_control.cpp (upstream blob f149c6d5720657e3be15c90c297440860777d3b7)
- src/formation_error_calculator.cpp (upstream blob b58679286bfcbb60d898b6edf9c6031bbff338f0)
Purpose: distributed UAV formation-control reference using relative pose/noise.
License: GPL-3.0; preserved in LICENSE.upstream. Treat as reference unless license implications are explicitly reviewed.

## Engineering rule

Before reusing any implementation, Workshop must perform a reuse assessment covering architecture fit, dependencies, coordinate/state assumptions, validation evidence, and license compatibility. Do not replace the existing TANGRA target CA Kalman or validated production components merely because similar functionality exists here.
