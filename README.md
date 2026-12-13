# M2 Money Growth and U.S. Housing Affordability

Does faster growth in the M2 money supply make housing less affordable relative to income?

This project uses 41 years of annual U.S. data (1985–2025) from FRED to test the relationship between M2 money supply growth and the price-to-income ratio of new homes. It uses simple linear regression with one-tailed hypothesis tests, a one-year lag, Newey-West standard errors for autocorrelation, and a robustness check that excludes the COVID years.

## Data

All series come from [FRED](https://fred.stlouisfed.org/), Federal Reserve Bank of St. Louis.

| Variable | FRED ID | Frequency | Source |
|---|---|---|---|
| M2 money stock | [M2SL](https://fred.stlouisfed.org/series/M2SL) | Monthly | Board of Governors of the Federal Reserve System |
| Median sales price of new houses sold | [MSPUS](https://fred.stlouisfed.org/series/MSPUS) | Quarterly | U.S. Census Bureau and HUD |
| Median household income (nominal) | [MEHOINUSA646N](https://fred.stlouisfed.org/series/MEHOINUSA646N) | Annual | U.S. Census Bureau |

Monthly and quarterly series are averaged to calendar years. The sample starts in 1984, the first year of the income series. The first year is lost when computing growth rates.

## Method

- **Affordability measure:** median new home price ÷ median household income. Both are nominal, so inflation cancels out.
- **Variables:** the annual % change in that ratio, and annual M2 growth. Using growth rates instead of levels avoids spurious correlation from shared upward trends.
- **Models:**
  - Affordability Change<sub>t</sub> = β₀ + β₁ · M2 Growth<sub>t</sub> + ε<sub>t</sub>
  - Affordability Change<sub>t</sub> = β₀ + β₁ · M2 Growth<sub>t−1</sub> + ε<sub>t</sub>
- **Test:** H₀: β₁ ≤ 0 vs. H₁: β₁ > 0, one-tailed, α = 0.05
- **Standard errors:** ordinary OLS, plus Newey-West (HAC, one lag), which stay valid when errors are correlated from year to year
- **Robustness check:** both models rerun without 2020–2022

## Key results

| Model | n | Slope | One-tailed p | Newey-West one-tailed p | R² |
|---|---|---|---|---|---|
| Same-year M2 growth | 41 | 0.57 | 0.003 | < 0.001 | 0.18 |
| M2 growth lagged one year | 40 | 0.82 | < 0.001 | < 0.001 | 0.38 |
| Same-year, excluding 2020–2022 | 38 | 0.60 | 0.019 | 0.016 | 0.12 |
| Lagged, excluding 2020–2022 | 37 | 0.88 | < 0.001 | < 0.001 | 0.25 |

Faster M2 growth is associated with housing becoming less affordable. The relationship is stronger with a one-year lag, holds without the COVID years, and stays significant with Newey-West standard errors.

## Limitations

- About 40 annual observations
- Consecutive years aren't independent (Durbin-Watson ≈ 1.47), so ordinary standard errors may be understated. Newey-West standard errors lead to the same conclusions.
- Interest rates move with M2 and aren't modeled, so these results show association, not causation
- Covers new homes only, not existing-home sales
- 2019 income may be biased upward by pandemic-era survey nonresponse (U.S. Census Bureau). 2019 is also the sample's largest affordability improvement (−9.5%), driven by an 8.7% income jump, so part of that improvement may be measurement error.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook M2_Housing_Affordability.ipynb
```

Then run all cells. The notebook reads the saved snapshot in `fred_data_raw.csv`, so results stay the same even if FRED later revises the data. To pull fresh data from FRED, delete that file and rerun; the notebook downloads the series and saves a new snapshot.

## Files

| File | Contents |
|---|---|
| `M2_Housing_Affordability.ipynb` | Full analysis |
| `fred_data_raw.csv` | Annual data snapshot used for the results |
| `fig1_ratio.png`, `fig2_m2_growth.png`, `fig3_scatter_ols.png` | Figures |
| `table1_descriptive_stats.csv`, `table2_regression_comparison.csv`, `appendix_first_20_rows.csv` | Tables |
