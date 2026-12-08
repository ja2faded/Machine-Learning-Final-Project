# Predicting MLB Season Wins from the First 40 Games

**DS 3001, Fall 2026 · Team 3**  
Derek Hatherley, Will Morales, Abdullah Rana, and Jackson Gayeski

We tested whether on-base percentage (OBP), slugging percentage (SLG), earned run average (ERA), and run differential from a team's first 40 games could replace early win percentage or improve the forecast when added to it. The analysis covers 2,003 MLB team-seasons from 1940 through 2025. Models predict full-season win percentage, and we report error in wins.

## Project files

- [Analysis notebook](MachineLearningProject.ipynb)
- [Final report (Word)](report/final_report.docx)
- [Final report (PDF)](report/final_report.pdf)
- [Data sources and file locations](data/README.md)
- [Pinned Python dependencies](requirements.txt)

## Main results

| Linear model inputs | Random holdout MAE (wins) | 2010–2025 holdout MAE (wins) |
| --- | ---: | ---: |
| First-40-game win percentage | 6.79 | 6.95 |
| OBP, SLG, ERA, and run differential | 6.83 | 7.01 |
| All five predictors | **6.55** | **6.70** |

The four statistics alone showed no clear improvement over early win percentage. Combining them with early win percentage reduced mean absolute error by 0.24 wins on the random holdout and 0.25 wins on the chronological holdout. For the chronological comparison, the three linear models were trained through 2009 and tested on eligible seasons from 2010 through 2025.

## Reproduce the results

Clone the repository and open its root directory. Use Python 3.12 and keep `gameinfo.zip` in the repository root and `data/teamstats.zip` in `data/`. The notebook reads the archives directly and verifies the SHA-256 hashes of the CSVs inside them.

On macOS or Linux:

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab
```

On Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Open `MachineLearningProject.ipynb`, select the Python kernel for `.venv`, and choose **Restart Kernel and Run All Cells**. The notebook reproduces the data preparation, model comparisons, and paired bootstrap intervals. Once the dependencies are installed, the bundled data allow the notebook to run offline.

## Data source and credit

We used the August 2026 snapshot of the [Retrosheet Daily Logs](https://www.retrosheet.org/downloads/csvdownloads.html), which contains game records and team box scores through the 2025 season.

The information used here was obtained free of charge from and is copyrighted by Retrosheet. Interested parties may contact Retrosheet at 20 Sunset Rd., Newark, DE 19711.
