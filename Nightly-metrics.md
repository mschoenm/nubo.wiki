# Nightly metrics

Latest night: 2026-12-17 at commit `208abe8` on Intel(R) Xeon(R) 6975P-C. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

None against the 14-night medians.

Speed isn't judged tonight: only 4 earlier nights ran on Intel(R) Xeon(R) 6975P-C, and it takes 5.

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
| instructions_per_emulated_second.geometrix-cgb | 172,263,208 | 172,293,683 | 172,337,355 | 172,337,355 |
| instructions_per_emulated_second.geometrix-dmg | 154,011,806 | 154,026,470 | 154,050,967 | 154,050,967 |
| instructions_per_emulated_second.tobudx-cgb | 137,302,436 | 137,330,882 | 137,368,110 | 137,368,110 |
| instructions_per_emulated_second.tobudx-dmg | 92,690,460 | 92,692,730 | 92,698,543 | 92,698,543 |
| instructions_per_emulated_second.ucity-cgb | 144,720,312 | 144,751,526 | 144,797,144 | 144,797,144 |
| instructions_per_emulated_second.ucity-dmg | 77,916,717 | 77,918,831 | 77,931,008 | 77,931,008 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 39,479,376 | 37,839,652 | 36,085,604 | 36,085,604 |
| size_bytes.wasm | 10,482,094 | 10,439,720 | 10,387,682 | 10,387,682 |
| speed.geometrix-cgb | 104.7 | 103.65 | 103.65 | 103.65 |
| speed.geometrix-dmg | 79.4 | 77.65 | 77.65 | 77.65 |
| speed.tobudx-cgb | 142 | 145.05 | 145.05 | 145.05 |
| speed.tobudx-dmg | 161.6 | 157.65 | 157.65 | 157.65 |
| speed.ucity-cgb | 168.1 | 165.4 | 165.4 | 165.4 |
| speed.ucity-dmg | 288.5 | 281.1 | 281.1 | 281.1 |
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
| 2026-12-17 | `208abe8` | Intel(R) Xeon(R) 6975P-C | passed | 6,793 | 261 | 161.6 | 142 | 92,690,460 | 86.2 | 10,482,094 |
| 2026-12-16 | `208abe8` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 109.6 | 97.6 | 92,690,433 | 86.2 | 10,482,094 |
| 2026-12-15 | `208abe8` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 214.8 | 196.8 | 92,690,429 | 86.2 | 10,482,094 |
| 2026-12-14 | `208abe8` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 148.3 | 131.5 | 92,690,417 | 83.4 | 10,482,094 |
| 2026-12-13 | `208abe8` | AMD EPYC 9V45 96-Core Processor | passed | 6,793 | 261 | 186.5 | 171.9 | 92,690,413 | 86.2 | 10,482,094 |
| 2026-12-12 | `208abe8` | AMD EPYC 7763 64-Core Processor | passed | 6,793 | 261 | 110.3 | 97.7 | 92,690,417 | 86.2 | 10,482,094 |
| 2026-12-11 | `208abe8` | AMD EPYC 9V45 96-Core Processor | passed | 6,793 | 261 | 198.8 | 171.7 | 92,690,424 | 86.2 | 10,482,094 |
| 2026-12-10 | `48400a2` | AMD EPYC 9V45 96-Core Processor | passed | 6,793 | 261 | 195.8 | 175.7 | 92,690,428 | 86.2 | 10,482,094 |
| 2026-12-09 | `50d3e16` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 194.8 | 182.1 | 92,695,035 | 86.2 | 10,387,682 |
| 2026-12-08 | `50d3e16` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 148.6 | 131.3 | 92,695,027 | 86.2 | 10,387,682 |
| 2026-12-07 | `50d3e16` | AMD EPYC 9V74 80-Core Processor | passed | 6,793 | 261 | 145.6 | 130.1 | 92,695,046 | 86.2 | 10,387,682 |
| 2026-12-06 | `2fc6e18` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 107.4 | 96.4 | 92,695,252 | 86.2 | 10,397,346 |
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
