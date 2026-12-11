<div align="center">

<img src="docs/media/brand.svg" alt="TIRANA/41 — Property Intelligence" width="100%">

<br>

**Rooted in Tirana. Driven by data.**

![Python](https://img.shields.io/badge/Python-5B2A86?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-BB2879?style=for-the-badge&logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-5B2A86?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_AI-BB2879?style=for-the-badge&logo=googlegemini&logoColor=white)

[Product showcase](#product-showcase) · [Overview](#01--overview) · [Features](#03--platform-features) · [My contributions](#04--my-contributions) · [Model results](#05--machine-learning-experiments) · [Setup](#08--getting-started)

</div>

---

## Product showcase

<div align="center">
  <img src="docs/media/tirana41-hero.gif" alt="TIRANA/41 homepage animated walkthrough" width="100%">
  <p><em>A first look at TIRANA/41.</em></p>
</div>

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/media/property-listings.webp" alt="Property listings and filters" width="100%"><br><strong>Property Explorer</strong><br>Browse, filter and compare listings.</td>
    <td width="50%" align="center"><img src="docs/media/interactive-map.webp" alt="Interactive Tirana property map" width="100%"><br><strong>Interactive City Map</strong><br>Explore prices and property density.</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="docs/media/market-analytics.webp" alt="Median prices by zone and property size versus price" width="100%"><br><strong>Market Analytics</strong><br>Visualize neighbourhood prices and market patterns.</td>
    <td width="50%" align="center"><img src="docs/media/login.webp" alt="TIRANA/41 sign-in interface" width="100%"><br><strong>Personal Account</strong><br>Sign in to manage saved properties.</td>
  </tr>
</table>

---

## 01 / Overview

TIRANA/41 is a bilingual property intelligence platform that brings together machine learning, real estate data and interactive visualization to help users understand apartment prices in Tirana.

Rather than relying solely on asking prices, the platform compares listings with model-generated price estimates, identifies potentially favourable deals and provides tools for exploring the city’s property market.

<div align="center">

| ML-ready records | Evaluated configurations | Selected model R² |
| :---: | :---: | :---: |
| **4,329** | **11** | **0.752** |

</div>

## 02 / Why TIRANA/41?

I created the name **TIRANA/41** to give the platform an identity connected directly to the city.

- **TIRANA** — the city and community the platform is designed around.
- **41** — a reference to Tirana's approximate latitude, **41° N**.
- **/** — a digital detail that gives the identity a modern, technology-driven character.

Together, the name sits somewhere between a **place, a coordinate, and a digital product**.

## 03 / Platform features

| Feature | Description |
| --- | --- |
| Price estimation | Machine learning estimates apartment prices using property and location features. |
| Deal intelligence | Compares asking prices against predicted prices. |
| Property explorer | Browse photographic listings, filter results and compare properties. |
| Interactive map | Explore price patterns and property locations across Tirana. |
| Market analytics | Visualize price distributions, median prices by zone and property characteristics. |
| AI assistant | Ask questions in natural language using Gemini and application tools. |
| Personal accounts | Register, sign in and save favourite properties. |
| Buyer tools | Explore mortgage scenarios and buyer documents. |
| Bilingual interface | Switch between Albanian and English. |

## 04 / My contributions

**Sara Petro — Machine Learning & Application Integration Developer**

My main contribution focused on machine learning experimentation and connecting backend functionality with the frontend.

- Explored different regression models and compared their performance using MAE, RMSE and R².
- Investigated tuned estimators and ensemble approaches, selecting the strongest configuration from the recorded experiments.
- Connected backend functionality with the user-facing application so that predictions and data-driven results could be presented through the interface.

## 05 / Machine learning experiments

The recorded notebook experiments compare eleven configurations using an 80/20 train-test split with random seed 42. Predictions are evaluated in euros.

| Model | MAE ↓ | RMSE ↓ | R² ↑ |
| --- | ---: | ---: | ---: |
| **Blend 50/50** | **€34,682** | **€55,703** | **0.752** |
| Extra Trees | €35,715 | €58,179 | 0.730 |
| Extra Trees tuned | €35,783 | €58,302 | 0.729 |
| HistGB tuned | €35,959 | €56,903 | 0.741 |
| Random Forest | €36,483 | €59,280 | 0.719 |
| XGBoost | €36,836 | €58,928 | 0.723 |
| HistGradientBoosting | €36,916 | €59,053 | 0.721 |
| LightGBM | €37,034 | €59,113 | 0.721 |
| Gradient Boosting | €38,291 | €61,288 | 0.700 |
| Linear Regression (log target) | €48,279 | €112,426 | -0.010 |
| Mean-price baseline | €80,240 | €112,277 | -0.007 |

### Selected ensemble

The final model is a VotingRegressor combining ExtraTreesRegressor and HistGradientBoostingRegressor with equal weights. Its recorded MAE is approximately **56.8% lower than the mean-price baseline**.

```mermaid
flowchart TD
    A[Property features] --> B[Extra Trees]
    A --> C[HistGradientBoosting]
    B -->|50%| D[VotingRegressor]
    C -->|50%| D
    D --> E[Estimated apartment price]
    classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
    classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
    class A,B,C plum
    class D,E pink
```

The most influential recorded features include property size, zone, location score, bathrooms, floor and distance to the city centre.

[Explore the model experiments →](notebooks/02_modeling.ipynb)

### Deal scoring

The percentage gap is calculated as:

```text
gap = (predicted price - asking price) / predicted price × 100
```

| Category | Rule |
| --- | --- |
| Great deal | Gap ≥ 15% |
| Good deal | 5% ≤ gap < 15% |
| Market-price category | Gap < 5%, including above-estimate listings |

The market-price category is internally represented as `bad`. Invalid or missing prices produce an unknown classification.

## 06 / System architecture

```mermaid
flowchart TD
    A[Raw property data] --> B[Preprocessing]
    B --> C[Regression ensemble]
    C --> D[Saved model / joblib]
    B --> E[Flask backend]
    D --> E
    E --> F[Web interface]
    E --> G[Gemini assistant]
    classDef plum fill:#2A1235,stroke:#8B5CF6,color:#FBCFE8
    classDef pink fill:#5B2A86,stroke:#EC4899,color:#FBCFE8
    class A,B,C,D plum
    class E,F,G pink
```

## 07 / Technology stack

| Layer | Technologies |
| --- | --- |
| Data & ML | Python, pandas, NumPy, scikit-learn, joblib |
| Experimentation | Jupyter, Matplotlib, XGBoost, LightGBM |
| Backend | Flask, SQLite |
| Frontend | HTML, CSS, JavaScript, Jinja |
| Visualization | Chart.js, Leaflet |
| AI | Google Gemini, tool calling |

## 08 / Getting started

Python 3.10+ and Git are required. The following commands are intended for Linux, macOS or WSL.

```bash
git clone https://github.com/sarapetro/tirana-41.git
cd tirana-41
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python tests/smoke_test.py
python -m app.app
```

Open **http://localhost:5000**.

<details>
<summary>Configure the AI assistant</summary>

Copy `.env.example` to `.env` and configure `LLM_PROVIDER=gemini` and your own `GEMINI_API_KEY`. Never commit API credentials. The core listings and analytics work without the key.

</details>

<details>
<summary>Windows setup and model experiments</summary>

In PowerShell, create the environment with `python -m venv .venv` and activate it with `.\.venv\Scripts\Activate.ps1`. Use the same dependency installation, smoke test and application commands above. XGBoost and LightGBM are additionally required to rerun the full modeling notebook.

</details>

## 09 / Repository structure

```text
tirana-41/
├── data/
├── models/
├── notebooks/
├── backend/
│   ├── preprocessing.py
│   ├── model.py
│   ├── stats.py
│   ├── tools.py
│   ├── llm.py
│   └── chat.py
├── app/
│   ├── app.py
│   ├── data.py
│   ├── templates/
│   └── static/
├── tests/
├── requirements.txt
├── .env.example
└── README.md
```

## 10 / Limitations & future direction

- Improve data quality and validate predictions on newer, independent property records.
- Expand neighbourhood-level analysis.
- Verify public deployment and persistence of user accounts.

The reported metrics are recorded holdout results, not independent production validation. The dataset is a snapshot of public listings; estimated prices are not professional property valuations.

Project background: this work builds on the [original reference project](https://github.com/evisp/tirana-deal-finder).

---

<div align="center">

**TIRANA/41** · 41° N · Albania

*Rooted in Tirana. Driven by data.*

[ Sara Petro — GitHub ](https://github.com/sarapetro)

</div>
