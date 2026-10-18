# Nightly metrics

Latest night: 2026-10-18 at commit `f7c8aab`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

None against the 14-night medians.

## Latest night

| Metric | Latest | 14-night median | 90-night median | 365-night median |
| --- | --- | --- | --- | --- |
| efficiency.fast_forward.buffers_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.fast_forward.frames_per_second | 119.4 | 62.8 | 62.8 | 62.8 |
| efficiency.fast_forward.wakeups_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.paused.buffers_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.frames_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.wakeups_per_second | 0 | 0 | 0 | 0 |
| efficiency.playing.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.playing.frames_per_second | 7.6 | 6 | 6 | 6 |
| efficiency.playing.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.frames_per_second | 0.4 | 0.2 | 0.2 | 0.2 |
| efficiency.still_screen.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| instructions_per_emulated_second.geometrix-cgb | 173,484,207 | 243,512,399 | 243,512,399 | 243,512,399 |
| instructions_per_emulated_second.geometrix-dmg | 154,614,818 | 198,967,724 | 198,967,724 | 198,967,724 |
| instructions_per_emulated_second.tobudx-cgb | 138,522,086 | 210,499,748 | 210,499,748 | 210,499,748 |
| instructions_per_emulated_second.tobudx-dmg | 93,328,713 | 142,096,619 | 142,096,619 | 142,096,619 |
| instructions_per_emulated_second.ucity-cgb | 145,936,033 | 218,826,838 | 218,826,838 | 218,826,838 |
| instructions_per_emulated_second.ucity-dmg | 78,459,424 | 129,607,631 | 129,607,631 | 129,607,631 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 35,941,656 | 40,615,440 | 40,615,440 | 40,615,440 |
| size_bytes.wasm | 10,459,857 | 10,448,732 | 10,448,732 | 10,448,732 |
| speed.geometrix-cgb | 140.9 | 58.6 | 58.6 | 58.6 |
| speed.geometrix-dmg | 108.5 | 52 | 52 | 52 |
| speed.tobudx-cgb | 191.4 | 75.5 | 75.5 | 75.5 |
| speed.tobudx-dmg | 208 | 88.4 | 88.4 | 88.4 |
| speed.ucity-cgb | 218.8 | 81.2 | 81.2 | 81.2 |
| speed.ucity-dmg | 361 | 121.3 | 121.3 | 121.3 |
| test_roms_passed | 6,793 | 6,793 | 6,793 | 6,793 |
| test_roms_total | 6,824 | 6,824 | 6,824 | 6,824 |
| advisories | success | | | |
| ci | success | | | |
| eager | success | | | |
| random_scenes | success | | | |
| save_states | success | | | |
| unit_tests | success | | | |
| verify_boot | success | | | |

## Last 30 nights

| Date | Commit | Tests | Test ROMs passed | Shootout | Speed DMG | Speed CGB | Instructions/s DMG | Wake-ups/s | Wasm size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-18 | `f7c8aab` | passed | 6,793 | 261 | 208 | 191.4 | 93,328,713 | 86.2 | 10,459,857 |
| 2026-10-17 | `81a8dea` | passed | 6,793 | 261 | 106.5 | 96.9 | 93,328,762 | 86.2 | 10,448,732 |
| 2026-10-16 | `2fc04d1` | passed | 6,793 | 261 | 146.7 | 131.6 | 92,977,465 | 86.2 | 11,327,144 |
| 2026-10-15 | `d142575` | passed | 6,793 | 261 | 73.3 | 62.2 | 142,575,705 | 86.2 | 11,127,863 |
| 2026-10-14 | `abf2d5a` | passed | 6,777 | 251 | 88.4 | 75.5 | 142,216,433 | 86.2 | 10,252,521 |
| 2026-10-13 | `e3a5169` | passed | 6,520 |  | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
