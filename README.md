# Predictive Poisson Model — 2026 FIFA World Cup

Built for DataCamp's 2026 FIFA World Cup prediction competition ([original published notebook on DataCamp DataLab](https://www.datacamp.com/datalab/w/04ca8357-c1f5-4eda-a47b-eb28b665f25e), published 8 June 2026 · 32 upvotes).

## What the Project Does
For the first time, the 2026 FIFA World Cup expands to **48 teams** and **104 matches** (72 group-stage games and 32 knockout fixtures across the USA, Canada, and Mexico). This notebook models and simulates the entire tournament end to end:

- Predicts exact scorelines, expected goals (`xG`), and match outcomes for all **72 group-stage matches**.
- Predicts **corners, yellow cards, and red cards** for every fixture using historical team profiles.
- Computes full standings for all 12 groups (including the 8 best third-placed teams) and resolves every bracket slot.
- Simulates all **32 knockout fixtures** (Round of 32 through to the Final), including penalty shootouts where ties occur.
- Validates and formats the final submission tables (`group_predictions` and `knockout_predictions`).

## Data & Modelling Approach
- **Dataset:** 3,092 historical international matches (`5,832` team-match training rows across `216` national teams), including `1,344` matches with detailed corner and card statistics. Team names were standardised across sources and UEFA/FIFA playoff slots mapped to qualifying contenders.
- **Goal Model:** Fitted a weighted **Poisson Regression GLM** (`goals ~ home + team + opponent`) in `statsmodels` (`sm.families.Poisson()`).
  - **Tournament weights:** FIFA World Cup (`3.0`), World Cup qualifiers / UEFA Euro / Copa América (`2.5`), AFCON / Asian Cup / UEFA Nations League (`2.0`), CONCACAF Nations League / Gold Cup (`1.8`), Friendlies (`0.5`).
  - **Recency decay:** Exponential decay `exp(-days_ago / 540)` so recent international form carries more weight.
  - **Host advantage:** Applied home advantage specifically to the three host nations (`USA`, `Canada`, `Mexico`).
  - **Scoreline probabilities:** Generated a 9×9 Poisson PMF scoreline probability grid (`scipy.stats.poisson`) per fixture to pick the highest-probability scoreline and winner.
- **Corners & Cards:** Built per-team average profiles across all 48 World Cup teams with global-mean fallback where deep match stats were sparse.

## Predicted Knockout Run (Notebook Output)
- **Quarter-Finals:** Morocco 1–0 Germany · Spain 2–0 Belgium · England 1–0 France · Argentina 1–0 Portugal
- **Semi-Finals:** Spain 1–0 Morocco · England 1–0 Argentina
- **Final:** **Spain 1–0 England** — **Predicted Champion: Spain**

## Tools Used
- Python (`pandas`, `numpy`, `statsmodels`, `scipy`)

## Files
- `Predictive_Poisson_Model_2026_World_Cup.ipynb` — Full competition notebook with saved cell outputs.
- `requirements.txt` — Python dependencies.

*(Note: The competition CSV datasets — historical matches, `data/group_fixtures.csv`, and `data/knockout_slots.csv` — are hosted inside the DataCamp DataLab competition workspace.)*

---

**Baxolele Mazwi** · [Portfolio](https://mazwiibaxolele.github.io/mazwi-portfolio/) · [LinkedIn](https://linkedin.com/in/baxolele-mazwi-9b2322267)
