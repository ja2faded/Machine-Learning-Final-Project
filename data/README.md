# Project data

The analysis uses two CSV files from the August 2026 snapshot of the [Retrosheet Daily Logs](https://www.retrosheet.org/downloads/csvdownloads.html).

| CSV | Bundled archive | Contents |
| --- | --- | --- |
| `gameinfo.csv` | [`../gameinfo.zip`](../gameinfo.zip) | Game dates, teams, game types, outcomes, and suspended-game information |
| `teamstats.csv` | [`teamstats.zip`](teamstats.zip) | Team-level batting and pitching box scores for each game |

The archives are included in the repository. Keep them at the paths above and run [`MachineLearningProject.ipynb`](../MachineLearningProject.ipynb) from the repository root. The notebook verifies the underlying CSVs and constructs the 2,003-team-season analysis dataset from the game-level records. Use the bundled archives to reproduce the reported results if Retrosheet updates its downloads.

The information used here was obtained free of charge from and is copyrighted by Retrosheet. Interested parties may contact Retrosheet at 20 Sunset Rd., Newark, DE 19711.
