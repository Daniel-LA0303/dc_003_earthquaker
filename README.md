# Mexico Earthquake Forecasting Project

> **Project status: being corrected.** This project originally framed itself as "earthquake **prediction**." That framing is scientifically incorrect and has been identified as a key issue to fix. The project is being reworked as earthquake **forecasting** — see explanation below.

---

## Dataset

Seismic event catalog with the following columns:

| Column | Meaning |
|---|---|
| `fecha` | Date of event |
| `hora` | Time of event |
| `magnitud` | Magnitude |
| `latitud` | Latitude |
| `longitud` | Longitude |
| `profundidad` | Depth (km) |
| `ubicacion` | Location description |
| `estatus` | Review status (revisado / verificado) |

Each row = one seismic event recorded in Mexico.

---

## Why "Prediction" Is the Wrong Framing

Deterministic earthquake **prediction** — stating the exact time, location, and magnitude of a future earthquake — is **not currently achievable** by any scientific or machine learning method. This isn't a limitation of model choice, dataset size, or tuning; it's a recognized open problem in seismology.

**Why:**
- Earthquakes arise from chaotic, non-linear physical processes in the Earth's crust
- There is no reliably observable precursor signal that consistently precedes large earthquakes
- The scientific consensus, including decades of seismology and machine learning research, holds that exact prediction is not currently possible
- A model trained to output "next earthquake: M6.2, July 3rd, Oaxaca" would, in practice, be guessing — and presenting that as reliable could create false confidence or false alarms, which is genuinely harmful in a disaster-risk context

**This is why the original project needs reframing**, not just a better model.

---

## The Correct Framing: Probabilistic Forecasting

Instead of predicting a specific future event, the goal is to **estimate probabilities** of seismic activity within defined time and space windows — a well-established, legitimate approach used in real seismology research.

| Prediction (not viable) | Forecasting (this project's new goal) |
|---|---|
| "An M6.5 earthquake will hit Mexico City on March 14" | "There is a 12% probability of an M≥5 earthquake in this region in the next 30 days" |
| Single deterministic answer | Probability distribution over time/space windows |
| Claims certainty | Communicates uncertainty honestly |

---

## How the Dataset Needs to Be Transformed

The raw dataset is a list of individual events. To forecast, it needs to become a **time-windowed, spatially-binned** dataset:

1. **Spatial binning** — divide Mexico into a grid (e.g. 0.5° × 0.5° lat/long cells) or use known seismic zones (e.g. Pacific coast subduction zone, Gulf of California)
2. **Temporal binning** — group events into windows (e.g. weekly or monthly)
3. **Engineer features per bin**, such as:
   - Number of earthquakes in the past 7/30/90 days in that region
   - Maximum magnitude in the past N days
   - Mean depth
   - Time since last M≥5 event ("seismic quiescence")
   - Energy release (`10^(1.5 × magnitud)` summed — standard seismology feature)
4. **Define the target** as a binary label: did an M≥5 event occur in that region in the *next* window? (1 = yes, 0 = no)

This converts the problem into a **binary classification task** — directly compatible with the classical ML approach already used in this project (Random Forest, etc.).

---

## Planned Model Approach

- **Models:** Random Forest / XGBoost / Logistic Regression (classical ML — no need for deep learning here)
- **Train/test split:** must be **time-based** (train on earlier years, test on later years), never random — random splitting leaks future information into training, since seismic activity is time-dependent
- **Evaluation:** probability calibration metrics, not just accuracy
  - Brier score
  - Reliability diagrams
  - AUC-ROC
  - Accuracy alone is misleading here, the same way it was for the diabetes project — and arguably more so, since the real question is "how good are the predicted *probabilities*," not "did it guess right"

---

## Realistic Expectations

Even well-built, peer-reviewed forecasting models in seismology typically show only **modest** improvement over standard statistical baselines (e.g. the ETAS — Epidemic Type Aftershock Sequence — model). This project will be evaluated and reported honestly against that expectation. A forecasting model with modest, well-documented skill is a legitimate and valuable result. Claiming high accuracy in this domain would be a red flag, not a strength.

---

## Roadmap

- [x] Identify framing error: "prediction" → should be "forecasting"
- [ ] Spatial binning of Mexico into seismic zones / grid cells
- [ ] Temporal binning of events into time windows
- [ ] Feature engineering (rolling counts, max magnitude, time-since-last-event, energy release)
- [ ] Define binary forecasting target (M≥5 in next window, yes/no)
- [ ] Time-based train/test split
- [ ] Train baseline models (Logistic Regression, Random Forest)
- [ ] Evaluate using Brier score, calibration, AUC-ROC
- [ ] Compare against ETAS or other standard seismology baseline
- [ ] Document limitations clearly in final report/README
- [ ] (Optional) Narrower sub-projects: aftershock forecasting, magnitude/depth estimation given an event

---

## Tech Stack (planned)

- **Data:** pandas, numpy, geopandas (for spatial binning)
- **ML:** scikit-learn (RandomForestClassifier, LogisticRegression), optionally XGBoost
- **Evaluation:** scikit-learn metrics (Brier score, calibration curve, roc_auc_score)
- **Visualization:** matplotlib, seaborn, possibly folium for map-based output
