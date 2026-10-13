# Nightly metrics

Latest night: 2026-10-13 at commit `faceaba`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

## Regressions

None against the 14-night medians.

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
| instructions_per_emulated_second.geometrix-cgb | 243,432,783 | 243,512,399 | 243,512,399 | 243,512,399 |
| instructions_per_emulated_second.geometrix-dmg | 198,892,923 | 198,967,724 | 198,967,724 | 198,967,724 |
| instructions_per_emulated_second.tobudx-cgb | 210,442,789 | 210,499,748 | 210,499,748 | 210,499,748 |
| instructions_per_emulated_second.tobudx-dmg | 142,044,954 | 142,096,619 | 142,096,619 | 142,096,619 |
| instructions_per_emulated_second.ucity-cgb | 218,762,199 | 218,826,838 | 218,826,838 | 218,826,838 |
| instructions_per_emulated_second.ucity-dmg | 130,143,084 | 130,192,544 | 130,192,544 | 130,192,544 |
| size_bytes.desktop | 40,025,712 | 40,016,264 | 40,016,264 | 40,016,264 |
| size_bytes.wasm | 10,199,849 | 10,195,325 | 10,195,325 | 10,195,325 |
| speed.geometrix-cgb | 49.6 | 48.9 | 48.9 | 48.9 |
| speed.geometrix-dmg | 43.3 | 44.8 | 44.8 | 44.8 |
| speed.tobudx-cgb | 62.9 | 62.7 | 62.7 | 62.7 |
| speed.tobudx-dmg | 74.6 | 74.4 | 74.4 | 74.4 |
| speed.ucity-cgb | 67.7 | 67.3 | 67.3 | 67.3 |
| speed.ucity-dmg | 100.7 | 99.3 | 99.3 | 99.3 |
| test_roms_passed | 6,526 | 6,520 | 6,520 | 6,520 |
| test_roms_total | 6,557 | 6,557 | 6,557 | 6,557 |
| advisories | success | | | |
| eager | success | | | |
| save_states | success | | | |
| unit_tests | success | | | |
| verify_boot | success | | | |

## Last 30 nights

| Date | Commit | Tests | Test ROMs passed | Speed DMG | Speed CGB | Instructions/s DMG | Wake-ups/s | Wasm size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-13 | `faceaba` | passed | 6,526 | 74.6 | 62.9 | 142,044,954 | 86.2 | 10,199,849 |
| 2026-10-13 | `e3a5169` | passed | 6,520 | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
