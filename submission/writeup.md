# Pursuit%: Rookie Motor Measured Against Each Player's Own Combine Sprint

## Why this metric

Every defensive coach grades pursuit: when the ball went away from him, did he run? In practice, sports scientists answer this with GPS as a percentage of each player's *own* tested top speed. Games lack that personal ceiling, and a 7 yd/s chase is a sprint for a 3-technique but a jog for a corner.

The Combine 40 is the one time every prospect's top speed and acceleration are measured on the same track, with the same sensors, at full effort. **Pursuit%** turns that sprint into a personal yardstick. For every chase a rookie runs in a regular-season game, we ask: *of the speed his own Combine profile says he could have reached in the time he had, how much did he reach?*

The result is a weekly, film-linked effort number for rookie defensive backs and defensive linemen. It is reliable (split-half r = 0.84), unrelated to raw speed (r = 0.02), and backed by a list of specific plays a coach can pull up on Monday.

## 1. The Combine sprint profile

We fit the standard mono-exponential sprint model, `v(t) = vmax · (1 − e^(−(t − t0)/tau))`, to all 793 tracked 40s (418 players; Figure 1).

- **`vmax` is a stable trait**: it repeats between attempts at r = 0.92 (DB) and 0.98 (DL). We take each player's best.
- **`tau` is not** (r = 0.40 DB, 0.66 DL), so we use the position-group median (about 1.31 s).
- Six players without a tracked 40 get `vmax` from their official time (within-position linear fit).

Together they give a **reachable speed**: starting at `v0` with `T` seconds, a player can reach at most `reach = vmax − (vmax − v0) · e^(−T/tau)`. A DL with 1.5 s cannot reach top speed, and the formula does not ask him to.

![Figure 1](FIG1)
*Figure 1. Left: one median-speed DB's tracked 40 (dots) and the fitted profile. Right: reachable speed as a function of chase time, for median DB and DL profiles, from a standing start (solid) and from 3 yd/s (dashed).*

## 2. Chases in games

A **chase** runs from the moment a ball carrier has the ball (`handoff`, `pass_outcome_caught`, or `run` for a scramble) to the end of the play, for every tracked rookie DB or DL, if it lasts at least 1 s. Regular season only, without no-plays, two-point tries and kneels: **60,943 chases by 158 rookies** (80 DBs, 78 DLs), 2023 to 2025.

For each chase, **m = peak / reach**: the highest (3-frame smoothed) speed in the window over the Combine-reachable speed, capped at 1.2.

**The game data has no ball, carrier or blockers**; only the cohort is tracked. We rebuild an approximate **end spot** for each play from the line of scrimmage, yards gained and the direction in the play text ("left end", "short right"). `d_end` is the defender's distance to it when the chase starts: a corner 20 yards away had a real chase, a 3-technique on a run straight at him did not.

Across all 60,943 chases, **no peak exceeded the player's own Combine `vmax`**. On their fastest 5% of chases, rookies reach a median of **72% (DB) and 65% (DL)** of their Combine top speed. The Combine number is a true ceiling, and games rarely come near it.

## 3. From chases to a player number

One chase's `m` is mostly situation. Only about 6% of the chase-to-chase variance is the player (single-chase ICC 0.058). So we fit:

1. A situation model for `m`: alignment × play type (run, catch, scramble), chase-time, yards-gained, `d_end` and snap-depth bins, quarter, down, season, and a garbage-time flag (win probability <5% or >95%).
2. The same model with a random intercept per player (MixedLM, REML). League mean plus the shrunken player effect, × 100, is **Pursuit%**: the share of reachable speed he would reach on an average chase, with a standard error per player.

The league mean is 49.3, and the player-level SD is 3.3 points. A typical starter's 90% band is about ±1 point after a season (median SE 0.61 at ≥150 chases).

**Loafs.** We limit these to *far chases*, where the play ended ≥10 yards from him and lasted ≥2.5 s (21,514 chases). A **loaf** is a far chase where his `m` falls below the 10th percentile of what the situation model predicts. Each player's loaf list holds real game IDs and play IDs, ready for film.

## 4. The Combine ghost

Figure 2 shows how the metric reads on film. Each panel has a "ghost" that starts where the player started and heads straight for the play's end spot. The ghost runs at the speed the player's own Combine profile allows from his starting speed. The same corner, Tyrique Stevenson, runs two far chases:
- **Full effort**: the play ended 19 yards away; he hit 9.0 of a reachable 10.4 yd/s (m = 0.87) and made the tackle.
- **Loaf**: the play ended 17 yards away; over 4.9 s he peaked at 1.8 of a reachable 10.9 yd/s (m = 0.16).

![Figure 2](FIG2)
*Figure 2. The same rookie corner on two far chases. Solid: actual path. Hollow: the Combine ghost. ×: end spot rebuilt from the play text, which is approximate. The animated version is in the notebook.*

## 5. Is it a trait, and does the Combine anchor earn its place?

![Figure 3](FIG3)
*Figure 3. Left: Pursuit% in odd-numbered vs even-numbered games. Middle: how well each metric, computed from a player's first N chases of a season, predicts the rest of his season. Right: Pursuit% against Combine top speed.*

**Reliability.** We compare each player's mean residual over his odd-numbered games with that over his even-numbered games. All 115 players with ≥30 chases in each half are included.

| Version of the effort number | split-half r | Spearman-Brown |
|---|---|---|
| **Pursuit%** (peak / Combine-reachable speed) | **0.835** | **0.910** |
| Raw peak speed, same adjustment | 0.759 | 0.863 |
| Peak / in-game ceiling (player's 95th-pct chase peak) | 0.707 | 0.828 |
| Pursuit%, far chases only | 0.810 | 0.895 |
| Loaf rate (far chases, ≥40) | 0.667 | |

*Table 1. Reliability of the effort number under each denominator.*

The Combine denominator gives the most stable number: it removes speed differences (unlike raw peak) and is measured outside the noisy game sample (unlike an in-game ceiling).

**Small samples.** In week 1 there is no in-game ceiling to divide by, but the Combine profile already exists. We take a player's first N chases of a season. We refit the situation model on early chases only. We then predict the *in-game-ceiling* version of the metric over the rest of that season. Using that target deliberately favours the rival. With **5 chases, Pursuit% predicts at r = 0.20 against 0.10** for an in-game ceiling built from the same 5 chases. The edge is gone by 10 to 20 chases, and by 40 chases the in-game ceiling is ahead (0.38 vs 0.31). The Combine anchor is a **cold-start** tool. It gives a usable read from a rookie's first game, and then the game data takes over.

**Independence.** Pursuit% is unrelated to Combine top speed (r = 0.02) and only weakly related to weight (r = −0.25). It measures how much of their speed players use, not how much they have.

## 6. What it shows

| Group | Highest Pursuit% (±90%) | Lowest Pursuit% (±90%) |
|---|---|---|
| DB | Cole Bishop SS 54.8 ±0.8 (782 chases), Jay Ward SS 54.2 ±1.4, Darrell Luter CB 54.2 ±1.5 | Quinyon Mitchell CB 40.0 ±0.6 (1,134), Deonte Banks CB 45.1 ±0.6, Josh Newton CB 46.3 ±1.0 |
| DL | Marshawn Kneeland DE 54.1 ±1.3, Keondre Coburn NT 53.6 ±1.6, Austin Booker DE 53.4 ±1.0 | Jared Verse OLB 39.9 ±0.7 (1,004), Jalen Redmond DE 40.9 ±0.8, Byron Murphy DT 42.1 ±0.8 |

*Table 2. Extremes among the 102 players with ≥150 chases. Full list in the notebook output.*

Three patterns stand out for a staff:

- **High picks pursue less.** The rank correlation with draft slot is +0.34, so later picks run harder. Two readings fit the data, and the metric alone cannot pick between them. One is role: early-round corners such as Mitchell and Banks play on an island in man coverage, and edge players such as Verse are coached to keep backside contain. The other is effort: a late pick plays for his roster spot. The loaf list is where a coach settles it, play by play.
- **Load costs motor, most of all up front.** Mean `m` for DLs falls from 0.48 in games where they play ≤20 defensive snaps to 0.42 at 55 or more. For DBs the drop is only 0.55 to 0.52. Who plays heavy snaps also differs by role, but the size of the DL drop is a rotation argument.
- **Loafs track the number.** Loaf rate correlates −0.79 with Pursuit%; Mitchell (36% of far chases) and Verse (34%) have the most.

## 7. What it does not do

We test Pursuit% against outcomes as hard as against itself:

- **Same season:** players with higher Pursuit% make more tackles on far chases (r = 0.33 for DBs, 0.35 for DLs).
- **Forward:** Pursuit% from weeks 1 to 9 does **not** significantly predict tackles per snap in weeks 10 to 18. We control for the earlier tackle rate, weight, `vmax` and draft slot (126 player-seasons). ΔR² = 0.008, bootstrap 95% CI [0.000, 0.056], p = 0.24. The in-game-ceiling version does no better (ΔR² 0.011).

Pursuit% is a **process measure**, like a coach's effort grade, not a production forecast. Tackles depend on scheme and the other ten players. We report this rather than search for an outcome that agrees.

## 8. How a team would use it each week

1. **Monday report.** Each rookie's Pursuit% with its band and weekly change, plus his loafs as game and play IDs for the film queue. One script on the in-house tracking feed.
2. **Week 1, not week 9.** The denominator comes from the Combine, so a rookie has a usable number after his first game.
3. **Rotation flag.** A DL whose `m` drops sharply in high-snap games is a candidate for a lighter rotation.
4. **One scale, practice to Sunday.** Practice GPS already reports %max speed; anchoring games to the same tested maximum makes the two comparable.

## Limitations

- **No opponents or ball.** We cannot see a DL locked on a blocker or a corner carrying a receiver downfield. The depth, alignment and end-spot controls absorb part of this, not all of it. A loaf is a play to *watch*, not a verdict.
- **Approximate end spot.** It is rebuilt from text and yards, with lateral position in five lanes. Errors push `d_end` toward the middle bins.
- **`tau` is a group median.** Individual acceleration did not repeat well enough at the Combine to use.
- **Coverage.** Players with no 40 are excluded; only DBs and DLs have enough chases.

## Appendix

All numbers, tables and figures come from one public notebook. It reads only the competition files, runs on CPU in about 4 minutes, and writes `numbers.json`: [Pursuit% notebook](https://www.kaggle.com/code/toukoursin/pursuit-rookie-motor-vs-combine-sprint). Methods: `scipy` curve_fit for the sprint profiles; `statsmodels` OLS and MixedLM; player-cluster bootstrap (400 resamples) for ΔR².
