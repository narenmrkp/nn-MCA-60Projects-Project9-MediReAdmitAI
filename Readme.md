<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=180&amp;section=header&amp;text=MediReadmit%20AI&amp;fontSize=52&amp;fontColor=ffffff&amp;desc=Project%2009%20%2F%2060&amp;descAlignY=75" alt="MediReadmit AI — Project 09" width="100%" />

# 🏥 MediReadmit AI
### Healthcare Readmission Risk Intelligence & Follow-up Decision Support
**PROJECT 09 / 60 · DATA SCIENCE & ML ENGINEERING · CORPORATE PORTFOLIO 2027**

![Python](https://img.shields.io/badge/Python-CPU_ML-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Scikit learn](https://img.shields.io/badge/Scikit_learn-4_Models-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-12_Tabs-F59E0B?style=for-the-badge&logo=gradio&logoColor=white) 

![FastAPI](https://img.shields.io/badge/FastAPI-12_Endpoints-009688?style=for-the-badge&logo=fastapi&logoColor=white) ![Synthetic Records](https://img.shields.io/badge/Synthetic_Records-50K-7C3AED?style=for-the-badge) ![API Tests](https://img.shields.io/badge/API_Tests-42%2F42_PASS-16A34A?style=for-the-badge) 

![ROC AUC](https://img.shields.io/badge/ROC_AUC-75.86%25-2563EB?style=for-the-badge) ![Parity](https://img.shields.io/badge/Parity-4812_PASS-16A34A?style=for-the-badge) ![Runtime](https://img.shields.io/badge/Runtime-CPU_Only-0891B2?style=for-the-badge) 

![Clinical Use](https://img.shields.io/badge/Clinical_Use-Not_Validated-B91C1C?style=for-the-badge) 

## 👤 Author — Narendra Nandyala

<img src="https://images.openai.com/static-rsc-4/ZdVwGmOoBaPXEub0ZgLNbB6iLiMuv-NvXBIRg4JlPQ9WlFNgfYW4EW6yjGMA5HJguTxhDLuzMCYOmhvWxENzFoNRiRlHFNmm6vr1CTIBs2saxo703xyhXRaugeNgMApaaf43PE8ScsJXTeAI0AF-d9YBJNxMa7yYwag6bwJ8tzs?purpose=inline" alt="Indian National Emblem" width="90" /> &nbsp; &nbsp; <img src="https://images.openai.com/static-rsc-4/hDqRg0U15a-dAR4w4Uxq3ScU5IajI3SW9LFUVTCiKQFW5ylN0FVDcztN3bcqtANGm9gN5qPS3qAVtpBkz9KoLH3pFp1QiMhK5ASx4lKIZW06-ckxx9ZfjhfIdu7sqwy3pqtq6lWf11F2UsYAS8BDfIG8O-gAkiYG2jZSz7WNUMs?purpose=inline" alt="Ordnance Factories insignia" width="90" />

**Former Government Service — Historical Professional Background**

**Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)**

Former Government of India / Ordnance Factories professional  
**MCA (Cyber Security) — SRM-IST Chennai, Pursuing**

[![Portfolio](https://img.shields.io/badge/Professional_Portfolio-2027-7C3AED?style=for-the-badge)](https://naren-profile2027.netlify.app/) [![GitHub](https://img.shields.io/badge/GitHub-narenmrkp-24292F?style=for-the-badge&logo=github)](https://github.com/narenmrkp)


![SRM](https://img.shields.io/badge/SRM--IST-MCA_Cyber_Security-005DAA?style=for-the-badge&logo=academia&logoColor=white)

</div>

> Independent personal portfolio project. Former service and academic affiliation do not imply endorsement.

[Full HTML report](MediReadmit_Full_Report.html) · [API test evidence](evidence/api/test_results.csv)

> **Research demonstration only — not for clinical use.**

## 🟣 Business problem

A hospital analytics prototype estimates synthetic 30-day readmission risk at discharge and ranks cases for human follow-up review. It does not diagnose, prescribe, or allocate care autonomously.

## 🟣 Architecture

```mermaid
flowchart TD
 A[Synthetic discharge records] --> B[Chronological partitions with gaps]
 B --> C[Four CPU classifiers]
 C --> D[Validation AP selection]
 D --> E[Separate calibration and policy sets]
 E --> F[Frozen model and threshold]
 F --> G[Gradio dashboard]
 F --> H[FastAPI and validation]
 G --> I[Human review and audit evidence]
 H --> I
```

Synthetic discharge records → chronological partitions → four CPU classifiers → validation AP selection → logistic calibration → frozen policy threshold → Gradio and FastAPI → audit evidence.

## 🟣 Dataset and leakage controls

50,000 synthetic unique patients, 12 predictors, one discharge per patient. Sex group is excluded from predictors and retained for descriptive subgroup analysis. Train 27,441; validation 5,498; calibration 4,164; policy 2,685; test 4,812. Remaining 5,400 records are excluded in 30-day gaps. Seed 42. Labels are generated from a synthetic logistic mechanism, which favors linear models.

## 🟣 Model selection and policy

Logistic Regression selected on validation average precision (0.419159), ahead of XGBoost (0.401464), HGB (0.398363) and Random Forest (0.394606). Logistic calibration uses a separate partition. The policy partition 80th percentile fixes threshold 0.2867974719409776. Test data are not used for model selection. Test flag rate 19.16%, not guaranteed 20%.

## 🟣 Test results

| 🧪 Model | Validation AP | Validation ROC-AUC | Fit seconds |
|---|---:|---:|---:|
| 🏆 Logistic Regression | **0.419159** | **0.748203** | 0.077 |
| XGBoost | 0.401464 | 0.739980 | 0.498 |
| HistGradientBoosting | 0.398363 | 0.735886 | 0.492 |
| Random Forest | 0.394606 | 0.733888 | 3.796 |

| 🎯 Test metric | Result |
|---|---:|
| ROC-AUC | 75.86% |
| Average precision | 43.58% |
| Precision | 45.23% |
| Recall | 46.08% |
| F1 | 45.65% |
| Review flags | 922 / 4,812 |
| Missed positives | 488 |


ROC-AUC 0.758637; average precision 0.435819; precision 0.452278; recall 0.460773; F1 0.456486; accuracy 79.36%. TN 3402, FP 505, FN 488, TP 417. Of 922 flags, 417 are synthetic positives. Brier score 0.131555 raw → 0.130691 calibrated. The always-negative accuracy baseline is 81.19%, so accuracy alone is misleading.

## 🟣 Explainability and subgroup analysis

Linear interventional SHAP contributions are expressed in calibrated log-odds relative to training feature means; not causal effects. Global held-out permutation importance is descriptive. Age-group recall: 18–39 16.78%, 40–64 31.36%, 65–95 60.65%. These differences do not establish clinical fairness. Risk tiers are illustrative and distinct from the frozen review threshold.

## 🟣 Application evidence

12 screenshots show the Gradio modules. Individual sample risk 0.06059295174744748, review false. Batch screenshot shows CSV export; API batch test uses two identical inputs. Audit history refresh was not independently demonstrated in the UI. Phase 2 and Phase 3 parity: 4,812 rows, maximum absolute error 5.551115123125783e-16, zero flag mismatches.

## 🟣 API quality and security

| Test suite | Passed | Status |
|---|---:|---|
| Functional | 17/17 | 🟢 PASS |
| Validation | 19/19 | 🟢 PASS |
| Authentication | 6/6 | 🟢 PASS |
| **Total** | **42/42** | 🟢 **PASS** |

| Endpoint | Purpose |
|---|---|
| GET `/health`, `/model` | Health and model metadata |
| POST `/predict`, `/batch`, `/explain` | Risk inference and explanations |
| GET `/metrics`, `/models`, `/subgroups`, `/importance` | Evaluation and analytics |
| GET `/queue`, `/simulate`, `/history` | Review queue, simulation, audit |
| GET `/docs`, `/openapi.json` | API documentation |


42/42 automated tests: 17 functional, 19 validation, 6 authentication. HTTP 200, 422 and 401 verified. Mean 9.4788 ms, p95 10.9663 ms over 20 sequential in-process TestClient requests, excluding network. API key checks are not comprehensive security assurance. In-memory audit history is not durable.

## 🟣 Reproduction

CPU Colab; install pandas, numpy, scikit-learn, xgboost, matplotlib, joblib, gradio, plotly, fastapi, httpx, uvicorn and pydantic. Run private MediReadmit_Phase1.py, then Phase2.py and Phase3.py with the generated project ZIP in the working directory. Load joblib only from trusted sources. Source notebooks, model and raw datasets are not included in this public documentation package; available to recruiters on request.

## 🟣 Limitations

Synthetic benchmark only; no real patient validation, external hospital testing, clinical utility study, regulatory compliance certification, production deployment or concurrent load testing. 488 synthetic positive cases were missed at the frozen threshold. Do not enter real patient information into public demos. Human oversight and external validation would be required before clinical use.

## 🟣 Application screenshots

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

## 🟣 Evidence

[API summary](evidence/api/summary.json) · [OpenAPI](evidence/api/openapi.json) · [Phase 1 metrics](evidence/phase1/metrics.json) · [Parity](evidence/phase2/parity.json)

## 🟣 Repository structure

```text
README.md
MediReadmit_Full_Report.html
screenshots/     # 12 original screenshots
evidence/
  phase1/        # model evaluation
  phase2/        # parity report
  api/           # 45 API evidence files
```

<div align="center">

**Independent portfolio · CPU-only ML · Synthetic research demonstration**

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=gradient&amp;customColorList=12,20,24&amp;height=90&amp;section=footer" width="100%" alt="Footer" />

</div>
