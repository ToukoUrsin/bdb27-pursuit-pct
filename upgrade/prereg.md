# Pre-registration (written 2026-12-06 before the test kernel first runs)
Question: does each defender's own tracked Combine 40 profile tell us, play by play, whether he gets to the ball carrier, better than (a) distance and time alone, (b) a position-generic profile, (c) a stopwatch profile fitted from his official 10-yard split and 40 time?

Sample: regular-season plays where a cohort receiver (WR/TE) caught a pass and at least one cohort defender (DB/DL) of the other team was tracked; chase = catch frame to the carrier's first tackle / out_of_bounds / touchdown / fumble event; chase >= 1.0 s; defender tracked on >= 80% of chase frames; defender has a tracked 40 AND an official 10-yd split and 40 (primary test set). Plays with enforced penalties, laterals or fumbles dropped.

Ghost (causal: uses only what the defender could see at each moment): starts at the defender's real position and velocity at the catch; each 0.1 s it accelerates toward the carrier's current position with a = (vmax*u - v)/tau (u = unit vector to the carrier), which reproduces the mono-exponential sprint in a straight line. Contact = within 1.0 yd. Features: reached (0/1), time to contact (capped at chase length), closest approach.

Outcome (label we did not make): tackle or assist credited to the defender on the play (player_play).

Models (logistic regression, play level), 5-fold CV grouped by defender:
- M0: log distance at catch, log chase time, their product, defender speed toward carrier at catch.
- M1: M0 + ghost features with the position-group median tracked profile.
- M2: M0 + ghost features with his stopwatch profile (vmax, tau solved from official 10-yd split and 40).
- M3: M0 + ghost features with his tracked profile (best-attempt vmax, fitted tau shrunk to group median by repeatability).
Primary metric: mean CV log-loss per play. Differences M0-M1, M1-M3, M2-M3 with 95% CIs from 2,000 bootstrap resamples of defenders. Claim "beats" only if the CI excludes zero. Secondary: AUC; the same on chases decided by a margin under 0.5 s.

Player metric (secondary): tackles on chases minus expected from M1 (reach-adjusted tackles over expected per 10 reachable chases); split-half by alternating games; correlation with chases per game and draft pick reported.
End-spot check: on run plays where a cohort defender is credited with the solo tackle, his position at the tackle event = true end spot; report error of the old rebuilt spot (x from line of scrimmage + yards, y from play-text lane).
