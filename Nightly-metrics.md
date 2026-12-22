# Nightly metrics

Latest night: 2026-12-22 at commit `208abe8` on AMD EPYC 9V74 80-Core Processor. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository. Speed is compared only with nights on the same CPU model.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- Test job `flatpak`: failure
- `speed.geometrix-cgb`: 78.7 against a 14-night median on the same CPU model of 93.4
- `speed.geometrix-dmg`: 64.6 against a 14-night median on the same CPU model of 73.8
- `speed.tobudx-cgb`: 114.1 against a 14-night median on the same CPU model of 128.9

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
| instructions_per_emulated_second.geometrix-cgb | 172,263,229 | 172,263,193 | 172,337,349 | 172,337,349 |
| instructions_per_emulated_second.geometrix-dmg | 154,011,810 | 154,011,784 | 154,050,964 | 154,050,964 |
| instructions_per_emulated_second.tobudx-cgb | 137,302,435 | 137,302,408 | 137,368,102 | 137,368,102 |
| instructions_per_emulated_second.tobudx-dmg | 92,690,462 | 92,690,431 | 92,698,530 | 92,698,530 |
| instructions_per_emulated_second.ucity-cgb | 144,720,336 | 144,720,304 | 144,797,139 | 144,797,139 |
| instructions_per_emulated_second.ucity-dmg | 77,916,726 | 77,916,691 | 77,930,998 | 77,930,998 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 261 | 261 | 261 |
| shootout.rank | 1 | 1 | 1 | 1 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 39,479,376 | 39,479,376 | 36,193,576 | 36,193,576 |
| size_bytes.wasm | 10,482,094 | 10,482,094 | 10,397,346 | 10,397,346 |
| speed.geometrix-cgb | 78.7 | 93.4 | 93.4 | 93.4 |
| speed.geometrix-dmg | 64.6 | 73.8 | 73.8 | 73.8 |
| speed.tobudx-cgb | 114.1 | 128.9 | 128.9 | 128.9 |
| speed.tobudx-dmg | 129.5 | 143.85 | 143.85 | 143.85 |
| speed.ucity-cgb | 133.4 | 148 | 148 | 148 |
| speed.ucity-dmg | 229.9 | 251.7 | 251.7 | 251.7 |
| test_roms_passed | 6,793 | 6,793 | 6,793 | 6,793 |
| test_roms_total | 6,824 | 6,824 | 6,824 | 6,824 |
| advisories | success | | | |
| ci | success | | | |
| eager | success | | | |
| flatpak | failure | | | |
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
| 2026-12-22 | `208abe8` | AMD EPYC 9V74 80-Core Processor | 1 failed | 6,793 | 261 | 129.5 | 114.1 | 92,690,462 | 86.2 | 10,482,094 |
| 2026-12-21 | `208abe8` | INTEL(R) XEON(R) PLATINUM 8573C | 1 failed | 6,793 | 261 | 124.5 | 110.3 | 92,690,470 | 86.2 | 10,482,094 |
| 2026-12-20 | `208abe8` | Intel(R) Xeon(R) 6975P-C | 1 failed | 6,793 | 261 | 161.2 | 139 | 92,690,444 | 86.2 | 10,482,094 |
| 2026-12-19 | `208abe8` | AMD EPYC 7763 64-Core Processor | 1 failed | 6,793 | 261 | 98.2 | 96.2 | 92,690,474 | 86.2 | 10,482,094 |
| 2026-12-18 | `208abe8` | AMD EPYC 9V45 96-Core Processor | 1 failed | 6,793 | 261 | 186.7 | 183.2 | 92,690,417 | 86.2 | 10,482,094 |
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
