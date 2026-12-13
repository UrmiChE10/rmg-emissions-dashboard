# Bangladesh RMG emissions dashboard

Monthly Scope 1 and Scope 2 CO₂ emissions for a knit composite garment factory in Bangladesh, calculated with the GHG Protocol and built so a compliance team can update it every month.

**Headline:** the factory emitted **31,906 t CO₂ in 2025**. **75% is Scope 1**, and the steam boilers alone are **45%** of the footprint, so the boiler house, not the grid, is where cuts start.

![Dashboard](dashboard.png)

> The factory data is a realistic **synthetic dataset** built for this analysis. The emission factors are real and sourced.

## Problem
Bangladeshi garment factories track electricity bills, gas meters and diesel purchases, but buyers and ESG frameworks ask for greenhouse gas emissions, reported regularly and consistently.

## Data
- `factory_monthly_energy_2025.csv`: 12 months of grid electricity, boiler gas, genset gas, backup diesel and fabric production.
- `emission_factors.csv`: factors and their sources.
- Data quality fixes: duplicated June row removed; March grid electricity typo (extra zero) corrected; missing October diesel interpolated.

## Method
1. GHG Protocol Corporate Standard; Scope 2 location-based.
2. Factors: Bangladesh grid 0.7415 kg CO₂/kWh (Ember, 2023); natural gas 2.020 kg CO₂/m³ and diesel 2.675 kg CO₂/L from IPCC 2006 defaults and stated calorific values.
3. Emissions by source and month; intensity in kg CO₂ per kg of fabric.
4. Scenario: replacing captive gas generators with grid electricity.

## Key findings
1. **Scope 1 dominates:** 75% of 31,906 t CO₂. Gas boilers alone are 45% (14,215 t), more than all grid electricity (25%).
2. **Intensity moved with the season:** from 6.08 kg CO₂/kg (January) to 6.86 (May), averaging 6.49; June's diesel use was about 2.5 times the usual level.
3. **Grid power is not the easy fix:** replacing the gas gensets with grid electricity would raise their emissions by about 47%, because Bangladesh's grid is carbon-heavy.

## Recommendations
- Start in the boiler house: efficiency tuning, steam traps, insulation, condensate return, effluent heat recovery.
- Keep the gas gensets for now and add rooftop solar.
- Track intensity monthly alongside totals.

## Limitations
Synthetic data, one factory, one year; CO₂ only (no CH₄/N₂O); no Scope 3; national average grid factor; assumed gas calorific value and genset efficiency.

## Files
| File | What it is |
| --- | --- |
| `rmg_emissions.ipynb` | Full analysis (open on GitHub, in Google Colab or Jupyter) |
| `dashboard.html` | Interactive dashboard: download and open in a browser |
| `dashboard.png` | Dashboard screenshot |
| `emissions_by_month.csv` | Results table, ready for Power BI or Excel |
| `chart_monthly_by_source.png`, `chart_intensity.png` | Static charts |
| `factory_monthly_energy_2025.csv`, `emission_factors.csv` | Input data |

**Power BI:** load `emissions_by_month.csv` (Get data > Text/CSV) to rebuild the dashboard: cards for total_t, scope1_t and intensity, a stacked column chart of the four sources by month, and a line chart of intensity.

## Sources
- [Ember data via The Daily Star](https://www.thedailystar.net/business/news/bangladesh-power-system-gets-dirtier-rapid-coal-use-growth-3582036): Bangladesh grid 741.5 g CO₂/kWh (2023)
- [IPCC 2006 Guidelines, Vol. 2, Ch. 2](https://www.ipcc-nggip.iges.or.jp/public/2006gl/pdf/2_Volume2/V2_2_Ch2_Stationary_Combustion.pdf)
- [GHG Protocol Corporate Standard](https://ghgprotocol.org/corporate-standard)

Author: Nusrat Jahan Urmi
