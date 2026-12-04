# Customer Churn Prediction: final submission

IBM / DEPI Data Science graduation project. One folder per phase, plus the team documents.
Final model: tuned XGBoost on 9 features, test ROC-AUC 0.6868, PR-AUC 0.2047, threshold 0.5782.

## Contents

```
Customer_Churn_Final_Submission/
├── README.md                                   this file
├── 1_Team_Documents/
│   ├── Project_Proposal.docx
│   ├── Literature_Review.docx
│   └── Requirements_Gathering.docx
├── 2_Phase2_Analysis/
│   ├── phase2/                                 Phase 2 as on GitHub (code, notebooks, results, figures, reports)
│   │   ├── reports/Phase2_Data_Analysis_Report.pdf
│   │   ├── reports/Phase2_Feature_Engineering_Summary.pdf
│   │   └── figures/dashboard.html              interactive dashboard (open in a browser)
│   └── Phase2_What_We_Did_and_Why_(Arabic).pdf
├── 3_Phase3_Modeling/
│   ├── Phase3_Model_Evaluation_Report.pdf      (and .docx)
│   ├── customer_churn_ML.ipynb                 the Phase 3 notebook, with the outputs of a full run
│   └── phase3_outputs/                         final_model.pkl, model_comparison.csv, test_metrics.csv
├── 4_Phase4_Deployment/
│   └── Customer_Churn_Final.zip                the complete runnable project: Phase 2 data and pipeline,
│                                               Phase 3 notebook, FastAPI service (churn_api/), MLOps scripts
│                                               (mlops/), MLOps_Report.md and Monitoring_Setup.md (docs/), MLflow store
└── 5_Phase5_Final_Report/
    └── Customer_Churn_Final_Report.pdf         (and .docx)
```

## Deliverables named in the Proposal

| Deliverable | Where | Status |
|---|---|---|
| EDA Report, Interactive Visualizations (Week 1) | Not in this folder | Add from the Phase 1 owner |
| Cleaned Dataset (Week 1) | `train.csv`, `validation.csv`, `test.csv`, `pipeline.pkl` | Not in this folder (large); they go in `phase2/data/input/` |
| Data Analysis Report (Week 2) | `2_Phase2_Analysis/phase2/reports/` | Done |
| Enhanced Visualizations / Dashboard (Week 2) | `2_Phase2_Analysis/phase2/figures/dashboard.html` | Done |
| Feature Engineering Summary (Week 2) | `2_Phase2_Analysis/phase2/reports/` | Done |
| Model Evaluation Report (Week 3) | `3_Phase3_Modeling/Phase3_Model_Evaluation_Report.pdf` | Done |
| Model Code, Final Model (Week 3) | `3_Phase3_Modeling/` | Done |
| Deployed Model (API) (Week 4) | `Customer_Churn_Final.zip` → `churn_api/` | Runs locally; Docker image not built yet |
| MLOps Report, Monitoring Setup (Week 4) | `Customer_Churn_Final.zip` → `docs/`, `mlops/` | Done |
| Final Report (Week 4) | `5_Phase5_Final_Report/` | Draft for team review |
| Final Presentation (Week 4) | — | To prepare and rehearse |

## Running things

- **Prediction service (Windows):** unzip `Customer_Churn_Final.zip`, then from `churn_api` run
  `powershell -ExecutionPolicy Bypass -File .\run.ps1`, and open http://127.0.0.1:8000 and http://127.0.0.1:8000/docs.
- **Phase 3 notebook:** inside the unzipped project, `pip install -r requirements.txt`, open
  `customer_churn_ML.ipynb` and run all cells (the `phase2` folder must sit next to it).
- **Phase 2 notebook:** put the Phase 1 files in `phase2/data/input/`, `pip install -r phase2/requirements.txt`,
  and run `phase2/notebooks/02_phase2_code.ipynb`.

## Still to do before submission

1. Build and run the Docker image (`docker compose up --build -d` in `churn_api/`) and record the result.
2. Add the Phase 1 deliverables (EDA Report, notebook).
3. Each member reviews another member's part of the Final Report and fills in the "Reviewed by" column.
4. Prepare and rehearse the Final Presentation.

The dataset is synthetic; results describe this dataset only.
