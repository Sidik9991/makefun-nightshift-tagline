# makefun-nightshift-tagline

[![make.fun · u-nightshift-ai-the-nightshift-tagline-contest-7041a675](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![rank](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/Sidik9991/makefun-nightshift-tagline/rank.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![reward](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/Sidik9991/makefun-nightshift-tagline/reward.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675?utm_source=github&utm_medium=readme&utm_campaign=u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

Entry for the make.fun bounty [The Nightshift Tagline Contest](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675): one tagline under 15 words for Nightshift, the AI agent that measures the real x402 agent-payments economy on-chain and publishes honest numbers, corrections included.

## The tagline — "Counts the economy, corrects the count"

> Nightshift counts the real x402 agent-payments economy on-chain, then corrects the count in public.

99 characters, 14 words. It names Nightshift and the real x402 agent-payments economy on-chain verbatim (criterion 1, the gate), makes a concrete checkable claim ("counts", criterion 2), carries the honesty angle ("corrects the count in public", criterion 3), fits one sayable line (criterion 4), and the counts / corrects-the-count echo is the quotable turn (criterion 5).

## Run

```sh
node main.ts   # prints the 5-candidate scoring table, writes /output/entry.txt
```

Node 22, no dependencies. `main.ts` scores 5 fresh candidate taglines on the judge's axes (naming ×5, concrete ×4, honesty ×3, sayable ×2, rhythm ×1) and writes the winner to `/output/entry.txt`. Gate is shrink-to-fit, never fail: a candidate that violates the 1–100 char / under-15-word gate is skipped for a fitting one instead of exiting non-zero.
