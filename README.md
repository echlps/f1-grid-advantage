# Does the grid position decide the race outcome?

*Project Advanced Math at VUB, Andrii Shavuliak*

## Website
https://echlps.github.io/f1-grid-advantage/

## Research question:
How strongly does starting position predict the race result in Formula 1, and has this changed between the hybrid era (2014-2021) and the ground-effect era (2022-2024)?

## Expectations: 
The 2022 regulations introduced "ground effect" cars, designed to make following
and overtaking easier. If they worked, starting position should matter less after 2022.

## Data
https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020)

**Source:** 'Formula 1 World Championship (1950-2024)' dataset by Rohan Rao, downloaded from Kaggle.

**Files used** (in the 'data/' folder):
- 'results.csv': one row per driver per race. Contains the grid position and the finishing position of drivers.
- 'races.csv': one row per race. Used for the date of each race.

The two files are joined on the column 'raceId', because 'results.csv' does not contain the year, and the year is needed to select the seasons and split them into eras.

**Seasons:** 2014 to 2024, split into two eras:
- Hybrid£: 2014 to 2021
- Ground effect: 2022 to 2024

**Cleaning:**
- Removed rows where grid = 0, because it means a pit-lane start, not a real grid position.
- Missing values are written as '\N' in the files. For drivers who did not finish, the finishing position is missing. These drivers are excluded from the linear regression but included in the logistic regression, where a DNF counts as 'no podium'.

## Analyses

1. **Linear regression**: finishing position = intercept + slope * grid position, fitted separately for each era. (finishers only)
Answers: among drivers who finish, how many finishing places does each grid place(starting position) costs on average?

2. **Logistic regression**: probability of a podium (top 3) given grid position, fitted separately for each era. 
Answers: how does the chance of a podium change with each grid place further back?
All starters are included: a DNF counts as 'no podium'(0).
Outputs: odds ratio (each grid place back multiplies the odds of a podium by this estimated number)

## Main findings

1. **Linear regression:** among drivers who finish, each grid place further back costs about 0.65 finishing places on average. Grid position explains about 55% of the variation in finishing position.

2. **Logistic regression:** starting on pole gives about a 72-74% chance of a podium, grid 5 about 27%, and grid 10 only 3%. Each grid place further back multiplies the odds of a podium by about 0.6 (a 40% cut).

3. **Era Comparison:** the two eras are almost identical (slope 0.64 vs 0.67, odds ratio 0.60 vs 0.62). The 2022 regulations did not noticeably change how strongly the starting grid predicts the result. 

## Limitations

- **Prediction, not cause.** Grid position is not random: the fastest cars qualify at the front. So the models show how strongly the grid *predicts* the result, but cannot separate the advantage of the starting position itself from simply having the fastest car.

- **Less data after 2022.** Only 3 seasons, against 8 seasons of previous era.

## Repository structure
```
data/             raw Kaggle files: results.csv, races.csv
figures/          figures as PDF: fig1_linear.pdf, fig2_logistic.pdf
docs/             website: index.html + figures as PNG (served by GitHub Pages)
analysis.ipynb    all code: data loading, cleaning, both regressions, both figures
requirements.txt  Python packages and versions needed to run the notebook
.gitignore        files Git should not upload (the virtual environment)
README.md         this file

## How to reproduce

Requires Python 3.13 and Git.

```
git clone https://github.com/echlps/f1-grid-advantage.git
cd f1-grid-advantage
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m notebook
```

Open `analysis.ipynb` and run all cells (Kernel → Restart Kernel and Run All Cells).
The figures are saved to `figures/` (PDF) and `docs/` (PNG).

