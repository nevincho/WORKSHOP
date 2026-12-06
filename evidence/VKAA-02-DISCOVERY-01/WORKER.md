# Worker evidence — VKAA-02-DISCOVERY-01

- Implementation repo: private `nevincho/VK_ADAPTIVE_ADMINISTRATOR`.
- Pre-change checkpoint: `3658b3dc3a128c6ef29788d1702a76ca1e5dd1d3`.
- Change commit: `5073b2ee4eaa30a59672f80cc3dcaa7d9fa2f040` (13 files), GitHub fetched and compared, blob SHAs matched local staged files before commit.
- Added `discovery.py`: local mounted volumes, optional psutil process names/PIDs, Windows uninstall registry read-only app listing (bounded 4k keys, max 500 records), NVIDIA GPU fixed-argument `nvidia-smi` query timeout 3 sec.
- Added APPS, DRIVES, PROCESSES, GPU command registry/dispatch, with explicit limited platform/capability states.
- PySide6 source: 15 navigation pages retained; session-only click-selected permitted read folder, command-filter UI; Files/Projects/Applications views show concrete contracts/host result or UNAVAILABLE. No mutation or external API.
- Optional dependency `psutil` in `[system]`; desktop remains optional `[desktop]`.
- Validation: 23/23 isolated Python 3.13/Linux unittest PASS in 0.274 seconds, compileall PASS, CLI APPS returns UNSUPPORTED_PLATFORM (as expected Linux), CLI GPU returns NOT_VERIFIED (no nvidia-smi in harness). No Windows registry/real NVIDIA physical test.
- ZIP source preview: 28 source files, 43,110 bytes, SHA-256 `fbfc2574ff7ecf15d6d209243c5f69cb4ca9fb8724ab29e9f0ab6846984afee6`, manifest matches all 28 files, ZIP integrity PASS, source_commit 5073b2ee4eaa30a59672f80cc3dcaa7d9fa2f040.
- Windows physical GUI and owner-machine software inventory: NOT VERIFIED.
