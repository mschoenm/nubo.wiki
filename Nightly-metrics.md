# Nightly metrics

Latest night: 2026-11-21 at commit `2fc6e18` on AMD EPYC 7763 64-Core Processor. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- `size_bytes.wasm`: 10,398,157 against a 14-night median of 9,846,728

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
| instructions_per_emulated_second.geometrix-cgb | 172,324,192 | 172,341,194 | 172,345,148 | 172,345,148 |
| instructions_per_emulated_second.geometrix-dmg | 154,041,164 | 154,054,855 | 154,058,867 | 154,058,867 |
| instructions_per_emulated_second.tobudx-cgb | 137,359,375 | 137,368,987 | 137,369,981 | 137,369,981 |
| instructions_per_emulated_second.tobudx-dmg | 92,695,048 | 92,699,554 | 92,700,673 | 92,700,673 |
| instructions_per_emulated_second.ucity-cgb | 144,782,759 | 144,797,551 | 144,798,067 | 144,798,067 |
| instructions_per_emulated_second.ucity-dmg | 77,920,990 | 77,931,013 | 77,931,234 | 77,931,234 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 36,193,576 | 35,729,232 | 35,630,928 | 35,630,928 |
| size_bytes.wasm | 10,398,157 | 9,846,728 | 9,793,830 | 9,793,830 |
| speed.geometrix-cgb | 69.1 | 68.1 | 68.1 | 68.1 |
| speed.geometrix-dmg | 53.8 | 52.5 | 52.5 | 52.5 |
| speed.tobudx-cgb | 96.7 | 95.5 | 95.5 | 95.5 |
| speed.tobudx-dmg | 107.6 | 105.75 | 105.75 | 105.75 |
| speed.ucity-cgb | 110.6 | 110.1 | 110.1 | 110.1 |
| speed.ucity-dmg | 190.7 | 186.35 | 186.35 | 186.35 |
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
| 2026-11-21 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 107.6 | 96.7 | 92,695,048 | 86.2 | 10,398,157 |
| 2026-11-20 | `2fc6e18` | Intel(R) Xeon(R) 6975P-C | passed | 6,793 | 261 | 159.5 | 145.6 | 92,695,030 | 86.2 | 10,398,157 |
| 2026-11-19 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 144.1 | 127.9 | 92,695,036 | 86.2 | 10,398,157 |
| 2026-11-18 | `8ef4291` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 103.9 | 95.2 | 92,700,553 | 86.2 | 9,846,728 |
| 2026-11-17 | `8ef4291` | Intel(R) Xeon(R) 6973P-C | passed | 6,793 | 261 | 166 | 153 | 92,700,550 | 86.2 | 9,846,728 |
| 2026-11-16 | `8ef4291` | Intel(R) Xeon(R) 6975P-C | passed | 6,793 | 261 | 155.8 | 140.2 | 92,700,569 | 86.2 | 9,846,728 |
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
