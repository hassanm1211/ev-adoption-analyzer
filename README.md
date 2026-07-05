# EV Adoption Analyzer

A Python/Jupyter project analyzing electric vehicle (EV) adoption trends across the United States, using state-level registration data from 2016 to 2023.

## Project Structure

```
ev-adoption-analyzer/
├── analysis.ipynb        # Main Jupyter notebook with all analysis and charts
├── data/
│   └── EV_Data.csv       # Source dataset (state, year, EV registrations, etc.)
├── assets/                # Generated PNG charts
│   ├── top10_states_bar_chart.png
│   ├── top10_states_by_ev_share.png
│   └── yoy_growth_line_chart.png
└── README.md
```

## Dataset

Source: [EV Adoption USA](https://www.kaggle.com/datasets/surajshivakumar/ev-adoption-usa) (Kaggle, dataset ref `surajshivakumar/ev-adoption-usa`).

The dataset contains one row per US state (all 50 states + Washington D.C.) per year from 2016–2023 (408 rows total), including:

- `EV Registrations` — number of registered electric vehicles
- `Total Vehicles` — total registered vehicles of any type
- `EV Share (%)` — EVs as a percentage of all vehicles
- Charging infrastructure counts (stations, Level 1/2, DC Fast)
- State demographic and economic indicators (income, education, unemployment, etc.)

## Setup

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook analysis.ipynb
```

All CSV reads use `encoding='utf-8'`.

## Analyses Performed

1. **EV registration growth over time** — national totals aggregated by year, with year-over-year growth rates.
2. **Top 10 states leading EV adoption** — ranked by raw registration counts (2023), plus a bonus ranking by EV market share to correct for state size.
3. **Bar chart** comparing EV adoption across the top 10 states.
4. **Line chart** showing the year-over-year national growth trend, annotated with registration totals.

Each chart in the notebook is accompanied by a plain-English markdown explanation, and all charts are saved to `assets/` as PNG files.

## Key Findings

- **Explosive national growth**: US EV registrations grew from about **280,000 in 2016** to roughly **3.56 million in 2023** — a ~12x increase in seven years.
- **Accelerating trend**: Growth is not just continuing, it's speeding up — the biggest year-over-year jumps occurred in 2021, 2022, and 2023.
- **California dominates by volume**: California alone accounted for over 1.25 million EVs in 2023, more than the next four states (Florida, Texas, Washington, New Jersey) combined.
- **Adoption looks different per capita**: When ranked by EV share of total vehicles rather than raw counts, smaller states with strong incentives and charging infrastructure (e.g., Washington, Colorado) move up the rankings, showing that EV adoption isn't only a function of state population.

## Notes

- The `surajshivakumar/ev-adoption-usa` dataset was chosen over generic "Electric Vehicle Population Data" datasets on Kaggle (which are overwhelmingly Washington-State-only vehicle registries) because it provides genuine all-50-state, multi-year registration counts suitable for state-vs-state and year-over-year comparison.
