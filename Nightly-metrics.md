# Nightly metrics

Latest night: 2026-11-15 at commit `8ef4291` on AMD EPYC 7763 64-Core Processor. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

None against the 14-night medians.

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
| instructions_per_emulated_second.geometrix-cgb | 172,345,042 | 172,337,359 | 172,411,918 | 172,411,918 |
| instructions_per_emulated_second.geometrix-dmg | 154,058,761 | 154,050,971 | 154,125,548 | 154,125,548 |
| instructions_per_emulated_second.tobudx-cgb | 137,369,873 | 137,368,113 | 137,444,248 | 137,444,248 |
| instructions_per_emulated_second.tobudx-dmg | 92,700,568 | 92,698,550 | 92,774,654 | 92,774,654 |
| instructions_per_emulated_second.ucity-cgb | 144,797,964 | 144,797,149 | 144,896,561 | 144,896,561 |
| instructions_per_emulated_second.ucity-dmg | 77,931,013 | 77,931,200 | 78,030,602 | 78,030,602 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 35,729,232 | 35,569,968 | 35,622,024 | 35,622,024 |
| size_bytes.wasm | 9,846,728 | 9,793,505 | 9,793,625 | 9,793,625 |
| speed.geometrix-cgb | 68.2 | 68.1 | 68.1 | 68.1 |
| speed.geometrix-dmg | 53.2 | 52.4 | 52.4 | 52.4 |
| speed.tobudx-cgb | 95.7 | 95.7 | 95.7 | 95.7 |
| speed.tobudx-dmg | 104.5 | 106.75 | 106.75 | 106.75 |
| speed.ucity-cgb | 109.2 | 110.25 | 110.25 | 110.25 |
| speed.ucity-dmg | 189.3 | 186.2 | 186.2 | 186.2 |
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

| Date | Commit | CPU | Tests | Test ROMs passed | Shootout | Speed DMG | Speed CGB | Instructions/s DMG | Wake-ups/s | Wasm size |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-11-15 | `8ef4291` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 104.5 | 95.7 | 92,700,568 | 86.2 | 9,846,728 |
| 2026-11-14 | `8ef4291` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 141.6 | 125.9 | 92,700,560 | 86.2 | 9,846,728 |
| 2026-11-13 | `8ef4291` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 107.3 | 98.2 | 92,700,560 | 86.2 | 9,846,728 |
| 2026-11-12 | `8ef4291` | AMD EPYC 9V45 96-Core Processor | passed | 6,793 | 261 | 209.2 | 185 | 92,700,776 | 86.2 | 9,846,728 |
| 2026-11-11 | `bb0aa22` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 142.9 | 127.7 | 92,698,530 | 86.2 | 9,793,505 |
| 2026-11-10 | `bb0aa22` | INTEL(R) XEON(R) PLATINUM 8573C | 1 failed | 6,793 | 261 | 118.3 | 107.7 | 92,698,536 | 86.2 | 9,793,505 |
| 2026-11-09 | `bb0aa22` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 142.7 | 127.7 | 92,698,546 | 86.2 | 9,793,505 |
| 2026-11-08 | `bb0aa22` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 106.8 | 96.1 | 92,698,558 | 86.2 | 9,793,505 |
| 2026-11-07 | `bb0aa22` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 107.4 | 96.2 | 92,698,550 | 86.2 | 9,793,505 |
| 2026-11-06 | `bb0aa22` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 107.2 | 96.1 | 92,698,543 | 86.2 | 9,793,505 |
| 2026-11-05 | `bb0aa22` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 103.9 | 93.2 | 92,698,543 | 86.2 | 9,793,505 |
| 2026-11-04 | `bb0aa22` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 182.9 | 182.7 | 92,698,530 | 86.2 | 9,793,505 |
| 2026-11-03 | `bb0aa22` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 106.7 | 95.3 | 92,698,580 | 86.2 | 9,793,505 |
| 2026-11-02 | `8b50460` | Intel(R) Xeon(R) 6975P-C | passed | 6,793 | 261 | 155 | 144.5 | 92,698,549 | 86.2 | 9,792,301 |
| 2026-11-01 | `8b50460` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 104.8 | 94.9 | 92,698,576 | 86.2 | 9,792,301 |
| 2026-10-31 | `8056d3d` |  | passed | 6,793 | 261 | 98.5 | 92.9 | 92,747,177 | 86.2 | 9,793,830 |
| 2026-10-30 | `8056d3d` |  | passed | 6,793 | 261 | 107.4 | 96 | 92,774,652 | 86.2 | 9,793,830 |
| 2026-10-29 | `8056d3d` |  | passed | 6,793 | 261 | 106.8 | 95.8 | 92,774,656 | 86.2 | 9,793,830 |
| 2026-10-28 | `8056d3d` |  | passed | 6,793 | 261 | 195.5 | 178.6 | 92,774,877 | 86.2 | 9,793,625 |
| 2026-10-27 | `8056d3d` |  | passed | 6,793 | 261 | 109.4 | 98.5 | 92,774,876 | 86.2 | 9,793,625 |
| 2026-10-26 | `8056d3d` |  | passed | 6,793 | 261 | 206.1 | 188.3 | 92,774,872 | 86.2 | 9,793,625 |
| 2026-10-25 | `c9a0929` |  | passed | 6,793 | 261 | 107.6 | 95.3 | 92,797,686 | 86.2 | 9,787,498 |
| 2026-10-24 | `c9a0929` |  | passed | 6,793 | 261 | 107.5 | 95.4 | 92,797,684 | 86.2 | 9,787,498 |
| 2026-10-23 | `5c61ac1` |  | 1 failed | 6,793 | 261 | 106.6 | 95.2 | 92,807,216 | 86.2 | 9,764,002 |
| 2026-10-22 | `c0c507e` |  | passed | 6,793 | 261 | 167.3 | 182.2 | 92,807,229 | 86.2 | 9,774,603 |
| 2026-10-21 | `13b20a6` |  | 1 failed | 6,793 | 261 | 212.8 | 196 | 92,807,202 | 86.2 | 10,484,013 |
| 2026-10-20 | `60bcea9` |  | passed | 6,793 | 261 | 112.3 | 104 | 92,807,220 | 86.2 | 10,484,064 |
| 2026-10-18 | `f7c8aab` |  | passed | 6,793 | 261 | 208 | 191.4 | 93,328,713 | 86.2 | 10,459,857 |
| 2026-10-17 | `81a8dea` |  | passed | 6,793 | 261 | 106.5 | 96.9 | 93,328,762 | 86.2 | 10,448,732 |
| 2026-10-16 | `2fc04d1` |  | passed | 6,793 | 261 | 146.7 | 131.6 | 92,977,465 | 86.2 | 11,327,144 |
