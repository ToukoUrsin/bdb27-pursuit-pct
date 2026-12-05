# Pursuit%: Motor Measured Against Each Player's Own Combine Sprint

**Summary.** Each player's tracked Combine 40 gives him a sprint profile: a top speed and an acceleration time. We use it to score 57,735 regular-season chases by 155 young DBs and DLs. Three findings:

1. **Combine top speed is a ceiling, and it carries into games.** No chase peak exceeds it. A season's 99th-percentile play reaches a median 84% (DB) and 74% (DL) of it, and a faster 40 means a faster game top speed in both groups.
2. **Pursuit%** is a player's peak closing speed on a chase as a share of the speed his Combine profile could reach, after adjusting for the situation. Role means are equal, and its split-half reliability is 0.77.
3. **Honest limits.** Raw closing speed and a stopwatch 40 do as well. It forecasts neither tackles nor snaps, is a season number, and was not checked on film.

## Why this metric

Coaches grade pursuit: when the ball went away, did he run to it? Sports scientists measure effort against each player's *own* tested top speed. A 7 yd/s (14 mph) chase is a sprint for a nose tackle and a jog for a corner.

## 1. The Combine sprint profile

We fit the mono-exponential sprint model, `v(t) = vmax·(1 − e^(−(t − t0)/tau))`, to 793 tracked 40s by 418 players (Figure 1), with `vmax` fixed rather than jointly fitted:

- **`vmax`** is the attempt's peak smoothed speed. It repeats at r = 0.92 (DB) and 0.98 (DL); we keep each player's best.
- **`tau`** and `t0` are least-squares fits, averaged over attempts. `tau` repeats at r = 0.56 (DB) and 0.63 (DL) but barely tracks the official 10-yard split (r = 0.12, 0.02). It is shrunk toward the group median (1.14 s) in proportion to its repeatability.

Together they give a **reachable speed**: starting at `v0` toward the play, with `T` seconds, `reach = vmax − (vmax − v0)·e^(−T/tau)`. A player moving away from the play starts at `v0 = 0` with no braking cost, so his reach is generous.

![Figure 1](figures/fig1_profile.png)
*Figure 1. Left: one median-speed DB's tracked 40 (dots) and the fitted profile. Right: reachable speed by chase length for the median DB and DL profiles.*

## 2. Chases, and what the situation demands

A **chase** runs from the moment a ball carrier has the ball (handoff, catch or scramble) to the end of the play, for every tracked DB or DL of the 2023–25 draft classes, if it lasts 1 s or more. That gives 57,735 regular-season chases by 78 DBs and 77 DLs. No-plays, two-point tries, kneels, and plays with an accepted penalty, fumble or lateral (1,589 chases) are dropped.

**The game data has no ball, carrier or blockers**, so we rebuild an approximate **end spot** from the line of scrimmage, the yards gained and the play-text direction ("left end", "short right"). For each chase:
- **Closing speed** is the player's tracked speed times the cosine between his direction of travel and the line to the end spot, frame by frame. Running away counts as negative and sideways as zero, and it never exceeds his speed. Its peak over the chase is the numerator.
- **m = peak closing speed / reach**, with `v0` his speed toward the end spot at the start.

A situation model (OLS, in-sample R² = 0.41) removes what is not the player:
- alignment × play type;
- **his job**: on pass plays, pass rush (get-off or blitz, checked first), man, deep zone or underneath zone; on runs, "run" (DLs: 9,244 pass-rush, 14,856 run chases);
- team man or zone;
- **front side, back side or middle** of the play;
- his heading at the start;
- `d_end` × chase time, plus required speed as a share of his own `vmax`;
- yards, snap depth, down, quarter, season, garbage time;
- **a linear `vmax` term within each position group**.

Some controls (yards, chase time, `d_end`) depend on how the play ended, which the defender can influence, so some real pursuit may be adjusted away. We split the residuals into player, game-within-player and chase variance components (7.74 / 3.78 / 258 pts²). **Pursuit%** is the empirical-Bayes player estimate on the scale of m (league mean 32.7%). Its standard error allows for chases within a game being correlated.

## 3. Does the Combine anchor earn its place?

We built six versions, all through the same situation model. Reliability compares alternating games in each player's own order (116 players). Cold start: a player's first 20 chases of a season predict version D on his remaining chases. D is the target because no other version is built from it. Forward tests: weeks 1–9 predict tackles per snap in weeks 10–18, and season *s* predicts snaps in *s+1*, beyond the earlier value, weight, `vmax` and draft slot.

![Figure 2](figures/fig2_validation.png)
*Figure 2. Left: split-half reliability of six versions (95% player-bootstrap CI). Middle: each player-season's top game speed (99th percentile of per-play peaks, all defensive snaps) against Combine `vmax`; the dashed line is equality. Right: Pursuit% against `vmax` within group.*

| Version | Split-half r [95% CI] | Cold start, 20 chases | Tackles/snap ΔR² | Next-season snaps ΔR² |
|---|---|---|---|---|
| **A. Pursuit%**: closing speed / own reach | 0.77 [0.68, 0.85] | 0.22 | 0.008 (p 0.26) | 0.001 (p 0.65) |
| P. peak speed in any direction / own reach | 0.82 [0.76, 0.88] | 0.32 | 0.010 (p 0.20) | 0.011 (p 0.19) |
| B. closing / group-median profile | 0.78 [0.69, 0.86] | 0.23 | n/a | n/a |
| C. closing / profile from stopwatch 40 | 0.78 [0.68, 0.85] | 0.22 | 0.009 (p 0.23) | 0.001 (p 0.68) |
| D. closing / in-game ceiling | 0.58 [0.45, 0.70] | 0.15 | 0.011 (p 0.18) | 0.000 (p 0.87) |
| E. raw closing speed, no denominator | 0.79 [0.70, 0.85] | 0.22 | 0.007 (p 0.28) | 0.002 (p 0.61) |

*Table 1. Six versions on four tests. CIs from player-cluster bootstraps; forward-test p-values from OLS.*

- **The Combine denominator adds nothing measurable.** Raw closing speed (E) ties Pursuit% on every test (A − E reliability: −0.033 to 0.009). A group-median profile (B) is slightly *more* reliable than each player's own (A − B: −0.021 to −0.001), and a stopwatch 40 (C) matches the tracked one. The only version it beats is an in-game ceiling (D), by 0.12 to 0.27. What the Combine adds is interpretation: m reads as a share of what this player could reach.
- **Peak speed in any direction (P) is at least as repeatable (A − P: −0.14 to 0.02) but is not pursuit:** it correlates 0.44 with peak closing speed and credits momentum from a rush or drop.
- **It is not a production forecast.** No version adds significantly to forward tackles or next-season snaps. Over the same games, a player's tackle rate on far chases correlates with Pursuit% at r = 0.10 (DB) and 0.26 (DL).

**What the Combine tells scouts.** No chase peak exceeded the player's Combine top speed (highest 96%), though 2 of 205 player-seasons had one play faster than it. A player's fastest chases reach a median 72% (DB) and 65% (DL) of it, and his 99th-percentile play 84% and 74%. A faster 40 shows up on Sundays in both groups: +0.43 yd/s per yd/s for DBs [0.21, 0.66] and +0.51 for DLs [0.24, 0.78], adjusted for weight, with CIs clustered by player. (DL `vmax` and weight correlate at −0.80; the raw DL slope is 0.72.)

## 4. What it shows

Among the 110 players with 100+ chases, role means are equal: 33.0 (CB), 33.1 (S), 33.6 (EDGE), 33.7 (IDL). It is not fully neutral, though. It rises with `vmax` for DBs (r = 0.24; DL −0.07), later DL picks score higher (Spearman 0.29), and first-round picks average 31.6 against 33.5 for everyone else (12 and 98 players). So we rank within role:

| Role | Highest Pursuit% (±90%) | Lowest Pursuit% (±90%) |
|---|---|---|
| CB | Darrell Luter 39.8 ±1.9; Kelee Ringo 36.9 ±1.4 | Josh Newton 26.7 ±1.3; Quinyon Mitchell 26.5 ±1.0 |
| S | Malaki Starks 37.3 ±1.3; Cole Bishop 36.7 ±1.1 | Kaevon Merriweather 30.5 ±1.7; Jordan Battle 30.3 ±0.9 |
| EDGE | Marshawn Kneeland 37.7 ±1.7; Robert Beal 37.6 ±1.8 | Jalen Redmond 28.2 ±1.1; Jared Verse 26.2 ±1.0 |
| IDL | Leonard Taylor 37.1 ±1.7; Keondre Coburn 35.6 ±2.0 | Keeanu Benton 29.9 ±0.9; Byron Murphy 29.8 ±1.1 |

*Table 2. Extremes among the 98 players with 150+ chases. Full list: `pursuit_pct_all_players.csv`.*

- **Usage remains for DLs.** DLs who chase more per game score lower (Spearman −0.57; DB −0.02). Game-level snap load explains little: *within* a player, heavy-snap games (45+) score only 0.4 points below light ones (≤25) for DLs and 1.2 for DBs. Fatigue within a game was not tested. The usage gap may be role duties our fields do not see, or real; we cannot tell which.

## 5. The Combine ghost and the film queue

![Figure 3](figures/fig3_combine_ghost.png)
*Figure 3. Isaiah McGuire (DE), two far chases on runs to his side, frozen at 60% of the ghost's arrival time. Square: start. Solid: path so far; faint: the rest. Hollow circle: his Combine ghost, which runs straight at the rebuilt end spot (×) at the speed his own profile allows from his starting speed. The notebook output has the animation.*

On the left, the run ended 14.7 yards away. He closed at 5.9 of a reachable 10.1 yd/s (m = 0.58) and finished 2.7 yards from the spot. On the right, a 7-yard run ended 10 yards away. His ghost arrives in 1.9 s. Over 3.0 s his closing speed peaked at 0.2 yd/s; he finished 11.8 yards away (m = 0.02). He moved at up to 5 yd/s, but not toward that spot; only film can say whether the play or the rebuild is wrong.

**Flagged chases.** A flagged chase is a far front-side chase (10–30 yd, ≥2.5 s, play to his side, not a pass rush) in the bottom 10% of situation-adjusted residuals: 401 of 4,003. They are exported with game and play IDs (`flagged_chases.csv`). A player's flag rate repeats only at split-half r = 0.18 (42 players). A flag is an unverified candidate for film, not a verdict.

## 6. Season, not week

![Figure 4](figures/fig4_weekly.png)
*Figure 4. Pursuit% over each player's last four games within a season, with 90% bands, for a DB and a DL with among the most games in the data.*

A player has a median of 18 chases per game. One game gives a standard error of 4.26 points, against a player SD of 2.78. Four games give 2.13 and eight give 1.50. A change between two 4-game windows must exceed **5.90 points** to be real, which is more than two player SDs, and most swings in Figure 4 stay inside it. Pursuit% is a season trait for scouting and roster review.

## Limitations

- **No opponents or ball.** A DL locked on a blocker or a corner carrying a receiver is invisible.
- **Approximate end spot.** It is rebuilt from text and yards, with five lateral lanes and no hash. It sets the closing direction, `d_end` and the flags. Its error was not measured.
- **Role.** Assignment fields cover pass plays only. On runs, role comes from alignment.
- **Validity.** No film or coach grade was checked against Pursuit% or the flags.
- **Coverage.** Players without a tracked 40 are excluded; version C's stopwatch mapping was fit on these same players.

## Appendix

Every number, table and figure comes from one public notebook that reads only the competition files, runs on CPU in about 5 minutes and writes `numbers.json`: [Pursuit% notebook](https://www.kaggle.com/code/toukoursin/pursuit-rookie-motor-vs-combine-sprint). Bootstraps: 1,000 for reliability and cold start, 500 for forward tests.
