# Could He Get There? Grading Pursuit With a Combine Ghost

![Figure 1](figures/fig1_ghost.gif)
*Figure 1. A real 2025 play. Xavier Hutchinson catches the ball 10.3 yd from cornerback Cameron Mitchell (deep coverage). The white circle is Mitchell's ghost: his Combine 40 curve at game speed, released from his spot and speed at the catch, taking an angle. It arrives at 1.8 s. Mitchell runs 48° off a lead line, never gets closer than 4.4 yd, and Hutchinson gains 19 yards after the catch.*

**Summary.** When a receiver from the 2023–25 Combine classes catches the ball with a defender from those classes on the field, both are tracked. We send a ghost after the carrier: the defender's Combine 40 sprint curve, scaled to game speed by one factor per position. If the ghost gets there before the play ends, the chase was a **chance**.

1. **Graded after the play, chances are where tackles are.** For coverage players, 29.5% of chases are chances, and they hold 76.6% of tackles and assists (46.7% tackle rate, against 6.0%). Added to a model that already knows where the carrier went, the ghost cuts tackle-prediction error (log-loss) by **7.2% (95% CI 4.4 to 10.0)** in a logistic model and 4.6% (2.5 to 6.8) in a spline; with boosted trees, 2.4% (−0.8 to 5.7), not significant.
2. **Live, it forecasts closeness and no more.** On held-out 2025 (rules frozen, fitted on 2023–24), one second after the catch the ghost cuts error by 4.3% (1.7 to 7.0) for a logistic model that sees only the carrier. Across all seasons it adds 2.3% (0.5 to 4.2) to a spline, and nothing to boosted trees (−1.1% (−4.1 to 1.6)) or to a model that also sees where the defender is (−0.3% (−1.1 to 0.3)).
3. **The Combine sets the speed scale, by position.** Game top speed is 83% of Combine top speed for defensive backs and 74% for linemen (factors from games). At that share his Combine ghost tracks one built from his own earlier NFL games at every career stage (point differences −0.5 to 0.9%, none significant), but his own Combine is no better than his position's.
4. **It measures opportunity, not ability.** On a missed chance it shows why: a worse angle (26° off a lead line, against 15°) and less speed (61% of what his game-speed curve could reach, against 78%). Neither predicts the next miss: a film queue, not a player grade.

## Why chances

Coaches grade pursuit on film, but a grade needs a denominator: a safety 25 yards away on a 2-second catch-and-tackle had no chance; a corner 8 yards away on a 4-second run after catch did. Can the Combine 40 say which chases were chances?

## 1. The sprint profile

We fit the standard sprint model, `v(t) = vmax·(1 − e^(−(t − t0)/tau))`, to 793 tracked 40s by 418 players. `vmax` is the peak smoothed speed (attempt-to-attempt r = 0.92 for DBs, 0.98 for DLs). `tau`, the acceleration time, repeats at r = 0.56 and 0.63 and is shrunk toward the position median (1.14 s). A stopwatch profile from the 10-yard split ties it under the lead aim.

## 2. True chases

The **cohort** is players from the 2023–25 Combine classes. A **true chase** is a regular-season play where a cohort receiver or tight end caught the ball and a cohort defender of the other team was tracked. It runs from the catch to the first tackle, out-of-bounds, touchdown or fumble, and lasts at least 1 s. That leaves **4,563 chases by 179 defenders in 566 games**. His job (rush, man, deep zone or other zone) comes from the league's fields.

## 3. The ghost

The ghost starts at the defender's real position and velocity at the catch. Every 0.1 s it accelerates toward an aim point, `a = (vmax·u − v)/tau`, with `u` pointing at the aim; in a straight line this is exactly the sprint curve. It aims along the **lead line**: at where the carrier will be if he keeps his current velocity (looking ahead at most 1.5 s). Contact means within 1.0 yd. **Chance** uses his Combine top speed × his position's game-to-Combine ratio (0.83 for DBs, 0.74 for DLs) and his position's `tau`, so it needs nothing from his own NFL games. The pre-registered ghost used his position's median Combine curve at full speed, aimed at where the carrier is now; Figure 3 compares the versions.

## 4. Does it predict tackles?

The outcome is a tackle or assist credited to him, not built by us. The test set is the 3,647 chases whose defender has a tracked 40 and official split (148 defenders, 421 tackles or assists). Logistic regressions are scored by 5-fold cross-validation grouped by defender, with intervals from 2,000 bootstrap resamples of defenders. The baseline uses distance at the catch, chase time, their product and his speed toward the carrier. Ghost models add whether the ghost got there, its time to spare and its closest approach.

![Figure 2](figures/fig2_reach.png)
*Figure 2. Tackle or assist rate, chances against non-chances, within the same distance. Left: in real time, 1.0 s after the catch (2,988 chases). Right: graded after the play. Bars: 95% intervals.*

In real time, chances hold 83.3% of tackles, but at the same distance they convert alike: the live split is mostly closeness.

| Model, 2,988 chases still running 1.0 s after the catch (real time) | Log-loss | AUC |
|---|---|---|
| Logistic: distance, time, carrier only | 0.1785 | 0.846 |
| Logistic + ghost | 0.1727 | 0.859 |
| Spline | 0.1726 | 0.853 |
| Spline + ghost | 0.1686 | 0.865 |
| Boosted trees | 0.1704 | 0.861 |
| Boosted trees + ghost | 0.1723 | 0.861 |
| Logistic that also sees the defender | 0.1481 | 0.906 |
| Same + ghost restarted from his spot | 0.1486 | 0.905 |

*Table 1. Real time: tackle prediction 1.0 s after the catch, held-out defenders, all seasons. Lower log-loss is better.*

| Model, 3,647 chases graded after the play (reads where the carrier went) | Log-loss | AUC |
|---|---|---|
| Distance, time, closing speed | 0.2185 | 0.914 |
| Pre-registered ghost | 0.2009 | 0.926 |
| Chance ghost | 0.1828 | 0.943 |
| Distance, time + carrier-path geometry | 0.1866 | 0.944 |
| Geometry + chance ghost | 0.1732 | 0.952 |
| Geometry, boosted trees | 0.1662 | 0.955 |
| Geometry + chance ghost, boosted trees | 0.1621 | 0.957 |

*Table 2. After the play, held-out defenders. Geometry: where the carrier ended up relative to the defender, his path length and their closest pass.*

![Figure 3](figures/fig3_ladder.png)
*Figure 3. Left: Combine against game top speed (solid: median ratio; dotted: least-squares fit). Right: percent cut in log-loss, 95% intervals; right of zero favours the first named. Hatched rows read the carrier path to the end of the play. “Tested on 2025” rows were fitted on 2023–24; the rest use held-out defenders. Blue: significant.*

- **Real time.** Because a chase ends at the first tackle, the full carrier path partly tells the ghost the answer. So we stop the clock 1.0 s after the catch (chases still running then, where he was not yet within 1.5 yd) and the ghost assumes the carrier keeps his velocity: 3.2% (0.7 to 5.8) on all seasons, 4.3% (1.7 to 7.0) on 2025 with frozen rules (1,828 chases).
- **Held-out 2025.** With the lead aim, factor and horizon frozen and the factors re-estimated from 2023–24 (0.83 and 0.74), the whole-play gain on 2,226 chases from 2025 is 16.4% (11.6 to 20.8), 13.8% (5.7 to 20.8) for its 41 rookies.
- **After the play, much of the gain is the carrier's path.** The chance ghost beats distance and time by 16.3% (12.3 to 20.5), but plain geometry of the carrier's path ties it (2.0%, −2.4 to 6.3).
- **Physics.** Capping acceleration and braking at his 3-cone and shuttle changes nothing (−0.6%, −1.3 to 0.1). A 0.3 s reaction delay predicts better (3.3%, 1.1 to 5.4); the frozen ghost has none.

## 5. Which Combine?

![Figure 4](figures/fig5_prior.png)
*Figure 4. His Combine ghost against a ghost at his game top speed from earlier games only, by his number of earlier plays (under 20: his position's game speed).*

- **Scale it.** Game speed sits well below Combine speed (Figure 3): game top speed (99th percentile of his per-play peaks) is 83% of Combine top speed for DBs and 74% for DLs. It carries over strongly for DLs (r = 0.66), weakly for DBs (r = 0.21). At his position's factor the ghost beats full Combine speed by 4.3% (2.2 to 6.5); one pooled factor (0.79) is 1.2% worse (0.0 to 2.4).
- **Against game data.** Against his earlier-game speed the Combine ghost is −0.3% (−2.6 to 1.9) under 200 earlier plays, 0.9% (−0.8 to 2.5) at 200–600 and −0.5% (−1.9 to 1.1) after 600 (negative: game data better). None is significant, which bounds the gap rather than proving a tie.
- **The man or the position?** His own Combine ties his position's (0.5%, −0.4 to 1.4), and a braking limit from his own agility drills is no better than his position's (0.1%). The Combine fixes the speed scale; individual differences add little here.

## 6. Where it works, and why chances are missed

![Figure 5](figures/fig4_job.png)
*Figure 5. Left: by job, the share of chases that are chances and, on chances, how often he got within 1.5 yd and made a tackle or assist. Middle and right: clear coverage chances, missed against taken (dashed: medians).*

**Coverage players, not rushers.** In coverage, defenders got within 1.5 yd on 71–79% of chances. Pass rushers did so on 39%; the ghost does not model blockers. "Got there" ignores who made the tackle.

**Angle and legs.** **Angle error** is the median angle between his run and a lead line on the carrier until he got there, and **speed share** is his peak speed over what his game-speed curve could reach in that time. Of 538 clear coverage chances (0.5 s or more to spare), 96 were missed (angle and speed are measurable on 95 of them and 334 of the 442 taken). Missed ones had worse angles (43.2% over 30°, against 17.7%) and less speed (median 0.61 against 0.78).

**Styles, not grades.** Adjusted for role, job, distance, time and closing speed, with his games split alternately, angle error repeats at r = 0.38 (0.09 to 0.55) and speed share at r = 0.51 (0.27 to 0.69) across 65 players. But neither predicts how often he converts chances in his other games (r = 0.04 and 0.13), and no Combine drill tracks them (1 nominal hit in 14 tests).

## 7. How a staff would use it

**Monday film queue.** Coverage chances with 0.5 s or more to spare where he never got within 1.5 yd: 96 chases on 92 plays by 46 defenders, 18% of clear chances, one per 7.6 team-games with a cohort chase (732 team-games). They cost a median 6 yards after catch (4 when he got there). It is a place to look, not a verdict; we did not check it against film.

![Figure 6](figures/fig6_strip.png)
*Figure 6. The three film-queue plays by corners and safeties with the longest gains (ties broken by ghost time to spare; Figure 1's play left out), and one chance taken. All 96 are in film_queue.csv.*


## Limitations

- **Narrow cohort.** Both players must be in the 2023–25 Combine classes: enough for play-level tests, not weekly grades.
- **Added after the pre-registered test** ([pre-registration](https://github.com/ToukoUrsin/bdb27-pursuit-pct/blob/792d75f/upgrade/prereg.md), committed before the first run): the lead aim, the speed factor, the horizon test and the angle and speed measures, chosen with all seasons in view. The frozen 2025 test refits on 2023–24 but is not blind.
- **No blockers or sideline**, and the 1.5 yd "got there" radius is our choice.

## Appendix

Every number, table and figure comes from one public notebook that reads only the competition files and writes `numbers.json`: [Could He Get There? notebook](https://www.kaggle.com/code/toukoursin/could-he-get-there-a-combine-ghost-on-real-chases). Code: [github.com/ToukoUrsin/bdb27-pursuit-pct](https://github.com/ToukoUrsin/bdb27-pursuit-pct).
