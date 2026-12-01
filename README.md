# Predicting MLB season wins after 40 games

Can on-base percentage (OBP), slugging percentage (SLG), earned run average (ERA), and run differential improve forecasts of final-season wins? The four statistics alone produced slightly higher errors than first-40-game win percentage. Combining all five predictors reduced mean absolute error by about a quarter of a win on both holdouts.

| Linear model inputs | Random holdout MAE | 2010–2025 holdout MAE |
| --- | ---: | ---: |
| First-40-game win percentage | 6.79 wins | 6.95 wins |
| OBP, SLG, ERA, and run differential | 6.83 wins | 7.01 wins |
| All five predictors | 6.55 wins | 6.70 wins |

See [the notebook](MachineLearningProject.ipynb) for the data preparation, seven model specifications, validation, limitations, and AI disclosure.

## Reproduce the results

Keep `gameinfo.zip` in the repository root and `data/teamstats.zip` under `data/`. The notebook reads both archives directly and checks the SHA-256 hashes of the underlying CSVs. Once the packages are installed, the run can proceed offline using those archives.

From the repository root, run the following commands with Python 3.12.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows PowerShell, use `py -3.12 -m venv .venv` to create the environment and `.\.venv\Scripts\Activate.ps1` to activate it. Open `MachineLearningProject.ipynb`, select the environment's Python kernel, and choose **Restart Kernel and Run All Cells**.

## Data source

The project uses the August 2026 snapshot of the [Retrosheet daily logs](https://www.retrosheet.org/downloads/csvdownloads.html), which provides game records and team box scores through 2025.

The information used here was obtained free of charge from and is copyrighted by Retrosheet. Interested parties may contact Retrosheet at 20 Sunset Rd., Newark, DE 19711.
