# gini-inequality-analysis
Time series analysis of income inequality across 10 countries using Python

# Income Inequality Over Time 📊
## A Cross-Country Gini Index Analysis (1990–2023)

A time series analysis of income inequality across 10 countries 
using the Gini Index — exploring how inequality has changed over 
three decades and what the data reveals (and conceals).

## Key Question
Is inequality actually falling in developing countries, 
or are we just measuring it poorly?

## Key Findings
- Brazil and South Africa consistently show the highest inequality 
  (Gini 55–65) throughout 1990–2023
- China shows a dramatic rise in inequality from 32 (1990) to 43 
  (2005) during rapid growth — a classic Kuznets curve pattern
- Nordic and European countries (Sweden, Germany) maintain stable 
  low inequality, reflecting strong redistributive institutions
- India shows a surprisingly low Gini (~25), but this likely reflects 
  data quality issues rather than actual equality:
  - Ultra-rich systematically undercounted in household surveys
  - Poorest populations harder to reach (non-response bias)
- Gini data for developing countries is patchy and inconsistent — 
  itself a finding about data infrastructure gaps in the Global South

## Data Source
- [World Bank — Gini Index](https://data.worldbank.org/indicator/SI.POV.GINI)

## Tools Used
- Python
- pandas
- matplotlib

## Plot
![Gini Index Trends](gini_trends.png)

## Note
Data availability varies significantly by country and year. 
Analysis focuses on 1990–2023 where coverage is most consistent.
