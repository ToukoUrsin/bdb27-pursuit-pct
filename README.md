# Could He Get There? A Combine ghost on real chases

Entry to the NFL Big Data Bowl 2027 (Kaggle, Open Track) by Touko Ursin.

- Writeup text: [submission/writeup.md](submission/writeup.md)
- Notebook (runs on Kaggle; reads only the competition data): [notebook/reach.ipynb](notebook/reach.ipynb). Public Kaggle notebook: https://www.kaggle.com/code/toukoursin/could-he-get-there-a-combine-ghost-on-real-chases
- Figures, numbers.json and film_queue.csv from the notebook's final run: [figures/](figures/)
- Pre-registration, committed before the first run: [upgrade/prereg.md](upgrade/prereg.md) (commit 792d75f)

## Reproduce
Open the Kaggle notebook and press "Run All" (CPU, a few minutes). With the Kaggle CLI: `kaggle kernels push -p notebook`. It writes `numbers.json`, the source of every number in the writeup, plus the figures, `film_queue.csv` and the scored chases.

The competition data is licensed CC BY-NC 4.0 and is not copied into this repository.

## What is real
Every number comes from the 2023 to 2025 regular-season tracking and Combine tracking files in the competition dataset. Nothing is simulated except the ghost itself, which is a physics model driven by each defender's tracked Combine 40. The outcome it predicts (a tackle or assist) is the league's own credit, not a label we made.

## Earlier version
The first submitted entry, "Pursuit%: rookie motor measured against each player's own Combine sprint", is kept in [v1-pursuit/](v1-pursuit/) and at tag `v1-pursuit`.
