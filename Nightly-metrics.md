# Nightly metrics

Latest night: 2026-10-15 at commit `d142575`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- `size_bytes.wasm`: 11,127,863 against a 14-night median of 10,223,923
- `speed.geometrix-dmg`: 40.9 against a 14-night median of 48.4
- `speed.ucity-dmg`: 99.2 against a 14-night median of 110.3

## Latest night

| Metric | Latest | 14-night median | 90-night median | 365-night median |
| --- | --- | --- | --- | --- |
| efficiency.fast_forward.buffers_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.fast_forward.frames_per_second | 62.8 | 62.8 | 62.8 | 62.8 |
| efficiency.fast_forward.wakeups_per_second | 344.4 | 344.6 | 344.6 | 344.6 |
| efficiency.paused.buffers_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.frames_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.wakeups_per_second | 0 | 0 | 0 | 0 |
| efficiency.playing.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.playing.frames_per_second | 6 | 6 | 6 | 6 |
| efficiency.playing.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.frames_per_second | 0.2 | 0.2 | 0.2 | 0.2 |
| efficiency.still_screen.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| instructions_per_emulated_second.geometrix-cgb | 246,802,866 | 243,833,277 | 243,833,277 | 243,833,277 |
| instructions_per_emulated_second.geometrix-dmg | 200,793,374 | 199,232,084 | 199,232,084 | 199,232,084 |
| instructions_per_emulated_second.tobudx-cgb | 212,848,095 | 210,571,238 | 210,571,238 | 210,571,238 |
| instructions_per_emulated_second.tobudx-dmg | 142,575,705 | 142,156,526 | 142,156,526 | 142,156,526 |
| instructions_per_emulated_second.ucity-cgb | 220,590,642 | 218,961,999 | 218,961,999 | 218,961,999 |
| instructions_per_emulated_second.ucity-dmg | 129,607,631 | 130,230,015 | 130,230,015 | 130,230,015 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 251 | 251 | 251 |
| shootout.rank | 1 | 2 | 2 | 2 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 42,303,376 | 40,315,852 | 40,315,852 | 40,315,852 |
| size_bytes.wasm | 11,127,863 | 10,223,923 | 10,223,923 | 10,223,923 |
| speed.geometrix-cgb | 49.7 | 53.75 | 53.75 | 53.75 |
| speed.geometrix-dmg | 40.9 | 48.4 | 48.4 | 48.4 |
| speed.tobudx-cgb | 62.2 | 69.1 | 69.1 | 69.1 |
| speed.tobudx-dmg | 73.3 | 81.4 | 81.4 | 81.4 |
| speed.ucity-cgb | 67.4 | 74.25 | 74.25 | 74.25 |
| speed.ucity-dmg | 99.2 | 110.3 | 110.3 | 110.3 |
| test_roms_passed | 6,793 | 6,649 | 6,649 | 6,649 |
| test_roms_total | 6,824 | 6,686 | 6,686 | 6,686 |
| advisories | success | | | |
| ci | success | | | |
| eager | success | | | |
| save_states | success | | | |
| unit_tests | success | | | |
| verify_boot | success | | | |

## Last 30 nights

| Date | Commit | Tests | Test ROMs passed | Shootout | Speed DMG | Speed CGB | Instructions/s DMG | Wake-ups/s | Wasm size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-15 | `d142575` | passed | 6,793 | 261 | 73.3 | 62.2 | 142,575,705 | 86.2 | 11,127,863 |
| 2026-10-14 | `abf2d5a` | passed | 6,777 | 251 | 88.4 | 75.5 | 142,216,433 | 86.2 | 10,252,521 |
| 2026-10-13 | `e3a5169` | passed | 6,520 |  | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
