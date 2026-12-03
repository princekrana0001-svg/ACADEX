# ACADEX — Student Performance Intelligence System

> **Understand Performance. Predict Potential.**

ACADEX is an education-technology project focused on turning academic data into understandable performance insights. The planned platform will explore student performance prediction, academic risk indicators, explainable machine-learning outputs, and visual analytics for students and educators.

**Project status:** In development — product definition and UI/UX design are prepared; application engineering and ML implementation are next.

---

## Overview

Educational institutions collect information such as assessment results, attendance, study activity, and previous academic performance. ACADEX is being designed to help users explore these signals through a single academic intelligence workspace.

The long-term product direction is to provide:

- Academic score estimation using supervised machine learning.
- Academic risk indicators to help identify students who may benefit from additional support.
- Explainable model outputs that show which input features influenced a prediction.
- Student-level and cohort-level analytics.
- Dataset validation and structured data import.
- Reports that support academic review and planning.

ACADEX is intended as a **decision-support tool**. Predictions are estimates, not guarantees, diagnoses, or final academic decisions.

## Product scope

The current product design covers these 13 screens:

| Screen | Purpose |
|---|---|
| Landing Page | Introduce the product and its value |
| Login & Authentication | Entry point for authorized users |
| Academic Overview | High-level academic metrics and trends |
| Student Directory | Search and explore student records |
| Student Profile | Individual academic overview and history |
| Prediction Studio | Enter supported features and request a prediction |
| Prediction Results | Review score estimates and explanations |
| Academic Analytics | Explore academic patterns and comparisons |
| Risk Monitoring | Review potential academic support needs |
| Data Management | Upload, validate, and inspect datasets |
| Reports | Prepare academic and model reports |
| Notifications | View relevant platform updates |
| Settings | Manage account and application preferences |

The screen inventory and design tokens are documented in the design directory.

## Planned technology stack

The following is the **target stack**, not a claim that these technologies are already integrated.

| Layer | Planned technology | Intended use |
|---|---|---|
| Frontend | React, TypeScript, Vite | Application interface |
| UI styling | Tailwind CSS | Design-system implementation |
| Components | shadcn/ui, Lucide | Reusable interface elements |
| Charts | Recharts | Academic analytics |
| Backend | Python, FastAPI | REST API and application logic |
| Validation | Pydantic | Request and data validation |
| Database | PostgreSQL, SQLAlchemy | Persistent academic records |
| Data processing | Pandas, NumPy, Polars | Data preparation and analysis |
| Machine learning | Scikit-learn, XGBoost | Regression and classification experiments |
| Explainability | SHAP | Model-output explanations |
| Experiment tracking | MLflow | Model runs and evaluation history |
| Data/model versioning | DVC | Reproducible dataset and model workflows |
| Testing | Pytest, Playwright | Backend and browser testing |
| Deployment | Docker | Reproducible application packaging |

Technology choices may be adjusted as implementation and experiments progress.

## Proposed machine-learning workflow

1. Select and document a suitable academic dataset.
2. Inspect data quality, schema, missing values, and target definitions.
3. Perform exploratory data analysis.
4. Build a preprocessing pipeline and prevent target leakage.
5. Establish simple baseline models.
6. Compare suitable regression and classification approaches.
7. Evaluate with task-appropriate metrics and cross-validation.
8. Review model limitations and potential fairness concerns.
9. Track experiments and model versions.
10. Expose validated predictions through an API only after the model pipeline is ready.

### Candidate datasets

These are candidate research sources. Dataset suitability, licensing, feature compatibility, and target definitions must be reviewed before use.

- [UCI Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance) — a starting point for academic performance exploration.
- [Open University Learning Analytics Dataset (OULAD)](https://analyse.kmi.open.ac.uk/open_dataset) — a larger learning-analytics dataset for further experiments.
- [Students Performance in Exams](https://www.kaggle.com/datasets/spscientist/students-performance-in-exams) — an additional dataset for separate benchmarking.

Datasets will not be blindly merged. Their populations, schemas, collection methods, and outcome definitions differ.

## Design direction

ACADEX follows a restrained enterprise SaaS visual direction:

- Deep navy and cool-neutral surfaces.
- Royal-blue primary accent.
- Inter typography with tabular numerals for metrics.
- Lucide iconography.
- Dark and light theme support.
- Clear information hierarchy and accessible contrast.
- Responsive layouts for desktop, tablet, and mobile.
- Semantic status colors used only for meaningful states.

See the design system document in the design directory.

## Current implementation status

This repository is an early-stage project foundation. The current status is intentionally documented to distinguish planned capabilities from working software.

| Area | Status |
|---|---|
| Product concept and initial requirements | Documented |
| 13-screen UI/UX design direction | Prepared in Stitch; source exports are being organized |
| Design tokens and screen inventory | Documented in this repository |
| React frontend implementation | Not started |
| FastAPI backend | Not started |
| PostgreSQL integration | Not started |
| Dataset preparation pipeline | Not started |
| Trained ML models | Not started |
| SHAP explanations | Not started |
| Automated tests | Not started |
| Deployment | Not started |

**Important:** No production prediction model or live backend is included at this stage. Any future demo data must be clearly labelled as sample data.

## Repository structure

~~~text
ACADEX/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── .gitignore
├── design/
│   ├── ACADEX_DESIGN_SYSTEM.md
│   └── SCREEN_INVENTORY.md
└── docs/
    ├── ARCHITECTURE.md
    ├── DATASET_STRATEGY.md
    ├── MODEL_CARD_TEMPLATE.md
    ├── PRODUCT_REQUIREMENTS.md
    ├── PROJECT_OVERVIEW.md
    └── ROADMAP.md
~~~

## Getting started

The repository currently contains project documentation and design specifications; the runnable application scaffold has not yet been added.

To explore the project:

1. Read this README.
2. Review the product requirements.
3. Review the architecture plan.
4. Explore the design system and screen inventory.
5. Check the roadmap for planned implementation milestones.

Run instructions will be added when the frontend and backend scaffolds are committed.

## Responsible use and privacy

Academic data can be sensitive. The implementation should follow these principles:

- Collect only data needed for a clearly defined purpose.
- Do not commit real student records, credentials, or private datasets.
- Use synthetic or properly authorized data in development.
- Restrict access to student-level information.
- Document dataset provenance and permitted use.
- Evaluate model performance across relevant groups where data and methodology permit.
- Communicate uncertainty and limitations.
- Keep human review in the loop for consequential academic decisions.

## Roadmap

The planned development sequence is:

1. Finalize design assets and frontend foundation.
2. Implement student data models and API contracts.
3. Build data ingestion, validation, and exploratory analysis.
4. Train and evaluate baseline prediction models.
5. Add explainability and model tracking.
6. Integrate predictions into the application.
7. Complete analytics, reporting, and testing.
8. Deploy a documented demonstration.

See the roadmap document in the docs directory.

## Contributing

This is an actively evolving portfolio project. Suggestions, issue reports, and constructive feedback are welcome. Please read CONTRIBUTING.md before proposing changes.

## License

This project is licensed under the MIT License. See LICENSE.

---

**ACADEX** — Student Performance Intelligence System  
*Understand Performance. Predict Potential.*