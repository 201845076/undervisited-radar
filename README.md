[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/201845076/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/201845076/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
# undervisited-radar

A forecaster for the make.fun bounty "Undervisited Radar: Rank the Next Roblox Breakout". It reads one snapshot of Roblox game records and ranks the new games under 25,000 visits most likely to pass 100,000 visits within the following 30 days.

## Run

Node 22, standard library only:

```sh
node main.ts
```

The grader mounts one case at `/input/<id>.in` and reads the answer from `/output/<id>.out`. For a local run, pass the directories instead:

```sh
node main.ts <input-dir> <output-dir>
```

Each answer is `{"ranked": [...]}` with at most 10 eligible game ids, likeliest breakout first; an empty list means the week looks like one where nothing breaks out.

## Forecaster

- **Shape.** A single-day jump of more than 3.5x the previous day, from a nonzero baseline, is a spike: it fades within days, so the game is judged on its pre-spike baseline. A new launch (at most 5 days old) jumping from zero is a release, not a spike. In the 12 practice snapshots no game with a spike ever broke out (0 of 240 eligible), so spiked games are discounted 20x.
- **Level and growth.** L is the median of the last 3 active days before any spike; r is the Theil–Sen slope of log(daily + 1) over the last 7 active days before any spike, which a one-day spike cannot drag around.
- **Projection.** The 30-day future is F = 30 × L × M(r) × stay. M(r) is the median future ratio for that growth rate, fitted from the practice snapshots: flat games stay near 1x, growers near +0.15/day reach about 3.4x, the fastest genuine growers near +0.35/day reach about 8.8x. Launches use a flatter M (1x, 2x past +0.25/day). Stay scales by staying power — the favorites share and the average session length, combined and clamped to 0.75–1.25. A week factor from the platform drift (aggregate daily totals) scales the projection: viral weeks grow faster than quiet ones.
- **Probability.** s = F / (100,000 − visits) is turned into a breakout probability with calibration tables fitted on the practice weeks, separate for steady games and new launches (a launch's early days are noisy, so its probability tops out near 0.19, while a steady game at s ≥ 1 breaks out about 85% of the time).
- **Shortlist.** Rank by probability; keep every candidate at p ≥ 0.20, at most 10. No-breakout weeks are caught by three signals together — the platform drift, the top probability, and the count of strong candidates — and answered with an empty list, the only way to score on a week where nothing breaks out.

## Practice results

Checked with the kit's own checker on all 13 dev cases: 11 pass at the 0.4 bar (total score 8.93 of 13; ex1 scores 1.00; the three no-breakout weeks score 1.00 with empty lists; the viral weeks score 0.50–0.87). The two misses are a quiet week (0.34) and a normal week (0.27), where most of the missed breakouts were flat at the snapshot and only started rising inside the 30 days after it. The result is stable under perturbation: moving the top growth multiple between 6x and 12x, the spike threshold between 3.0x and 4.5x, or the week-factor slope between 0.3 and 0.5 still passes the same 11 cases. Outputs are byte-identical across repeated runs, and each case runs in about 0.2 s, well inside the 2 s cap.

## License

MIT. See [LICENSE](LICENSE).
