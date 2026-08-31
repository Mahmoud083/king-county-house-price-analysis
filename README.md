# King County House Price Analysis

A Python data-analysis and regression project using residential property sales from **King County, Washington**. The project explores which housing characteristics are associated with sale price and compares several regression approaches for predicting `price`.

## Project Highlights

- Cleaned missing values in `bedrooms` and `bathrooms`
- Explored house-price relationships with waterfront status, floor count, and living area
- Measured correlations between numeric features and price
- Built simple and multiple linear regression models
- Built a scaling + polynomial-features + linear regression pipeline
- Evaluated Ridge regression on a held-out test set
- Improved test R² with second-order polynomial features + Ridge regression

## Model Results

| Model | R² | Evaluation |
|---|---:|---|
| Simple Linear Regression (`sqft_living`) | 0.493 | Training |
| Multiple Linear Regression | 0.658 | Training |
| Scaled Polynomial Pipeline | 0.751 | Training |
| Ridge Regression (`alpha=0.1`) | 0.648 | Test |
| Polynomial + Ridge Regression | **0.700** | Test |

> Training and test R² values are shown separately because they are not directly comparable measures of generalization.

## Key Findings

- `sqft_living` has the strongest individual linear correlation with price among the examined predictors, at about **0.70**.
- `grade` and `sqft_above` are also strongly associated with higher sale prices.
- Waterfront homes tend to have substantially higher prices, although both groups contain outliers.
- Using multiple features improves model fit compared with a single-feature regression.
- On the held-out test set, adding second-order polynomial features before Ridge regression improves R² from about **0.648** to **0.700**.

## Repository Structure

```text
king-county-house-price-analysis/
├── data/
│   └── housing.csv
├── notebooks/
│   ├── king_county_house_price_analysis.ipynb
│   └── course_assignment_original.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

The polished notebook is `notebooks/king_county_house_price_analysis.ipynb`. The original completed course assignment is retained separately for transparency.

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## How to Run

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install the dependencies:

```bash
pip install -r requirements.txt
```

4. Start Jupyter:

```bash
jupyter notebook
```

5. Open `notebooks/king_county_house_price_analysis.ipynb` and run the cells from top to bottom.

## Dataset and Course Attribution

This project was developed from the **IBM Skills Network – Data Analysis with Python** final-project assignment using its provided King County house-sales dataset. The portfolio notebook reorganizes and documents the analysis while the original completed assignment notebook is retained in the repository.
