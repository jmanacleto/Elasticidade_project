> *English README for recruiters & ATS — Análise exploratória de elasticidade de preço e market share.*

# Price Elasticity & Market Share Exploratory Analysis

An exploratory and visual data analysis notebook (`main-elasticidade1.ipynb`) examining how average price, sales volume, and price index relate to market share across regions, products, and time periods.

---

## Problem

Understanding price sensitivity across multiple regions and product lines requires checking distribution shifts, regional outliers, and temporal alignment between training and evaluation datasets before fitting pricing models.

## Solution & Scope

- **Descriptive & Distribution Analysis:** Summary statistics, regional boxplots, and scatterplots comparing average price against market share (sized by sales volume).
- **Correlation & Temporal Checks:** Correlation matrix across numerical features and temporal coverage comparison between `base_para_elasticidades.xlsx` and `base_teste.xlsx`.
- **Standardization:** Normalizes region names for consistent grouping.

## Stack

- **Python 3** · **Pandas** · **Matplotlib** · **Seaborn** · **openpyxl** · **Jupyter Notebook**

## How to Run

```bash
pip install pandas matplotlib seaborn openpyxl jupyter
jupyter notebook main-elasticidade1.ipynb
```

## Honest Limitations

- Exploratory notebook focused on visual diagnostics and data-split validation rather than a productionized pricing API or automated regression suite.
