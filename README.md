# Pursuit%: rookie motor measured against each player's own Combine sprint

Entry to the NFL Big Data Bowl 2027 (Kaggle, Open Track) by Touko Ursin.

- Writeup text: [submission/writeup.md](submission/writeup.md)
- Notebook (runs on Kaggle; reads only the competition data): [notebook/pursuit.ipynb](notebook/pursuit.ipynb). Kaggle copy (made public at submission): https://www.kaggle.com/code/toukoursin/pursuit-rookie-motor-vs-combine-sprint
- Figures and numbers.json from the notebook's final run: [figures/](figures/)

## Reproduce
Open the Kaggle notebook and press "Run All" (CPU, about 5 minutes). With the Kaggle CLI: `kaggle kernels push -p notebook`. It writes `numbers.json`, the source of every number in the writeup, plus the figures and `pursuit_pct_all_players.csv`.

The competition data is licensed CC BY-NC 4.0 and is not copied into this repository.

## What is real
Every number comes from the 2023 to 2025 regular-season tracking and Combine tracking files in the competition dataset. Nothing is simulated. The game data tracks no ball, ball carrier or blockers, so the end spot of each play is rebuilt from the play text and yards gained. The writeup states this limit.
