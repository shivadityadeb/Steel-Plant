# Steel Plant – What Drives Electricity Use?

**Shivaditya Deb | Roll No. 26PGDM087 | FIIB – Data Analytics for Managers using Python**

## Case
| | |
|---|---|
| Industry | Manufacturing – Steel |
| Business case | DAEWOO Steel Co. Ltd, Gwangyang, South Korea |
| Business problem | Electricity is one of the plant's largest costs and is billed on both energy (kWh) and power factor, but managers do not know which operating conditions push usage up. |
| Key question | How do reactive power, power factor, load type, time of day and weekday/weekend affect electricity use (kWh) per 15-minute interval? |
| Dataset | [UCI – Steel Industry Energy Consumption](https://archive.ics.uci.edu/dataset/851/steel+industry+energy+consumption) · CC BY 4.0 |
| Kaggle notebook | _add link_ |
| Google Colab | _add link_ |
| GitHub repository | _add link_ |

## Method
1. Data check – no missing values, duplicates or impossible values (35,040 readings kept); columns renamed; Hour and Month created
2. Descriptive statistics, IQR outlier check, 14 charts
3. Model 1: OLS without interaction (Lagging_kVarh, Leading_kVarh, Lagging_PF, Leading_PF, Hour + Load_Type, WeekStatus); CO2 left out because it is calculated from kWh
4. Model 2: Model 1 + Lagging_PF × Load_Type interaction
5. Model comparison and business interpretation

## Main results
| Measure | Model 1 | Model 2 |
|---|---|---|
| R² | 0.9171 | 0.9292 |
| Adjusted R² | 0.9171 | 0.9292 |
| AIC | 258,173 | 252,645 |
| RMSE (kWh) | 9.629 | 8.898 |

- Each extra kVarh of lagging reactive power goes with ~1.53 kWh more use (strongest predictor).
- A 1-point rise in power factor goes with ~0.46 kWh more use at light load, ~0.85 at medium and ~1.59 at maximum load.
- Model 2 is preferred.

## Recommendations
1. Move flexible heavy jobs away from 09:00–11:00 and 14:00–16:00.
2. Switch on power-factor correction at light load (average power factor only 69.7%).
3. Track lagging reactive power live as an early warning of rising usage.
4. Plan maintenance on Sundays and in low months (September, December).

## Limits
No production volume, price or temperature data. Residuals show a curved pattern and about one in five intervals is predicted below zero. The model shows association, not causation.

## Repository files
| File | What it is |
|---|---|
| Steel_industry_data.csv | Dataset (35,040 readings, 15-minute intervals, 2018) |
| data_dictionary.md | Meaning of every column, source and licence |
| Steel_Plant_Energy_Analysis.ipynb | Python notebook: data check, EDA, charts, two regressions, comparison |
| fig01.png – fig14.png | Charts produced by the notebook |
| Report (.docx) | Word report with the interpretation |
| requirements.txt | Python libraries needed |

## How to run
`pip install -r requirements.txt`, keep `Steel_industry_data.csv` in the same folder as the notebook, open `Steel_Plant_Energy_Analysis.ipynb` and Run All. On Kaggle, add the CSV as a dataset; the notebook finds it automatically.

## Author
Shivaditya Deb · Roll No. 26PGDM087 · FIIB

Dataset © original authors (Sathishkumar V E, Shin & Cho, 2021), used under CC BY 4.0.

