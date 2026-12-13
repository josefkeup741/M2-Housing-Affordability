# M2 Money Growth and U.S. Housing Affordability

Does faster growth in the M2 money supply make housing less affordable relative to income?

This project uses 41 years of annual U.S. data (1985–2025) from FRED to test the relationship between M2 money supply growth and the price-to-income ratio of new homes. It uses simple linear regression with one-tailed hypothesis tests, a one-year lag, and a robustness check that excludes the COVID years.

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
- **Robustness check:** both models rerun without 2020–2022

## Key results

| Model | n | Slope | One-tailed p | R² |
|---|---|---|---|---|
| Same-year M2 growth | 41 | 0.57 | 0.003 | 0.18 |
| M2 growth lagged one year | 40 | 0.82 | < 0.001 | 0.38 |
| Same-year, excluding 2020–2022 | 38 | 0.60 | 0.019 | 0.12 |

Faster M2 growth is associated with housing becoming less affordable. The relationship is stronger with a one-year lag, and the same-year result holds without the COVID years. The full comparison, including the lagged model without 2020–2022, is in the notebook.

## Limitations

- About 40 annual observations
- Consecutive years aren't independent (Durbin-Watson ≈ 1.47), so standard errors may be understated
- Interest rates move with M2 and aren't modeled, so these results show association, not causation
- Covers new homes only, not existing-home sales
- 2019 income may be biased upward by pandemic-era survey nonresponse (U.S. Census Bureau)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook M2_Housing_Affordability.ipynb
```

Then run all cells. The first data cell downloads the series from FRED and saves a snapshot to `fred_data_raw.csv`. Everything after that reads from the snapshot, so results stay the same even if FRED later revises the data.

## Files

| File | Contents |
|---|---|
| `M2_Housing_Affordability.ipynb` | Full analysis |
| `fred_data_raw.csv` | Annual data snapshot used for the results |
| `fig1_ratio.png`, `fig2_m2_growth.png`, `fig3_scatter_ols.png` | Figures |
| `table1_descriptive_stats.csv`, `table2_regression_comparison.csv`, `appendix_first_20_rows.csv` | Tables |
