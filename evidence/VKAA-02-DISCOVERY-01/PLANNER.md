# Planner — VKAA-02-DISCOVERY-01

1. Keep host probes separate from file-read roots; read OS registry/proc/drive APIs only, no mutation.
2. New discovery adapter: drives bounded; processes optional psutil; Windows apps via winreg read-only; GPU via hard-coded `nvidia-smi` args with timeout, no shell.
3. Register APPS/PROCESSES/DRIVES/GPU family with explicit platform status and capability.
4. Add GUI session-only, click-selected read scope. Reject protected roots and never persist broad permissions.
5. Add UI registry search and wire Files/Projects/Applications to actual backend; no fabricated data.
6. Add platform-neutral tests, check fallback and denial; review actual source commit and checkpoint.
7. Do not declare Windows integration PASS; only source tests eligible.
