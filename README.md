# Broad-Demand Ladder: 8+ buyer gate, earned hammer adds, staged banks (dev +9.76 SOL, 569 fills, 50 coins)

[![make.fun](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/didinska21/pump1217-1217/rank.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123/didinska21/pump1217-1217/reward.svg)](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123)

Entry for the make.fun competition [u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123](https://make.fun/c/u-bryanphan-pump-fun-6h-paper-sprint-dec-17-87d6f123): a deterministic Node 22 paper-trading bot for the pumpfun-replay template (10 SOL paper, 6h forward window, ranked by net PnL, top 10 above the house baseline paid).

## Strategy

Entries demand broad real demand on a mature curve: age at least 800 slots, real reserve 4-20 SOL, net inflow at least 2.5 SOL in 40 slots from at least 8 distinct buyers (none over 65% of flow), price up 10-35% and pinned near the window high. Size is earned: a 0.12 SOL probe, then per-order-cap hammer adds every batch while the tape is not in outflow shock, capped at 5.5 SOL / 55% of running equity per coin. Staged banks take 35% at +90% and 40% at +220%, 70% near graduation; exits are a -20% stop, a 20% trailing stop armed at +8%, an 800-slot max hold, a stale cut, and an outflow-shock cut. Tiny guardrail probes keep the distinct-coin minimum. No clock, no randomness, no network.

## Dev-window practice

Grade-local on the kit dev window: +9.763 SOL net (hold-cash baseline 0, equal-weight -0.019, pilot momentum -9.39), max drawdown 8.0%, 569 fills over 50 coins, +1.661 SOL at 2x fees. Honest caveat: the top 3 coins made 86% of the gains (without them -0.05 SOL), and final grading is a forward 6h window, so these are practice numbers, not a promise. A re-entry variant (2 entries/coin) scored worse on dev (+8.913) and was rejected.
