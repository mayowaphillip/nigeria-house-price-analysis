# Nigeria House Price Analysis: Does Location Drive Price?

![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-F2C811) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

A Python analysis and Power BI dashboard on 5,000 Nigerian house listings. We test whether **where** a house is changes its price beyond what the house itself explains, build a model that estimates price, and explain what drives it.

> Built by **Team A** (Mayowa Phillip, Adele Kikelomo, Chika Ikeagwuani) for the 3MTT x WESonline Mentorship Program, November 2026. Mentor: **[Ikechukwu Osuya]**.

## The problem
The Nigeria real estate section is plague with opaque and inconsistent pricing system. The property pricing is of high volumes, high variance and high stakes. Buyers and sellers cannot easily tell whether a price is fair, or how much of it comes from size and condition versus location. Planners lack evidence on where housing is most expensive. Businesses cannot price, value and invest in Nigeria real estate with confidence rather it is a guesswork.

## Key findings
<!-- Update these numbers from your own notebook run. -->
- **Location matters a great deal.** Median price: Urban N58.0M, Semi-Urban N19.1M, Rural N2.95M (Urban is about 20x Rural). FCT-Abuja leads the states at N127.7M.
- **Statistically proven.** Adding state and location type lifts the share of price differences explained from 59.3% to 95.0% (partial F = 920, p < 0.001, log price, all non-location features controlled).
- **Geography drives about 65% of model impact** (SHAP), physical features 28%, age and condition 5%, amenities 2%.
- **Amenities mostly signal urban homes.** A prepaid meter shows a +168% premium raw, but about 0% after controlling for location, size and condition.
- **Prediction accuracy.** Cross-validated R-squared about 0.95 on log price; typical error about 20%.

![Price distribution](images/price_distribution.png)
![SHAP drivers](images/shap_beeswarm.png)

## Dashboard
Five pages: market overview, location, what drives price, an interactive price estimator with model check, and statistical evidence with a caveated forecast. See [`dashboard/`](dashboard/README.md).

![Dashboard layout](images/dashboard_layout.png)
<!-- Replace with screenshots of the finished pages. -->

## Repository structure
```
nigeria-house-price-analysis/
├── notebooks/house_price_analysis.ipynb   # full pipeline: clean, EDA, tests, models, SHAP, forecast, export
├── data/                                  # place the raw CSV here (git-ignored); data dictionary inside
├── dashboard/                             # Power BI report, theme, layout blueprints
├── docs/presentations/                    # slide decks
├── images/                                # figures used in this README
├── requirements.txt
└── LICENSE
```

## Getting started
```bash
git clone https://github.com/YOUR-USERNAME/nigeria-house-price-analysis.git
cd nigeria-house-price-analysis
python -m venv .venv
.venv\Scripts\activate            # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
# put nigeria_real_estate_dataset.csv in data/raw/ (see data/README.md)
jupyter notebook notebooks/house_price_analysis.ipynb
```
Run all cells. The notebook writes figures and tables to `outputs/` and 21 Power BI input files to `powerbi_exports/`.

## Methodology
1. **Clean and audit**: missing values, duplicates, impossible values, quality flags (clipped prices, derived rent).
2. **Feature engineering**: log price, property age, amenity count, size and price bands.
3. **EDA**: distributions, group comparisons, correlations.
4. **Hypothesis tests** on log price: Welch t-tests, ANOVA, chi-square, nested-model partial F-test.
5. **Models**: linear baseline, Random Forest, XGBoost; 80/20 split, 5-fold cross-validation, test set scored once; rent excluded as leakage.
6. **Explain and deliver**: SHAP, a log-linear price estimator, an annual forecast, and the Power BI export package.

## Results
| Model | CV R-squared (log price) | Test R-squared | Typical error (median %) |
|---|---|---|---|
| Linear regression (baseline) | 0.947 | 0.952 | 21.1% |
| Random Forest | 0.927 | 0.939 | 23.7% |
| XGBoost | 0.948 | 0.954 | 20.2% |

The relationship is close to linear on the log scale, so the simple model is nearly as good as XGBoost. The model under-predicts the most expensive homes.

## Limitations
- The data has **no sale date**: the forecast is by build year (an age and condition effect), not market prices.
- Four states have fewer than 30 listings.
- 45 prices and 402 rents sit exactly at a floor and may be clipped.
- SHAP explains the model, not cause and effect. Estimates are a guide, not a valuation.

## Future work
Add sale date and neighbourhood detail, tune and validate on new data, publish the dashboard with scheduled refresh.

## Tools
Python, pandas, NumPy, SciPy, statsmodels, scikit-learn, XGBoost, SHAP, matplotlib, seaborn, Jupyter, Power BI Desktop (Power Query, DAX).

## Data
See [`data/README.md`](data/README.md) for columns, known issues and the source and licence.

## References
Rosen (1974), Hedonic prices and implicit markets, *Journal of Political Economy* 82(1). Sirmans, MacDonald, Macpherson and Zietz (2006), The value of housing characteristics: a meta analysis, *JREFE* 33. Can (1992), *Regional Science and Urban Economics* 22(3). Abidoye and Chan (2018), Hedonic valuation of real estate properties in Nigeria, *JARER* 3(1). Breiman (2001), Random forests. Chen and Guestrin (2016), XGBoost. Lundberg and Lee (2017), SHAP. Hyndman and Athanasopoulos (2021), *Forecasting: Principles and Practice*.

## Licence
Code: MIT (see `LICENSE`). The dataset has its own licence; see `data/README.md`.
