# Heart Disease Analysis — Pandas Data Analysis (Module 7)

A Jupyter notebook exercise that uses **pandas** to explore, clean, and filter the
[Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset?select=heart.csv)
from Kaggle.

## Contents

- `Heart_Disease_Analysis.ipynb` — the notebook, organized into 5 questions:
  1. **Dataset Loading and Initial Exploration** — `head()`, `tail()`, `shape`
  2. **Dataset Structure and Missing Value Analysis** — column names, `info()`, null counts
  3. **Categorical Data Analysis** — heart disease distribution (`target`), gender distribution (`sex`)
  4. **Data Selection Using `iloc`** — row/column slicing by position
  5. **Data Filtering Using Conditions** — boolean filtering (age, cholesterol, disease status)

## Dataset

This repo does **not** include the dataset (`heart.csv`) — it must be downloaded separately:

1. Download `heart.csv` from the
   [Kaggle Heart Disease Dataset](https://www.kaggle.com/datasets/johnsmith88/heart-disease-dataset?select=heart.csv)
   page (a free Kaggle account is required).
2. Place `heart.csv` in the same folder as the notebook, **or** update the `file_path`
   variable in the first code cell to point to wherever you saved it.

## Requirements

- Python 3
- [pandas](https://pandas.pydata.org/)
- Jupyter (Notebook or Lab)

Install with:

```bash
pip install pandas jupyter
```

## Usage

```bash
jupyter notebook Heart_Disease_Analysis.ipynb
```

Then run all cells from top to bottom. The first cell loads `heart.csv` into a DataFrame
(`df`), which every later question builds on.

## Dataset Columns (as used in the notebook)

| Column | Meaning |
|---|---|
| `age` | Age of the patient |
| `sex` | Sex (1 = male, 0 = female) |
| `chol` | Serum cholesterol (mg/dl) |
| `target` | Heart disease diagnosis (1 = disease, 0 = no disease) |

(Other standard columns from the dataset, such as `cp`, `trestbps`, `thalach`, etc., are present
in `heart.csv` but not individually broken out here — see `df.info()` in Question 2 for the
full list.)

## License

Educational exercise notebook. The dataset itself is subject to its own license/terms on Kaggle.
