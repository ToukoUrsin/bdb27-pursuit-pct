# Pursuit%: Motor Measured Against Each Player's Own Combine Sprint

**Summary.** Each player's tracked Combine 40 gives him a personal sprint profile. Measured against that profile, we score every chase that 155 young DBs and DLs ran in 59,324 regular-season chases. Three findings:

1. **The Combine sets a ceiling that games never reach.** No chase peak exceeded the player's Combine top speed; the highest was 96%. A typical player's fastest chases reach 72% (DB) and 65% (DL) of it. For DLs, Combine speed carries into game speed (+0.54 yd/s per yd/s). For DBs it does not carry over at all (r = -0.05).
2. **Pursuit%**, the share of Combine-reachable speed a player uses on a chase after adjusting for the situation, is a stable trait. Its split-half r is 0.85, above both raw speed and an in-game ceiling, and a team can see it move over a 4-game window.
3. It is honest about its limits. A stopwatch 40 works as well as the tracked one, and it does not forecast tackles.

## Why this metric

Every defensive coach grades pursuit: when the ball went away from him, did he run? In practice, sports scientists answer this with GPS, as a percentage of each player's *own* tested top speed. Games lack that personal ceiling, and a 7 yd/s chase is a sprint for a 3-technique but a jog for a corner. The 40 is the one sprint every prospect runs flat out on the same sensors. Pursuit% uses it as the yardstick for every chase on Sundays.

## 1. The Combine sprint profile

We fit the standard mono-exponential sprint model, `v(t) = vmax·(1 − e^(−(t − t0)/tau))`, to 793 tracked 40s (418 players; Figure 1).

- **`vmax`** is a stable trait. It repeats between attempts at r = 0.92 (DB) and 0.98 (DL), and we keep each player's best.
- **`tau`** is noisier: r = 0.20 (DB) and 0.61 (DL), from the time to rise from 0.5 yd/s to 80% of peak. Each player's `tau` is shrunk toward his group's median (about 1.25 s) in proportion to that repeatability.

Together they give a **reachable speed**. Starting at `v0` toward the play, with `T` seconds, a player can reach at most `reach = vmax − (vmax − v0)·e^(−T/tau)`. A DL with 1.5 s cannot reach top speed, and the formula does not ask him to.

![Figure 1](FIG1)
*Figure 1. Left: one median-speed DB's tracked 40 (dots) and the profile we use. Right: reachable speed by chase length for median DB and DL profiles.*

## 2. Chases, and what the situation demands

A **chase** runs from the moment a ball carrier has the ball (handoff, catch or scramble) to the end of the play, for every tracked DB or DL of the 2023–25 draft classes. It must last at least 1 s. That gives 59,324 regular-season chases (27,413 in year 1, 22,332 in year 2, 9,579 in year 3) by 78 DBs and 77 DLs. No-plays, two-point tries and kneels are dropped.

For each chase, **m = peak / reach**: the highest smoothed speed over the reachable speed, capped at 1.2.

**The game data has no ball, carrier or blockers**; only the cohort is tracked. We rebuild an approximate **end spot** from the line of scrimmage, the yards gained and the play-text direction ("left end", "short right"). That gives `d_end`, the distance to the end spot at the start of the chase, and `v0`, the player's speed *toward* it at that moment.

A situation model (OLS, R² = 0.38) then removes what is not the player:
- alignment × play type;
- **his job on the play** (man, deep zone, underneath zone, pass rush, run), from the coverage-assignment and get-off fields;
- team man or zone;
- **front side or back side** of the play;
- his heading at the start of the chase;
- `d_end` × chase time, plus required speed as a share of his own `vmax`;
- yards gained, depth at the snap, down, quarter, season and garbage time.

We split the residuals into player, game-within-player and chase variance components (8.46 / 2.99 / 184.87 pts²). **Pursuit%** is the empirical-Bayes player estimate, scaled to the league mean (50.6). Its standard error accounts for chases within a game being correlated.

## 3. Combine speed in games: a ceiling, unevenly used

![Figure 3](FIG3)
*Figure 3. Left: split-half reliability of five versions of the metric (95% bootstrap CI). Middle: each player-season's in-game chase ceiling (95th-percentile peak) against Combine `vmax`; dotted lines mark 72% and 65% of `vmax`. Right: Pursuit% against `vmax` within each group.*

**No chase in the data exceeded the player's Combine peak.** For DLs, a faster 40 means faster chases: game ceiling rises 0.54 yd/s per yd/s of Combine speed (r = 0.55). **For DBs it does not.** Every DB's chase ceiling sits near 8 yd/s whatever his 40 (slope -0.05, r = -0.05, 104 player-seasons). DB 40 speeds span a narrower range, but there is no trend inside it. A corner's pursuit speed is set by the play, not by his speed reserve. The fastest DBs leave the most unused, which is why Pursuit% falls with `vmax` within groups (r = -0.30 DB, -0.36 DL). For scouts, a DB's 40 above about 10.5 yd/s buys reserve, not pursuit speed. A DL's 40 shows up on Sundays.

## 4. Does the Combine anchor earn its place?

We built five versions of the metric. All five use the same situation model. Reliability compares alternating games in each player's own order (116 players). Cold start uses a player's first 20 chases of a season to predict the in-game-ceiling version on his remaining chases. Forward tests use weeks 1–9 to predict tackles per snap in weeks 10–18, and season *s* to predict snaps in *s+1*, each beyond the earlier value, weight, `vmax` and draft slot.

| Version | Split-half r [95% CI] | Cold start, 20 chases | Tackles/snap ΔR² | Next-season snaps ΔR² |
|---|---|---|---|---|
| **A. Pursuit%** (tracked vmax, own tau) | 0.85 [0.79, 0.90] | 0.34 | 0.015 (p 0.12) | 0.013 (p 0.16) |
| B. tracked vmax, group tau | 0.85 [0.79, 0.90] | 0.34 | n/a | n/a |
| C. vmax from stopwatch 40, group tau | 0.84 [0.77, 0.89] | 0.35 | 0.015 (p 0.11) | 0.011 (p 0.17) |
| D. in-game ceiling denominator | 0.72 [0.59, 0.81] | 0.16 | 0.014 (p 0.13) | 0.001 (p 0.70) |
| E. raw peak speed | 0.80 [0.72, 0.86] | 0.35 | 0.007 (p 0.29) | 0.014 (p 0.13) |

*Table 1. Five versions of the metric on four tests. Player-cluster bootstraps.*

- **The Combine denominator wins on reliability.** It beats raw peak by 0.02 to 0.09 and the in-game ceiling by 0.06 to 0.22 (95% CI of the difference). Dividing by each player's own 40 removes speed differences. Unlike an in-game ceiling, it is measured outside the noisy game sample.
- **The sensor adds nothing over the stopwatch here.** Version C, with `vmax` predicted from the official 40 time, is as good as A. Individual `tau` (A against B) changes nothing. In practice, Pursuit% works for any player with a 40 time, pro-day times included.
- **It is not a production forecast.** No version adds significantly to forward tackles or next-season snaps. Early in a season, raw speed reads as well as anything (r = 0.23 vs 0.19 at 5 chases). Pursuit% is a **process measure**, like a coach's effort grade. We report the nulls rather than search for an outcome that agrees.

## 5. The Combine ghost

![Figure 2](FIG2)
*Figure 2. YaYa Diaby, two far chases toward his side of the field. Solid: actual path. Hollow: his Combine ghost, which starts where he started and runs straight at the end spot (×) at the speed his own profile allows from his starting speed. The notebook has the animation.*

On the left, the play ended 15.3 yards away. He reached 7.8 of a reachable 9.77 yd/s (m = 0.80) and shared the tackle. On the right, the play ended 12.4 yards away. His ghost arrives at 2.2 s. He peaked at 1.58 yd/s over 3.3 s and finished 9.7 yards from the spot (m = 0.16).

**Flagged chases** are the film queue. A flagged chase is a far, front-side chase (≥10 yd, ≥2.5 s) in the bottom 10% of situation-adjusted residuals. There are 9,906 such chases. A player's flag rate repeats at split-half r = 0.63. A flag is a play to watch, not a verdict.

## 6. What it shows

| Group | Highest Pursuit% (±90%) | Lowest Pursuit% (±90%) |
|---|---|---|
| DB | Jay Ward SS 57.9 ±1.6; Chau Smith-Wade CB 55.9 ±1.1; Darrell Luter CB 55.7 ±1.7; Cole Bishop SS 54.8 ±0.9 | Jordan Battle SS 48.3 ±0.7; Josh Newton CB 47.8 ±1.1; Deonte Banks CB 46.8 ±0.7; Quinyon Mitchell CB 42.5 ±0.8 |
| DL | Keondre Coburn NT 57.3 ±1.7; P.J. Mustipher NT 56.4 ±1.5; Justin Eboigbe DE 56.2 ±1.4; Marshawn Kneeland DE 56.1 ±1.5 | Laiatu Latu DE 46.5 ±0.9; Byron Murphy DT 45.9 ±0.9; Jalen Redmond DE 44.2 ±1.0; Jared Verse OLB 44.1 ±0.8 |

*Table 2. Extremes among the 100 players with at least 150 chases. Full list in the notebook output.*

- **Every-down players score lower.** Pursuit% falls with chases per game (Spearman -0.31 DB, -0.56 DL), and later picks score higher (0.22, 0.41). This is not mainly fatigue. *Within* a player, heavy-snap games (45+) cost only about 1 point against light ones (≤25): DL 0.40 vs -0.49, DB 0.83 vs -0.17. The gap between players is role: an island corner or an edge with contain duties runs less than a rotational player, even after the job controls. Compare a player with others in his role.

## 7. Week to week

![Figure 4](FIG4)
*Figure 4. Pursuit% over the last four games, with 90% bands, for the DB and DL with the most games in the data.*

A player averages 19 chases per game. One game gives a standard error of 3.57 points, against a player SD of 2.91, which is too noisy. A 4-game window gives 1.78, and 8 games give 1.26. A change between two 4-game windows needs to exceed **4.94 points** to be real. In Figure 4, Benton's 2023 dip clears that bar; most other wiggles do not.

**Monday use.** Report each player's 4-game Pursuit% with its band, mark changes beyond 5 points, and attach his flagged chases (game and play IDs) for film. A club's full 22-player feed has the true ball position, so the end-spot rebuild, the weakest step here, goes away.

## Limitations

- **No opponents or ball.** A DL locked on a blocker or a corner carrying a receiver is invisible. The job, side and heading controls absorb part of it, not all.
- **Approximate end spot.** It is rebuilt from text and yards, with five lateral lanes and no hash.
- **Role.** Assignment fields cover pass plays only. On runs, role comes only from alignment.
- **Coverage.** Players without a 40 are excluded (version C covers anyone with a stopwatch time). LBs and RBs are too few in the cohort.

## Appendix

Every number, table and figure comes from one public notebook. It reads only the competition files, runs on CPU in under 4 minutes, and writes `numbers.json`: [Pursuit% notebook](https://www.kaggle.com/code/toukoursin/pursuit-rookie-motor-vs-combine-sprint). Methods: `scipy` curve fits; `statsmodels` OLS; method-of-moments variance components with empirical-Bayes shrinkage; player-cluster bootstraps (1,000 for reliability and cold start, 500 for forward tests).
