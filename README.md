# State-wise Energy Demand Forecasting
 
Forecasting daily energy met (`energy_met_mu`, in million units) for 20 Indian states, 28 days ahead.
 
- **Data:** 41,818 daily readings, 1 January 2021 to 22 October 2026
- **Forecast period:** 23 October to 19 November 2026
- **Metric:** RMSLE (lower is better)
 
## Versions
 
| | v1 | v2 |
|---|---|---|
| Layout | Two notebook | Five notebooks |
| Models | LightGBM | ARIMA, XGBoost, LightGBM and a blend |
| Scale error repair | Centred 91-day median | Past-only 31-day median |
| Long repeated readings | Kept | Masked from the sixth day |
| Validation | 8 windows, average score | 6 windows, pooled score |
 
## Repository structure
 
```
.
├── README.md
└── src/
    ├── requirements.txt
    ├── train.csv
    ├── v1/
    │   ├── 01_data_cleaning.ipynb
    │   └── 02_lightgbm_model.ipynb
    └── v2/
        ├── 01_data_cleaning.ipynb
        ├── 02_arima.ipynb
        ├── 03_lightgbm.ipynb
        ├── 04_xgboost.ipynb
        ├── 05_model_comparison.ipynb
        └── outputs/
```
 
## How to run
 
```bash
pip install -r requirements.txt
jupyter notebook
```
 
**v1:** open `v1/lightgbm_forecast.ipynb` and run all cells. It saves `train_final.csv` and `forecast_lightgbm.csv`.
 
**v2:** run the notebooks in `v2/` in numbered order. Notebooks 2 to 5 load notebook 1 automatically, and notebook 5 needs the results saved by notebooks 2 to 4.
 
## v1: LightGBM
 
1. Explore the data: duplicates, missing dates and scale errors.
2. Clean it: repair values that are about 10 times too large or small, remove duplicates, fill gaps using weekday patterns and flag unusual values.
3. Train LightGBM on the change from each state's recent 28-day level, using recent values, last year's values, calendar details and distance from Diwali.
4. Validate on eight 28-day windows.
 
**Average validation RMSLE: 0.1050**
 
## v2: Model comparison and blend
 
1. A calendar curve captures trend, season, weekdays and holidays.
2. ARIMA, XGBoost and LightGBM each predict what the curve misses.
3. The blend averages the three on the log scale.
 
| Model | Pooled RMSLE |
|---|---|
| **Blend** | **0.10200** |
| LightGBM | 0.10256 |
| XGBoost | 0.10304 |
| ARIMA | 0.10472 |
| Repeating last week | 0.15674 |
 
The blend is the selected model. Its forecast is saved in `v2/outputs/final_forecast.csv`.
 
**The v1 and v2 scores are not directly comparable**, because they use different windows, cleaning rules and ways of averaging.
 
## Limitations
 
- No weather data is used.
- v1 cleans the whole dataset before validation, using some later values, so its score may be optimistic.
- In v2, the blend was chosen on the same windows used to report its score, and its lead over LightGBM is very small.
- Accuracy varies by period. The latest window (25 September to 22 October 2026) scored about 0.15 or worse in both versions.

## Acknowledgments
* Portions of the code and debugging were assisted by AI tools(claude, chatgpt)
 
