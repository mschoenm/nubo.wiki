# Nightly metrics

Latest night: 2026-10-20 at commit `60bcea9`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

None against the 14-night medians.

## Latest night

| Metric | Latest | 14-night median | 90-night median | 365-night median |
| --- | --- | --- | --- | --- |
| efficiency.fast_forward.buffers_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.fast_forward.frames_per_second | 119.2 | 91.1 | 91.1 | 91.1 |
| efficiency.fast_forward.wakeups_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.paused.buffers_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.frames_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.wakeups_per_second | 0 | 0 | 0 | 0 |
| efficiency.playing.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.playing.frames_per_second | 7.6 | 6.8 | 6.8 | 6.8 |
| efficiency.playing.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.frames_per_second | 0.4 | 0.3 | 0.3 | 0.3 |
| efficiency.still_screen.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| instructions_per_emulated_second.geometrix-cgb | 173,099,828 | 208,498,320 | 208,498,320 | 208,498,320 |
| instructions_per_emulated_second.geometrix-dmg | 154,175,244 | 176,791,297 | 176,791,297 | 176,791,297 |
| instructions_per_emulated_second.tobudx-cgb | 138,117,462 | 174,510,940 | 174,510,940 | 174,510,940 |
| instructions_per_emulated_second.tobudx-dmg | 92,807,220 | 117,712,691 | 117,712,691 | 117,712,691 |
| instructions_per_emulated_second.ucity-cgb | 145,591,791 | 182,381,455 | 182,381,455 | 182,381,455 |
| instructions_per_emulated_second.ucity-dmg | 78,081,393 | 104,033,539 | 104,033,539 | 104,033,539 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 35,977,320 | 40,315,852 | 40,315,852 | 40,315,852 |
| size_bytes.wasm | 10,484,064 | 10,454,295 | 10,454,295 | 10,454,295 |
| speed.geometrix-cgb | 71.7 | 64 | 64 | 64 |
| speed.geometrix-dmg | 55.8 | 52.6 | 52.6 | 52.6 |
| speed.tobudx-cgb | 104 | 86.2 | 86.2 | 86.2 |
| speed.tobudx-dmg | 112.3 | 97.45 | 97.45 | 97.45 |
| speed.ucity-cgb | 118.8 | 96.15 | 96.15 | 96.15 |
| speed.ucity-dmg | 206.6 | 152.9 | 152.9 | 152.9 |
| test_roms_passed | 6,793 | 6,793 | 6,793 | 6,793 |
| test_roms_total | 6,824 | 6,824 | 6,824 | 6,824 |
| advisories | success | | | |
| ci | success | | | |
| eager | success | | | |
| flatpak | success | | | |
| libretro | success | | | |
| random_scenes | success | | | |
| save_states | success | | | |
| shootout_harness | success | | | |
| unit_tests | success | | | |
| verify_boot | success | | | |
| windows | success | | | |

## Last 30 nights

| Date | Commit | Tests | Test ROMs passed | Shootout | Speed DMG | Speed CGB | Instructions/s DMG | Wake-ups/s | Wasm size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-10-20 | `60bcea9` | passed | 6,793 | 261 | 112.3 | 104 | 92,807,220 | 86.2 | 10,484,064 |
| 2026-10-18 | `f7c8aab` | passed | 6,793 | 261 | 208 | 191.4 | 93,328,713 | 86.2 | 10,459,857 |
| 2026-10-17 | `81a8dea` | passed | 6,793 | 261 | 106.5 | 96.9 | 93,328,762 | 86.2 | 10,448,732 |
| 2026-10-16 | `2fc04d1` | passed | 6,793 | 261 | 146.7 | 131.6 | 92,977,465 | 86.2 | 11,327,144 |
| 2026-10-15 | `d142575` | passed | 6,793 | 261 | 73.3 | 62.2 | 142,575,705 | 86.2 | 11,127,863 |
| 2026-10-14 | `abf2d5a` | passed | 6,777 | 251 | 88.4 | 75.5 | 142,216,433 | 86.2 | 10,252,521 |
| 2026-10-13 | `e3a5169` | passed | 6,520 |  | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
