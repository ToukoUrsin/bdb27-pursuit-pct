# Could He Get There? Grading Pursuit With a Combine Ghost

![Figure 1](figures/fig1_ghost.gif)
*Figure 1. A real 2025 play. Xavier Hutchinson catches the ball 10.3 yd from cornerback Cameron Mitchell (deep coverage). The white circle is Mitchell's ghost: his Combine 40 curve at game speed, released from his spot and speed at the catch, taking an angle. It arrives at 1.8 s. Mitchell runs 48° off a lead line, never gets closer than 4.4 yd, and Hutchinson gains 19 yards after the catch.*

**Summary.** When a rookie receiver catches the ball with a rookie defender on the field, both are tracked. We send a ghost after the carrier's real path, built from nothing but the defender's Combine 40. If the ghost gets there before the play ends, the chase was a **chance**.

1. **In real time, on a held-out season, it foresees who will get close.** With every rule frozen and the models fitted on 2023–24 chases, then scored on 2025: one second after the catch, using only the carrier's path so far, the ghost cuts tackle-prediction error (log-loss) by **4.3% (95% CI 1.7 to 7.0)** against distance, time and the carrier's state at that moment. Its live value is foreseeing, from the catch, whether he will be close: once a model knows where he is at that moment, it adds (all seasons) −0.3% (−1.1 to 0.3).
2. **Graded after the play, chances are where tackles are.** For coverage players, 29.5% of chases are chances, and they hold 76.6% of tackles and assists (46.7% tackle rate, against 6.0%).
3. **The Combine sets the ghost's speed.** Game top speed is 83% of Combine top speed for defensive backs and 74% for linemen. A ghost at that share of his Combine speed is within −0.5 to 0.9% of one built from his earlier NFL games at every career stage (none significant), so it works from week 1.
4. **It measures opportunity, not ability.** On a missed chance it shows why: a worse angle (26° off a lead line, against 15°) and less speed (51% of his Combine curve, against 68%). Neither predicts the next miss: a film queue, not a player grade.

## Why chances

Coaches grade pursuit on film, but a grade needs a denominator: a safety 25 yards away on a 2-second catch-and-tackle had no chance; a corner 8 yards away on a 4-second run after catch did. Can the Combine 40 say which chases were chances?

## 1. The sprint profile

We fit the standard sprint model, `v(t) = vmax·(1 − e^(−(t − t0)/tau))`, to 793 tracked 40s by 418 players. `vmax` is the peak smoothed speed (attempt-to-attempt r = 0.92 for DBs, 0.98 for DLs). `tau`, the acceleration time, repeats at r = 0.56 and 0.63 and is shrunk toward the position median (1.14 s). A stopwatch profile from the 10-yard split is much quicker (`tau` 0.62 s for DBs). Aimed straight at the carrier, the sensor curve predicts tackles better (2.2%, 0.5 to 4.0); with the lead aim below, the two tie.

## 2. True chases

A **true chase** is a regular-season play where a cohort receiver or tight end caught the ball and a cohort defender of the other team was tracked. It runs from the catch to the first tackle, out-of-bounds, touchdown or fumble, and lasts at least 1 s. That leaves **4,563 chases by 179 defenders in 566 games**. His job (rush, man, deep zone or other zone) comes from the league's fields.

## 3. The ghost

The ghost starts at the defender's real position and velocity at the catch. Every 0.1 s it accelerates toward an aim point, `a = (vmax·u − v)/tau`, with `u` pointing at the aim; in a straight line this is exactly the sprint curve. It aims where the carrier will be if he keeps his current velocity (looking ahead at most 1.5 s). Contact means within 1.0 yd. **Chance** uses his Combine top speed × his position's game-to-Combine ratio (0.83 for DBs, 0.74 for DLs) and his position's `tau`, so it needs nothing from his NFL games. The pre-registered ghost ran at full Combine speed straight at him; Table 1 has every version.

## 4. Does it predict tackles?

The outcome is a tackle or assist credited to him, not built by us. The test set is the 3,647 chases whose defender has a tracked 40 and official split (148 defenders, 421 tackles or assists). Logistic regressions are scored by 5-fold cross-validation grouped by defender, with intervals from 2,000 bootstrap resamples of defenders. The baseline uses distance at the catch, chase time, their product and his speed toward the carrier. Ghost models add whether the ghost got there, its time to spare and its closest approach.

![Figure 2](figures/fig2_reach.png)
*Figure 2. Tackle or assist rate, chances against non-chances, within the same distance. Left: in real time, 1.0 s after the catch (2,988 chases). Right: graded after the play.*

In real time, chances hold 83.3% of tackles (9.2% against 2.1%), but at the same distance 1.0 s after the catch they convert alike: the live split is mostly closeness.

| Model (3,647 chases, held-out defenders) | Log-loss | AUC |
|---|---|---|
| Distance, time, closing speed | 0.2185 | 0.914 |
| At the catch only (7 features), no ghost | 0.2085 | 0.916 |
| Pre-registered ghost (position profile, full speed) | 0.2009 | 0.926 |
| Lead ghost, his full Combine speed | 0.1911 | 0.934 |
| **Lead ghost, his Combine × position factor (chance)** | **0.1828** | **0.943** |
| Lead ghost, his Combine × one pooled 0.79 | 0.1851 | 0.940 |
| Lead ghost, his game top speed from earlier games | 0.1829 | 0.942 |
| Lead ghost, his game top speed, full season (uses later games) | 0.1824 | 0.943 |

*Table 1. Tackle prediction. Lower log-loss is better.*

![Figure 3](figures/fig3_ladder.png)
*Figure 3. Left: Combine against game top speed. Right: percent cut in log-loss, 95% intervals; right of zero favours the first named. “Tested on 2025” rows were fitted on 2023–24; the rest use held-out defenders. Blue: significant.*

- **Real time.** Because a chase ends at the first tackle, the full carrier path partly tells the ghost the answer. So we stop the clock 1.0 s after the catch (chases still running then, where he was not yet within 1.5 yd) and the ghost assumes the carrier keeps his velocity: 3.2% (0.7 to 5.8) on all seasons, 4.3% (1.7 to 7.0) on 2025 with frozen rules (1,828 chases). Restarted from his real spot, against a baseline that knows it: −0.3% (−1.1 to 0.3); at the catch, 0.8% (−0.2 to 2.0).
- **Held-out 2025.** The lead aim, the speed factor and the horizon were chosen after the pre-registered run, with all seasons in view, so we froze them, re-estimated the factors from 2023–24 games (0.83 and 0.74), fitted on 2023–24 chases and scored 2,226 chases from 2025: 16.4% (11.6 to 20.8) over the whole play, 13.8% (5.7 to 20.8) for the 41 rookies of 2025.
- **All seasons.** The chance ghost beats distance and time by 16.3% (12.3 to 20.5), 12.3% (7.7 to 17.2) among coverage players; the pre-registered ghost by 8.0% (4.7 to 11.4).
- **Physics.** Capping acceleration and braking at his Combine 3-cone and shuttle binds on 2.2% of chases and changes nothing (−0.6%, −1.3 to 0.1); a 0.5 or 1.5 yd contact radius gives 14.4% or 17.9%. A 0.3 s reaction time before the ghost steers predicts better still (3.3%, 1.1 to 5.4); the frozen definition keeps none.

## 5. Which Combine?

![Figure 4](figures/fig5_prior.png)
*Figure 4. His Combine ghost against a ghost at his game top speed from earlier games only, by his number of earlier plays (under 20: his position's game speed).*

- **Scale it.** Nobody plays at Combine speed (Figure 3): game top speed (99th percentile of his per-play peaks) is 83% of Combine top speed for DBs and 74% for DLs. It carries over strongly for DLs (r = 0.66), weakly for DBs (r = 0.21). At his position's factor the ghost beats full Combine speed by 4.3% (2.2 to 6.5); one pooled factor (0.79) is 1.2% worse (0.0 to 2.4).
- **Against game data.** Against his earlier-game speed the Combine ghost is −0.3% (−2.6 to 1.9) under 200 earlier plays, 0.9% (−0.8 to 2.5) at 200–600 and −0.5% (−1.9 to 1.1) after 600 (negative: game data better). Even full-season game speed, which uses later games, is only 0.2% better (−0.8 to 1.3). None is significant, which bounds the gap rather than proving a tie.
- **The man or the position?** His own Combine ties his position's (0.5%, −0.4 to 1.4), and a braking limit from his own agility drills is no better than his position's (0.1%). The Combine fixes the speed scale; individual differences add little here.

## 6. Where it works, and why chances are missed

![Figure 5](figures/fig4_job.png)
*Figure 5. Left: by job, the share of chases that are chances and, on chances, how often he got within 1.5 yd and made a tackle or assist. Middle and right: clear coverage chances, missed against taken (dashed: medians).*

**Coverage players, not rushers.** In coverage, defenders got within 1.5 yd on 71–79% of chances. Pass rushers did so on 39%; the ghost does not see the lineman holding them. "Got there" ignores who made the tackle.

**Angle and legs.** **Angle error** is the median angle between his run and a lead line on the carrier until he got there, and **speed share** is his peak speed over what his full Combine curve could reach in that time. Of 538 clear coverage chances (0.5 s or more to spare), 96 were missed; both measures exist for 95 of the 96 missed and 334 of the 442 taken. Missed ones had worse angles (43.2% over 30°, against 17.7%) and less speed (median 0.51 against 0.68). Against the nearer of the lead line and the line straight at him, which forgives leverage paths, the gap holds (20° against 13°).

**Styles, not grades.** Adjusted for role, job, distance, time and closing speed, with each player's games split alternately, angle error repeats at r = 0.38 (0.09 to 0.55) and speed share at r = 0.47 (0.23 to 0.65) across 65 players. But neither predicts how often he converts chances in his other games (r = 0.04 and 0.13), "got there more often than expected" does not repeat (r = 0.10), and no Combine drill tracks them (1 nominal hit in 14 tests). They describe how a play was missed, not who will miss the next one.

## 7. How a staff would use it

**Monday film queue.** Coverage chances with 0.5 s or more to spare where he never got within 1.5 yd: 96 plays by 46 defenders, 18% of clear chances, about one per team every 8 games. They cost a median 6 yards after catch (4 when he got there). It is a place to look, not a verdict; we did not check it against film.

![Figure 6](figures/fig6_strip.png)
*Figure 6. Three film-queue plays by corners and safeties with the longest gains (ties broken by more ghost time to spare; Figure 1's play left out), and one chance taken. All 96 are in film_queue.csv.*


## Limitations

- **Rookie against rookie.** Both players must be in the 2023–25 classes: enough for play-level tests, not weekly grades.
- **Added after the pre-registered test** ([pre-registration](https://github.com/ToukoUrsin/bdb27-pursuit-pct/blob/792d75f/upgrade/prereg.md), committed before the first run and quoted verbatim at the top of the notebook): the lead aim, the speed factor, the horizon test and the angle and speed measures, chosen with all seasons in view. The frozen 2025 test refits on 2023–24 but is not blind.
- **No blockers or sideline**, and the 1.5 yd "got there" radius is our choice.

## Appendix

Every number, table and figure comes from one public notebook that reads only the competition files and writes `numbers.json`: [Could He Get There? notebook](https://www.kaggle.com/code/toukoursin/could-he-get-there-a-combine-ghost-on-real-chases). Code: [github.com/ToukoUrsin/bdb27-pursuit-pct](https://github.com/ToukoUrsin/bdb27-pursuit-pct).
