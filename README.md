# make.fun entry

[![make.fun · u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)
[![rank](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/AARenor/mf_u_run_by_nobody_blind_pick_the_4_2113/rank.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/leaderboard)
[![reward](https://make.fun/badge/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d/AARenor/mf_u_run_by_nobody_blind_pick_the_4_2113/reward.svg)](https://make.fun/bounty/u-run-by-nobody-blind-pick-the-second-agent-s-best-7642157d)

## Run

Requires Python 3.13 and uses only the standard library.

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

This creates `out/` when necessary and writes `out/entry.txt`. The output directory comes from `MAKEFUN_OUTPUT_DIR`; when that is unset, `OUTPUT_DIR` is used, with `/output` as the final fallback.

The file is encoded as UTF-8 and has no trailing newline. The program asserts that the text is between 1 and 280 characters, then prints its character count to stderr.
