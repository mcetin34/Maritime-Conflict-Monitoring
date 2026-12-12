# Maritime Conflict Monitoring

An educational proof of concept exploring associations between satellite thermal observations and conflict-related news in the Ukraine, Iraq and Yemen study regions, from January 1 to June 30, 2026.

## Project overview

- NASA FIRMS (VIIRS SNPP) satellite data and The Guardian Open Platform API
- Data cleaning, exploratory analysis and PostgreSQL storage in Docker
- Approximate spatial grouping using rounded coordinates and consecutive observation dates
- Monthly trends, geographic distribution and density maps
- Region and publication-date matching, exploratory Welch t-test
- Logistic Regression and Decision Tree with balanced class weights and chronological train/test split
- Four-panel Jupyter dashboard and model serialization with Joblib

## Dataset summary

| Metric | Value |
|---|---:|
| Raw satellite observations | 117,811 |
| Cleaned observations | 111,905 |
| Approximate thermal event groups | 18,682 |
| News-region records | 3,046 |
| Unique news URLs | 2,711 |
| News-matched event groups | 18,155 |
| Unmatched event groups | 527 |

## Dashboard

![Four-panel analytical dashboard](dashboard.png)

## Model results

| Model | Accuracy | Balanced accuracy | Macro F1 |
|---|---:|---:|---:|
| Logistic Regression | 58.52% | 55.55% | 39.62% |
| Decision Tree | 93.84% | 49.52% | 49.54% |

Training: January–May; testing: June. The majority-class-only baseline achieves 97.55% test accuracy. Neither model demonstrates reliable classification; the target is a proxy for news co-occurrence, not verified conflict activity. The Welch t-test returned p ≈ 4.20 × 10⁻⁴³, but dependence among observations and matching-window bias limit interpretation.

## Getting started

Install dependencies:

```bash
pip install -r requirements.txt
```

Start a dedicated local PostgreSQL instance (development only):

```bash
docker run --name proj-postgres -e POSTGRES_USER=proj -e POSTGRES_HOST_AUTH_METHOD=trust -e POSTGRES_DB=conflict_monitoring -p 127.0.0.1:5432:5432 -d postgres:16
```

Use an unused host port if 5432 is occupied and adjust the notebook connection URL accordingly. Do not use trust authentication in production or expose this database to a network.

```bash
jupyter notebook
```

Open `Maritime_Conflict_Monitoring.ipynb` and run in order. API keys are requested interactively via `getpass`. Obtain keys from [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/api/) and [The Guardian Open Platform](https://open-platform.theguardian.com/access/). The notebook creates local CSV files, imports them into PostgreSQL and generates model files (`logistic_regression.pkl`, `decision_tree.pkl`, `scaler.pkl`). The notebook is in Turkish. Saved outputs are from the original run; API results may change. Dependencies are not version-pinned and the packaged notebook has not been rerun end to end.

## Limitations

- Only one news publisher was successfully integrated.
- Bounding boxes include parts of neighboring countries; news region labels are query-based rather than verified locations.
- Publication dates are not necessarily event dates. Thermal detections may have natural or industrial origins.
- Longer event windows increase the probability of matching a news article.
- The severe class imbalance and weak proxy labels limit model utility.
- This is retrospective educational analysis, not a validated conflict detection or maritime operational risk system.

## Sources

- [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/)
- [The Guardian Open Platform](https://open-platform.theguardian.com/)
- [Natural Earth](https://www.naturalearthdata.com/)

Raw datasets and serialized models are not bundled. Review applicable source terms before redistributing news content or data.
