# MediReadmit AI | Project 09/60

![CPU](https://img.shields.io/badge/Runtime-CPU-2563eb) ![Python](https://img.shields.io/badge/Python-ML-3776AB) ![FastAPI](https://img.shields.io/badge/API-42%2F42%20PASS-16a34a) ![Gradio](https://img.shields.io/badge/Gradio-12%20Tabs-f97316) ![Synthetic](https://img.shields.io/badge/Data-Synthetic-7c3aed)

> **Research demonstration only — not for clinical use.**

## Business problem

A hospital analytics prototype estimates synthetic 30-day readmission risk at discharge and ranks cases for human follow-up review. It does not diagnose, prescribe, or allocate care autonomously.

## Architecture

Synthetic discharge records → chronological partitions → four CPU classifiers → validation AP selection → logistic calibration → frozen policy threshold → Gradio and FastAPI → audit evidence.

## Dataset and leakage controls

50,000 synthetic unique patients, 12 predictors, one discharge per patient. Sex group is excluded from predictors and retained for descriptive subgroup analysis. Train 27,441; validation 5,498; calibration 4,164; policy 2,685; test 4,812. Remaining 5,400 records are excluded in 30-day gaps. Seed 42. Labels are generated from a synthetic logistic mechanism, which favors linear models.

## Model selection and policy

Logistic Regression selected on validation average precision (0.419159), ahead of XGBoost (0.401464), HGB (0.398363) and Random Forest (0.394606). Logistic calibration uses a separate partition. The policy partition 80th percentile fixes threshold 0.2867974719409776. Test data are not used for model selection. Test flag rate 19.16%, not guaranteed 20%.

## Test results

ROC-AUC 0.758637; average precision 0.435819; precision 0.452278; recall 0.460773; F1 0.456486; accuracy 79.36%. TN 3402, FP 505, FN 488, TP 417. Of 922 flags, 417 are synthetic positives. Brier score 0.131555 raw → 0.130691 calibrated. The always-negative accuracy baseline is 81.19%, so accuracy alone is misleading.

## Explainability and subgroup analysis

Linear interventional SHAP contributions are expressed in calibrated log-odds relative to training feature means; not causal effects. Global held-out permutation importance is descriptive. Age-group recall: 18–39 16.78%, 40–64 31.36%, 65–95 60.65%. These differences do not establish clinical fairness. Risk tiers are illustrative and distinct from the frozen review threshold.

## Application evidence

12 screenshots show the Gradio modules. Individual sample risk 0.06059295174744748, review false. Batch screenshot shows CSV export; API batch test uses two identical inputs. Audit history refresh was not independently demonstrated in the UI. Phase 2 and Phase 3 parity: 4,812 rows, maximum absolute error 5.551115123125783e-16, zero flag mismatches.

## API quality and security

42/42 automated tests: 17 functional, 19 validation, 6 authentication. HTTP 200, 422 and 401 verified. Mean 9.4788 ms, p95 10.9663 ms over 20 sequential in-process TestClient requests, excluding network. API key checks are not comprehensive security assurance. In-memory audit history is not durable.

## Reproduction

CPU Colab; install pandas, numpy, scikit-learn, xgboost, matplotlib, joblib, gradio, plotly, fastapi, httpx, uvicorn and pydantic. Run private MediReadmit_Phase1.py, then Phase2.py and Phase3.py with the generated project ZIP in the working directory. Load joblib only from trusted sources. Source notebooks, model and raw datasets are not included in this public documentation package; available to recruiters on request.

## Limitations

Synthetic benchmark only; no real patient validation, external hospital testing, clinical utility study, regulatory compliance certification, production deployment or concurrent load testing. 488 synthetic positive cases were missed at the frozen threshold. Do not enter real patient information into public demos. Human oversight and external validation would be required before clinical use.

## Application screenshots

### 01 — Executive dashboard

![Executive dashboard](screenshots/Project-9.1.png)

### 02 — Patient assessment

![Patient assessment](screenshots/Project-9.2.png)

### 03 — Batch assessment

![Batch assessment](screenshots/Project-9.3.png)

### 04 — Explainability

![Explainability](screenshots/Project-9.4.png)

### 05 — Follow-up queue

![Follow-up queue](screenshots/Project-9.5.png)

### 06 — Readmission analytics

![Readmission analytics](screenshots/Project-9.6.png)

### 07 — Risk segmentation

![Risk segmentation](screenshots/Project-9.7.png)

### 08 — Model comparison

![Model comparison](screenshots/Project-9.8.png)

### 09 — Subgroup analysis

![Subgroup analysis](screenshots/Project-9.9.png)

### 10 — Threshold simulator

![Threshold simulator](screenshots/Project-9.10.png)

### 11 — Calibration and errors

![Calibration and errors](screenshots/Project-9.11.png)

### 12 — Audit and reports

![Audit and reports](screenshots/Project-9.12.png)

## Evidence

[API summary](evidence/api/summary.json) · [OpenAPI](evidence/api/openapi.json) · [Phase 1 metrics](evidence/phase1/metrics.json) · [Parity](evidence/phase2/parity.json)

## Author

**Narendra Nandyala** — Former Jr Works Manager (Group-B Gazetted), Ministry of Defence, Govt of India. MCA Cyber Security — SRM-IST Chennai (pursuing). [Portfolio](https://naren-profile2027.netlify.app/). Former employment and academic affiliation do not imply endorsement.
