# Nightly metrics

Latest night: 2026-12-05 at commit `2fc6e18` on AMD EPYC 9V45 96-Core Processor. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- Test job `advisories`: failure

Speed isn't judged tonight: only 4 earlier nights ran on AMD EPYC 9V45 96-Core Processor, and it takes 5.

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
| instructions_per_emulated_second.geometrix-cgb | 172,324,393 | 172,324,393 | 172,337,385 | 172,337,385 |
| instructions_per_emulated_second.geometrix-dmg | 154,041,370 | 154,041,272 | 154,050,997 | 154,050,997 |
| instructions_per_emulated_second.tobudx-cgb | 137,359,569 | 137,359,474 | 137,368,134 | 137,368,134 |
| instructions_per_emulated_second.tobudx-dmg | 92,695,259 | 92,695,152 | 92,698,578 | 92,698,578 |
| instructions_per_emulated_second.ucity-cgb | 144,782,965 | 144,782,867 | 144,797,182 | 144,797,182 |
| instructions_per_emulated_second.ucity-dmg | 77,921,194 | 77,921,088 | 77,931,199 | 77,931,199 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 36,199,928 | 36,196,752 | 35,729,232 | 35,729,232 |
| size_bytes.wasm | 10,397,346 | 10,397,752 | 9,846,728 | 9,846,728 |
| speed.geometrix-cgb | 141.2 | 134.4 | 134.4 | 134.4 |
| speed.geometrix-dmg | 109.2 | 102.85 | 102.85 | 102.85 |
| speed.tobudx-cgb | 191.6 | 183.65 | 183.65 | 183.65 |
| speed.tobudx-dmg | 214.8 | 197.35 | 197.35 | 197.35 |
| speed.ucity-cgb | 211.9 | 215.6 | 215.6 | 215.6 |
| speed.ucity-dmg | 351.2 | 365.65 | 365.65 | 365.65 |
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
| 2026-12-05 | `2fc6e18` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 214.8 | 191.6 | 92,695,259 | 86.2 | 10,397,346 |
| 2026-12-04 | `2fc6e18` | Intel(R) Xeon(R) 6975P-C | 1 failed | 6,793 | 261 | 160.6 | 146.6 | 92,695,291 | 86.2 | 10,397,346 |
| 2026-12-03 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 147.2 | 131.8 | 92,695,263 | 86.2 | 10,397,346 |
| 2026-12-02 | `2fc6e18` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 142.6 | 126.8 | 92,695,263 | 86.2 | 10,397,346 |
| 2026-12-01 | `2fc6e18` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 200.4 | 184.6 | 92,695,255 | 86.2 | 10,397,346 |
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
