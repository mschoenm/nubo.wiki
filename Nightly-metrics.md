# Nightly metrics

Latest night: 2026-11-30 at commit `2fc6e18` on AMD EPYC 9V45 96-Core Processor. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- Test job `advisories`: failure

Speed isn't judged tonight: only 2 earlier nights ran on AMD EPYC 9V45 96-Core Processor, and it takes 5.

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
| instructions_per_emulated_second.geometrix-cgb | 172,324,397 | 172,324,188 | 172,345,030 | 172,345,030 |
| instructions_per_emulated_second.geometrix-dmg | 154,041,375 | 154,041,167 | 154,058,739 | 154,058,739 |
| instructions_per_emulated_second.tobudx-cgb | 137,359,576 | 137,359,370 | 137,369,862 | 137,369,862 |
| instructions_per_emulated_second.tobudx-dmg | 92,695,251 | 92,695,047 | 92,700,553 | 92,700,553 |
| instructions_per_emulated_second.ucity-cgb | 144,782,969 | 144,782,762 | 144,797,952 | 144,797,952 |
| instructions_per_emulated_second.ucity-dmg | 77,921,185 | 77,920,984 | 77,931,204 | 77,931,204 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 36,199,928 | 36,193,576 | 35,729,232 | 35,729,232 |
| size_bytes.wasm | 10,397,346 | 10,398,157 | 9,846,728 | 9,846,728 |
| speed.geometrix-cgb | 139.8 | 133.8 | 133.8 | 133.8 |
| speed.geometrix-dmg | 103.1 | 104.05 | 104.05 | 104.05 |
| speed.tobudx-cgb | 171 | 183.85 | 183.85 | 183.85 |
| speed.tobudx-dmg | 194.3 | 196.05 | 196.05 | 196.05 |
| speed.ucity-cgb | 224.7 | 215.6 | 215.6 | 215.6 |
| speed.ucity-dmg | 369.9 | 367.35 | 367.35 | 367.35 |
| test_roms_passed | 6,793 | 6,793 | 6,793 | 6,793 |
| test_roms_total | 6,824 | 6,824 | 6,824 | 6,824 |
| advisories | failure | | | |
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
| 2026-11-30 | `2fc6e18` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 194.3 | 171 | 92,695,251 | 86.2 | 10,397,346 |
| 2026-11-29 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 144 | 129.2 | 92,695,255 | 86.2 | 10,397,346 |
| 2026-11-28 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 107.8 | 96.7 | 92,695,260 | 86.2 | 10,397,346 |
| 2026-11-27 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 143.7 | 129 | 92,695,032 | 86.2 | 10,398,157 |
| 2026-11-26 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 143.7 | 130 | 92,695,044 | 86.2 | 10,398,157 |
| 2026-11-25 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 107.7 | 96.8 | 92,695,052 | 86.2 | 10,398,157 |
| 2026-11-24 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 104.7 | 96.1 | 92,695,044 | 86.2 | 10,398,157 |
| 2026-11-23 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 105.8 | 96.3 | 92,695,045 | 86.2 | 10,398,157 |
| 2026-11-22 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 146.1 | 128.8 | 92,695,040 | 86.2 | 10,398,157 |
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
