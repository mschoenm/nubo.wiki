# Nightly metrics

Latest night: 2026-10-16 at commit `2fc04d1`. Written by the nightly CI; see `docs/NIGHTLY_REVIEW.md` in the repository.

GB Emulator Shootout: 261 of 264, would rank 1st (leader: DocBoy, 255; published 2026-06-04).

## Regressions

- `size_bytes.desktop`: 44,522,224 against a 14-night median of 40,615,440
- `size_bytes.wasm`: 11,327,144 against a 14-night median of 10,252,521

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
| instructions_per_emulated_second.geometrix-cgb | 173,283,905 | 244,154,155 | 244,154,155 | 244,154,155 |
| instructions_per_emulated_second.geometrix-dmg | 154,395,103 | 199,496,444 | 199,496,444 | 199,496,444 |
| instructions_per_emulated_second.tobudx-cgb | 138,290,735 | 210,642,728 | 210,642,728 | 210,642,728 |
| instructions_per_emulated_second.tobudx-dmg | 92,977,465 | 142,216,433 | 142,216,433 | 142,216,433 |
| instructions_per_emulated_second.ucity-cgb | 145,778,771 | 219,097,160 | 219,097,160 | 219,097,160 |
| instructions_per_emulated_second.ucity-dmg | 78,259,044 | 130,192,544 | 130,192,544 | 130,192,544 |
| shootout.leader_passed | 255 | 255 | 255 | 255 |
| shootout.passed | 261 | 256 | 256 | 256 |
| shootout.rank | 1 | 1.5 | 1.5 | 1.5 |
| shootout.total | 264 | 264 | 264 | 264 |
| size_bytes.desktop | 44,522,224 | 40,615,440 | 40,615,440 | 40,615,440 |
| size_bytes.wasm | 11,327,144 | 10,252,521 | 10,252,521 | 10,252,521 |
| speed.geometrix-cgb | 94.7 | 49.7 | 49.7 | 49.7 |
| speed.geometrix-dmg | 74.9 | 44.8 | 44.8 | 44.8 |
| speed.tobudx-cgb | 131.6 | 62.7 | 62.7 | 62.7 |
| speed.tobudx-dmg | 146.7 | 74.4 | 74.4 | 74.4 |
| speed.ucity-cgb | 152.7 | 67.4 | 67.4 | 67.4 |
| speed.ucity-dmg | 255.3 | 99.3 | 99.3 | 99.3 |
| test_roms_passed | 6,793 | 6,777 | 6,777 | 6,777 |
| test_roms_total | 6,824 | 6,815 | 6,815 | 6,815 |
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
| 2026-10-16 | `2fc04d1` | passed | 6,793 | 261 | 146.7 | 131.6 | 92,977,465 | 86.2 | 11,327,144 |
| 2026-10-15 | `d142575` | passed | 6,793 | 261 | 73.3 | 62.2 | 142,575,705 | 86.2 | 11,127,863 |
| 2026-10-14 | `abf2d5a` | passed | 6,777 | 251 | 88.4 | 75.5 | 142,216,433 | 86.2 | 10,252,521 |
| 2026-10-13 | `e3a5169` | passed | 6,520 |  | 74.4 | 62.7 | 142,096,619 | 86.2 | 10,195,325 |
