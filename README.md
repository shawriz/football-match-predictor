<p align="center"><img src="assets/banner.svg" width="100%" alt="Football Match Predictor banner"></p>

<h1 align="center">⚽ Football Match Predictor</h1>

<p align="center"><b>Predicts Home / Draw / Away probabilities, likely scores, Over/Under 2.5 and BTTS for matches across Europe's top leagues — and simulates whole seasons with Monte Carlo.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/LightGBM-gradient%20boosting-9ACD32">
  <img src="https://img.shields.io/badge/Elo-ratings-orange">
  <img src="https://img.shields.io/badge/Dixon--Coles-Poisson-blue">
  <img src="https://img.shields.io/badge/Monte%20Carlo-season%20sim-purple">
  <img src="https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white">
</p>

---

## 🧠 How it works

```mermaid
flowchart LR
    D["📊 Match data<br/>football-data.co.uk + ESPN<br/>6,700+ matches"] --> F["Feature builder<br/>Elo, form (last 5),<br/>goals for/against"]
    F --> M["LightGBM classifier<br/>(calibrated)"]
    F --> P["Dixon-Coles<br/>Poisson goals model"]
    M --> H["Hybrid engine"]
    P --> H
    H --> O1["🏠 / 🤝 / ✈️ probabilities<br/>+ fair odds"]
    H --> O2["Most likely scores,<br/>Over 2.5, BTTS"]
    H --> O3["🏆 Monte Carlo<br/>league table simulation"]
```

## 🌍 Leagues covered

La Liga · La Liga 2 · Premier League · Bundesliga · Serie A · Ligue 1 · Brazil Série A · MLS · Saudi Pro League (2022/23 → 2025/26)

## 📈 Results (hold-out test, 2,623 matches)

| Metric | Value |
|---|---|
| Accuracy (3-way H/D/A) | **~49 %** (random = 33 %) |
| Home-win recall | ~80–90 % |
| Away-win recall | ~30–40 % |

Draws are the hardest outcome in football to predict — this is a known problem for every model, and the Dixon-Coles adjustment is used to handle low-score games better.

## 🖨️ Example output

```text
Real Madrid vs Malaga
🏠 Real Madrid Win … | 🤝 Draw … | ✈️ Malaga Win 20.78% (Fair Odds 4.81)
🔢 Most Likely Scores: 2-1 (7.9%) | 2-2 (6.8%) | 3-1 (6.5%)
⚽ Over 2.5 Goals: 74.36%   🥅 Both Teams To Score: 71.47%
```

## 🚀 Run

```bash
pip install pandas numpy scikit-learn lightgbm scipy requests tqdm
jupyter notebook notebook/predictor.ipynb
```

Data CSVs are already included in `data/raw/` and `notebook/football_data/`. Use `predict_hybrid("Team A", "Team B")` for a match and `MonteCarloLeagueSimulator` for a full season.

## ⚠️ Disclaimer

For learning and fun only — not betting advice.

---
<p align="center">Made by <a href="https://github.com/shawriz">Shawan Ahmed Rizve</a> 🇧🇩</p>
