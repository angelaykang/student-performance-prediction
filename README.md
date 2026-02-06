# Student Performance Prediction

Predicts students' final grade (**G3**) from demographic, social, and academic features using scikit-learn.

## Preview

PCA projection of standardized features, colored by final grade (G3):

![PCA scatter](results/pca_scatter.png)

## Repository structure

```
student-performance-prediction/
├── data/
│   └── student-mat.csv
├── notebooks/
│   └── student-performance-prediction.ipynb
├── results/
│   └── pca_scatter.png
├── requirements.txt
└── README.md
```

## Setup

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

From the repo root:

```bash
jupyter notebook
```

Open and run `notebooks/student-performance-prediction.ipynb`. The notebook expects data at `data/student-mat.csv` (relative to repo root when run from `notebooks/`).

## Data

[Student Performance Data Set](https://archive.ics.uci.edu/dataset/320/student+performance) (UCI Machine Learning Repository). The notebook uses `student-mat.csv` (math course, 395 students, 33 attributes). Target: final grade **G3** (0–20).

## Technologies

- Python 3
- pandas, NumPy
- scikit-learn (preprocessing, PCA, Linear Regression, Ridge, Lasso)
- matplotlib
