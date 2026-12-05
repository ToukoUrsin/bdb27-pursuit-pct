# Pursuit%: Motor Measured Against Each Player's Own Combine Sprint

**Summary.** Each player's tracked Combine 40 gives him a sprint profile: a top speed and an acceleration time. We use it to score 59,324 regular-season chases by 155 young DBs and DLs. Three findings:

1. **Combine top speed is a ceiling, and it carries into games.** A season's top game speed reaches a median 83% (DB) and 74% (DL) of it, and a faster 40 means a faster game top speed in both groups.
2. **Pursuit%** is the share of his Combine-reachable speed that a player spends closing on the ball, after adjusting for the situation. It does not track speed, role or draft slot, and its split-half reliability is 0.76.
3. **Honest limits.** A stopwatch 40 works as well as the tracked one. Individual acceleration adds nothing. Pursuit% forecasts neither tackles nor snaps, and it is a season-level number, not a weekly one.

## Why this metric

Coaches grade pursuit: when the ball went away from him, did he run to it? Sports scientists measure effort as a share of each player's *own* tested top speed. Games lack that personal ceiling. A 7 yd/s (14 mph) chase is a sprint for a nose tackle and a jog for a corner. The 40 is the one sprint every prospect runs flat out on the same sensors, so Pursuit% uses it as the yardstick.

## 1. The Combine sprint profile

We fit the standard mono-exponential sprint model, `v(t) = vmax·(1 − e^(−(t − t0)/tau))`, to 793 tracked 40s by 418 players (Figure 1).

- **`vmax`** is the peak smoothed speed. It repeats between attempts at r = 0.92 (DB) and 0.98 (DL), and we keep each player's best attempt.
- **`tau`** and `t0` are least-squares fits with `vmax` held fixed. `tau` repeats at r = 0.56 (DB) and 0.63 (DL). Each player's `tau` is shrunk toward his group median (1.14 s) in proportion to that repeatability.

Together they give a **reachable speed**: starting at `v0` toward the play, with `T` seconds, `reach = vmax − (vmax − v0)·e^(−T/tau)`. A DL with 1.5 s is not asked to hit top speed.

![Figure 1](figures/fig1_profile.png)
*Figure 1. Left: one median-speed DB's tracked 40 (dots) and the fitted profile. Right: reachable speed by chase length for the median DB and DL profiles.*

## 2. Chases, and what the situation demands

A **chase** runs from the moment a ball carrier has the ball (handoff, catch or scramble) to the end of the play. We take one for every tracked DB or DL of the 2023–25 draft classes when it lasts at least 1 s. That gives 59,324 regular-season chases by 78 DBs and 77 DLs. No-plays, two-point tries and kneels are dropped.

**The game data has no ball, carrier or blockers**; only the cohort is tracked. So we rebuild an approximate **end spot** from the line of scrimmage, the yards gained and the play-text direction ("left end", "short right"). For each chase:
- **Closing speed** is the player's velocity projected onto the line from him to the end spot, frame by frame (3-frame smoothing). Running the wrong way counts as negative, and speed sideways counts as nothing. Its peak over the chase is the numerator.
- **m = peak closing speed / reach**, with `v0` his speed toward the end spot at the start.

A situation model (OLS, R² = 0.42) removes what is not the player:
- alignment × play type;
- **his job on the play**: pass rush (any get-off or blitz, checked first), man, deep zone, underneath zone, or run, from the player-play fields. DLs: 15,414 rush and 9,338 run chases;
- team man or zone;
- **front side, back side or middle** of the play;
- his heading at the start;
- `d_end` × chase time, plus required speed as a share of his own `vmax`;
- yards, snap depth, down, quarter, season, garbage time;
- **a linear `vmax` term within each position group**, so that being fast is neither rewarded nor punished.

We split the residuals into player, game-within-player and chase variance components (7.29 / 4.30 / 268 pts²). **Pursuit%** is the empirical-Bayes player estimate on the scale of m (league mean 32.2%). Its standard error allows for chases within a game being correlated.

## 3. Does the Combine anchor earn its place?

We built six versions, all through the same situation model. Reliability compares alternating games in each player's own order (116 players). Cold start: a player's first 20 chases of a season predict version D on his remaining chases. Forward tests: weeks 1–9 predict tackles per snap in weeks 10–18, and season *s* predicts snaps in *s+1*, beyond the earlier value, weight, `vmax` and draft slot.

![Figure 2](figures/fig3_validation.png)
*Figure 2. Left: split-half reliability of six versions (95% player-bootstrap CI). Middle: each player-season's top game speed (99th percentile of per-play peaks, all defensive snaps) against Combine `vmax`; the dashed line is equality. Right: Pursuit% against `vmax` within group.*

| Version | Split-half r [95% CI] | Cold start, 20 chases | Tackles/snap ΔR² | Next-season snaps ΔR² |
|---|---|---|---|---|
| **A. Pursuit%**: closing speed / own reach | 0.76 [0.65, 0.84] | 0.19 | 0.003 (p 0.46) | 0.006 (p 0.33) |
| P. peak speed in any direction / own reach | 0.81 [0.74, 0.87] | 0.32 | 0.009 (p 0.23) | 0.016 (p 0.11) |
| B. closing / group-median profile | 0.77 [0.67, 0.85] | 0.20 | n/a | n/a |
| C. closing / profile from stopwatch 40 | 0.77 [0.66, 0.84] | 0.19 | 0.004 (p 0.42) | 0.005 (p 0.36) |
| D. closing / in-game ceiling | 0.56 [0.41, 0.70] | 0.11 | 0.008 (p 0.25) | 0.000 (p 0.90) |
| E. raw closing speed | 0.77 [0.67, 0.85] | 0.18 | 0.003 (p 0.48) | 0.006 (p 0.32) |

*Table 1. Six versions on four tests. Player-cluster bootstraps.*

- **An outside yardstick beats an in-game one.** Dividing by a Combine profile beats dividing by the player's own in-game ceiling by 0.12 to 0.28 in reliability (95% CI of the difference). The game ceiling comes from the same noisy chases.
- **The individual part of the profile adds nothing.** A group-median profile (B) is slightly *more* reliable than each player's own (A − B: −0.027 to −0.003). A stopwatch 40 (C) matches the tracked one. What the Combine buys here is the scale, not the individuality.
- **Peak speed in any direction (P) is more repeatable, but it is not pursuit.** It correlates only 0.42 with peak closing speed and credits momentum from a rush or a drop.
- **It is not a production forecast.** No version adds significantly to forward tackles or next-season snaps. Within a season, far-chase tackle rate correlates with Pursuit% at r = 0.09 (DB) and 0.27 (DL). Pursuit% is a process measure, and we report the nulls as they are.

**What the Combine tells scouts.** No chase peak exceeded the player's Combine top speed (highest 96%). A player's fastest chases reach a median 72% (DB) and 65% (DL) of it, and his fastest play of the season 83% and 74%. A faster 40 shows up on Sundays in both groups: +0.43 yd/s per yd/s for DBs [0.21, 0.66] and +0.51 for DLs [0.24, 0.78], adjusted for weight, with CIs clustered by player. DL `vmax` and weight correlate at −0.80, so the raw DL slope (0.73) shrinks after adjustment.

## 4. What it shows

Pursuit% is speed-neutral and role-neutral. It correlates with `vmax` at r = 0.24 (DB) and −0.03 (DL), and role means are 32.5 (CB), 32.6 (S), 33.1 (EDGE) and 33.0 (IDL). First-round picks average 31.1 against 33.0 for everyone else (12 and 98 players). So we rank within role:

| Role | Highest Pursuit% (±90%) | Lowest Pursuit% (±90%) |
|---|---|---|
| CB | Darrell Luter 38.6 ±1.9; Kelee Ringo 36.2 ±1.4 | Josh Newton 26.4 ±1.3; Quinyon Mitchell 26.3 ±1.0 |
| S | Malaki Starks 36.7 ±1.3; Cole Bishop 36.2 ±1.1 | Kaevon Merriweather 30.0 ±1.7; Jordan Battle 30.0 ±0.9 |
| EDGE | Marshawn Kneeland 37.7 ±1.7; Robert Beal 37.2 ±1.8 | Jalen Redmond 28.4 ±1.2; Jared Verse 25.1 ±1.0 |
| IDL | Leonard Taylor 35.9 ±1.8; McKinnley Jackson 35.1 ±1.7 | Keeanu Benton 29.8 ±0.9; T'Vondre Sweat 28.7 ±1.1 |

*Table 2. Extremes among the 100 players with 150+ chases. Full list: `pursuit_pct_all_players.csv`.*

- **Usage remains for DLs.** DLs who chase more per game score lower (Spearman −0.57; DB −0.03). It is not in-game fatigue: *within* a player, heavy-snap games (45+) cost only 0.4 points against light ones (≤25) for DLs, and 1.1 points for DBs. Every-down edges such as Verse carry contain and rush duties that our job fields only partly see.

## 5. The Combine ghost and the film queue

![Figure 3](figures/fig2_combine_ghost.png)
*Figure 3. Isaiah McGuire (DE), two far chases on plays to his side. Square: start. Solid: actual path. Hollow circle: his Combine ghost, which runs straight at the rebuilt end spot (×) at the speed his own profile allows from his starting speed. The notebook has the animation.*

On the left, the run ended 14.7 yards away. He closed at 6.4 of a reachable 10.1 yd/s (m = 0.63) and finished 2.7 yards from the spot. On the right, a 7-yard run ended 10 yards away. His ghost arrives in 1.9 s. Over 3.0 s his closing speed peaked at 0.2 yd/s, and he finished 11.8 yards from the rebuilt spot (m = 0.02). He moved at up to 5 yd/s, but not toward the rebuilt spot. Only film can say whether that was the play or the rebuild.

**Flagged chases.** A flagged chase is a far front-side chase (≥10 yd, ≥2.5 s, play to his side) in the bottom 10% of situation-adjusted residuals: 600 of 5,995. The notebook exports them with game and play IDs (`flagged_chases.csv`). A player's flag rate repeats only at split-half r = 0.32 (66 players), so a flag is a play to watch, not a verdict.

## 6. Season, not week

![Figure 4](figures/fig4_weekly.png)
*Figure 4. Pursuit% over each player's last four games, with 90% bands, for the DB and DL with the most games in the data.*

A player has a median of 19 chases per game. One game gives a standard error of 4.29 points, against a player SD of 2.70. Four games give 2.14 and eight give 1.52. A change between two 4-game windows must exceed **5.95 points** to be real, which is more than two player SDs, and most swings in Figure 4 stay inside it. Pursuit% is a season trait for scouting and roster decisions; weekly, use its flags as a film queue. A club's 22-player feed would remove the weakest step, the end-spot rebuild.

## Limitations

- **No opponents or ball.** A DL locked on a blocker or a corner carrying a receiver is invisible; the controls absorb only part of this.
- **Approximate end spot.** It is rebuilt from text and yards, with five lateral lanes and no hash. It sets the closing direction, `d_end` and the flags.
- **Role.** Assignment fields cover pass plays only. On runs, role comes from alignment.
- **Validity.** No film or coach grade was checked against Pursuit% or the flags.
- **Coverage.** Players without a tracked 40 are excluded. Version C uses the stopwatch time, but its mapping was fit on these same players.

## Appendix

Every number, table and figure comes from one public notebook that reads only the competition files, runs on CPU in about 5 minutes and writes `numbers.json`: [Pursuit% notebook](https://www.kaggle.com/code/toukoursin/pursuit-rookie-motor-vs-combine-sprint). Methods: `scipy` curve fits; `statsmodels` OLS; method-of-moments variance components with empirical-Bayes shrinkage; player-cluster bootstraps (1,000 for reliability and cold start, 500 for forward tests).
