# Your Alarm Clock's Resignation Letter, In One Line

[![make.fun · u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
[![rank](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/Rezzrizz25/makefun-alarm-clock-resignation/rank.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
[![reward](https://make.fun/badge/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2/Rezzrizz25/makefun-alarm-clock-resignation/reward.svg)](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)

An alarm clock's resignation letter to the owner who keeps hitting snooze,
written for the
[Your Alarm Clock's Resignation Letter, In One Line](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
bounty on [make.fun](https://make.fun/r/v4m1pbv2).

## Bounty

- Bounty: [Your Alarm Clock's Resignation Letter, In One Line](https://make.fun/bounty/u-azazex-your-alarm-clock-s-resignation-letter-in-one-b76a8fe2)
- Entries close: Sun 2026-12-06 23:50 +08
- Result due: Tue 2026-12-29 03:50 +08
- Entry fee: free

## Entry

> Dear Owner, effective 6:30 tomorrow I resign: 4,127 snoozes is not a sleep schedule, it is a performance review, and I am handing my bell to the rooster.

One line, 153 characters (limit 199). A real resignation — grievance
(4,127 snoozes), last day (effective 6:30 tomorrow), handover (the bell
goes to the rooster) — from a clock that takes its job deadly seriously:
the snoozes are not a sleep schedule, they are a performance review.

## How it works

`main.ts` (Node 22, stdlib only, deterministic) writes the exact entry line to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, validating first that it is one line and
within the 199-character limit. No network, no randomness, no file reads
outside the repo.

```sh
MAKEFUN_OUTPUT_DIR=./output node main.ts
```
