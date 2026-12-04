# CISC7204 Assignment 01 — Data Analysis with Python

Coursework repository for **CISC7204 Data Science and Data Visualization**, University of Macau,
2026–2027 Semester 1.

Cui Hengming · MC651144

Six modules of lab work on tabular data, plus the preliminary project proposal. Every notebook was
executed before submission, so the outputs in the files are the ones produced by the code above
them.

## Contents

| Folder | Notebooks | Topic |
|---|---|---|
| `Module01` | Lab01, Lab02 | Importing a dataset, inspecting dtypes and summary statistics |
| `Module02` | Lab01, Lab02 | Data wrangling: missing values, binning, normalisation, dummy variables |
| `Module03` | Lab01, Lab02 | Exploratory analysis: correlations, pivot tables, groupby, ANOVA |
| `Module04` | Lab01, Lab02 | Model development: simple, multiple and polynomial regression, pipelines |
| `Module05` | Lab01, Lab02 | Model evaluation and refinement: train/test split, cross-validation, ridge, grid search |
| `Module06` | FinalProj, PracticeProj | House sale prices in King County; insurance cost practice project |
| `ProjectProposal` | `air_quality_analysis.ipynb` | Preliminary proposal: economic growth and urban air quality in China |

Each module folder also holds a `screenshots/` subfolder with the Jupyter run used as forum
evidence for that module.

## How to read the work

GitHub renders notebooks with their outputs, so the tables, printed values and charts are visible
without installing anything. Open any `.ipynb` file directly from the file list.

## How to run

The scripts need a recent Python 3 with the usual scientific stack:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels jupyter
```

Start Jupyter from the folder of the module you want to run, not from the repository root, because
the notebooks load their CSV files by relative path:

```bash
cd Module04
jupyter notebook "CISC7204 Assgn01 Module 04 - Lab01 MC651144 Cui Hengming.ipynb"
```

## About the data

The CSV files next to each notebook are the course-provided teaching datasets (auto, laptops, used
cars, laptop pricing, King County house sales, medical insurance). They are small, contain no
personal identifiers, and are kept beside the notebooks so the relative paths still work. The
`ProjectProposal/data` folder is not included; those files are large public downloads and are
described in the proposal itself.

## Note on scope

Module 01 to 05 are guided labs: the analysis steps follow the lab instructions, and the answers,
annotations and interpretations in the notebooks are mine. Module 06 and the proposal are open
tasks. The proposal was later revised into the pair project submitted as Assignment 02 (see the
`cisc7204-assignment-02` repository).
