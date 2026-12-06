# Scout — VKAA-02-DISCOVERY-01

- Source authority: private nevincho/VK_ADAPTIVE_ADMINISTRATOR main at 3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3.
- Existing API: PolicyEngine explicit root checking; Engine registry/dispatch; tools.system_snapshot uses local host metadata but no full Windows application/process/drive inventory; PySide6 pages currently lack direct folder grant.
- Root issue: missing read-only inventory and UI-approved file-root entry point. This is implementation completeness, not Windows runtime failure.
- Allowed change: new bounded read-only adapters; UI grant session-only root.
- Forbidden: arbitrary subprocess/Powershell, network transmission, changes to legacy VK or protected user files.
- Validation environment: isolated Linux Python 3.13.5; Windows registry branch/physical PySide6 NOT VERIFIED.
- Verdict: READY_FOR_PLANNER.
