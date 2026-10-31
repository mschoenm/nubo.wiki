# Nightly metrics

Latest night: 2026-10-31 at commit `8056d3d`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- `speed.tobudx-dmg`: 98.5 against a 14-night median of 110.85

## Latest night

| Metric | Latest | 14-night median | 90-night median | 365-night median |
| --- | --- | --- | --- | --- |
| efficiency.fast_forward.buffers_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.fast_forward.frames_per_second | 119.2 | 119.2 | 119.2 | 119.2 |
| efficiency.fast_forward.wakeups_per_second | 344.6 | 344.6 | 344.6 | 344.6 |
| efficiency.paused.buffers_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.frames_per_second | 0 | 0 | 0 | 0 |
| efficiency.paused.wakeups_per_second | 0 | 0 | 0 | 0 |
| efficiency.playing.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.playing.frames_per_second | 7.6 | 7.6 | 7.6 | 7.6 |
| efficiency.playing.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.buffers_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| efficiency.still_screen.frames_per_second | 0.4 | 0.4 | 0.4 | 0.4 |
| efficiency.still_screen.wakeups_per_second | 86.2 | 86.2 | 86.2 | 86.2 |
| instructions_per_emulated_second.geometrix-cgb | 172,384,555 | 173,086,479 | 173,099,690 | 173,099,690 |
| instructions_per_emulated_second.geometrix-dmg | 154,098,096 | 154,161,885 | 154,175,232 | 154,175,232 |
| instructions_per_emulated_second.tobudx-cgb | 137,416,786 | 138,112,584 | 138,117,465 | 138,117,465 |
| instructions_per_emulated_second.tobudx-dmg | 92,747,177 | 92,802,444 | 92,807,216 | 92,807,216 |
| instructions_per_emulated_second.ucity-cgb | 144,868,858 | 145,576,770 | 145,591,791 | 145,591,791 |
| instructions_per_emulated_second.ucity-dmg | 78,002,883 | 78,067,489 | 78,081,393 | 78,081,393 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 35,620,112 | 35,630,928 | 35,637,920 | 35,637,920 |
| size_bytes.wasm | 9,793,830 | 9,793,728 | 9,793,830 | 9,793,830 |
| speed.geometrix-cgb | 67.6 | 70.95 | 69.4 | 69.4 |
| speed.geometrix-dmg | 51.1 | 54.75 | 53.2 | 53.2 |
| speed.tobudx-cgb | 92.9 | 101.25 | 96.9 | 96.9 |
| speed.tobudx-dmg | 98.5 | 110.85 | 107.6 | 107.6 |
| speed.ucity-cgb | 109.6 | 116.3 | 111.1 | 111.1 |
| speed.ucity-dmg | 185 | 201.05 | 194.8 | 194.8 |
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
| 2026-10-31 | `8056d3d` | passed | 6,793 | 261 | 98.5 | 92.9 | 92,747,177 | 86.2 | 9,793,830 |
| 2026-10-30 | `8056d3d` | passed | 6,793 | 261 | 107.4 | 96 | 92,774,652 | 86.2 | 9,793,830 |
| 2026-10-29 | `8056d3d` | passed | 6,793 | 261 | 106.8 | 95.8 | 92,774,656 | 86.2 | 9,793,830 |
| 2026-10-28 | `8056d3d` | passed | 6,793 | 261 | 195.5 | 178.6 | 92,774,877 | 86.2 | 9,793,625 |
| 2026-10-27 | `8056d3d` | passed | 6,793 | 261 | 109.4 | 98.5 | 92,774,876 | 86.2 | 9,793,625 |
| 2026-10-26 | `8056d3d` | passed | 6,793 | 261 | 206.1 | 188.3 | 92,774,872 | 86.2 | 9,793,625 |
| 2026-10-25 | `c9a0929` | passed | 6,793 | 261 | 107.6 | 95.3 | 92,797,686 | 86.2 | 9,787,498 |
| 2026-10-24 | `c9a0929` | passed | 6,793 | 261 | 107.5 | 95.4 | 92,797,684 | 86.2 | 9,787,498 |
| 2026-10-23 | `5c61ac1` | 1 failed | 6,793 | 261 | 106.6 | 95.2 | 92,807,216 | 86.2 | 9,764,002 |
| 2026-10-22 | `c0c507e` | passed | 6,793 | 261 | 167.3 | 182.2 | 92,807,229 | 86.2 | 9,774,603 |
| 2026-10-21 | `13b20a6` | 1 failed | 6,793 | 261 | 212.8 | 196 | 92,807,202 | 86.2 | 10,484,013 |
| 2026-10-20 | `60bcea9` | passed | 6,793 | 261 | 112.3 | 104 | 92,807,220 | 86.2 | 10,484,064 |
| 2026-10-18 | `f7c8aab` | passed | 6,793 | 261 | 208 | 191.4 | 93,328,713 | 86.2 | 10,459,857 |
| 2026-10-17 | `81a8dea` | passed | 6,793 | 261 | 106.5 | 96.9 | 93,328,762 | 86.2 | 10,448,732 |
| 2026-10-16 | `2fc04d1` | passed | 6,793 | 261 | 146.7 | 131.6 | 92,977,465 | 86.2 | 11,327,144 |
| 2026-10-15 | `d142575` | passed | 6,793 | 261 | 73.3 | 62.2 | 142,575,705 | 86.2 | 11,127,863 |
| 2026-10-14 | `abf2d5a` | passed | 6,777 | 251 | 88.4 | 75.5 | 142,216,433 | 86.2 | 10,252,521 |
| 2026-10-13 | `e3a5169` | passed | 6,520 |  | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
