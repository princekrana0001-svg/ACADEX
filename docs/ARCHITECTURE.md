# ACADEX — Planned System Architecture

> This document describes the intended architecture. It is not a description of an already deployed system.

## 1. High-level components

- **Frontend:** React + TypeScript application for navigation, forms, tables, charts, and user workflows.
- **API:** FastAPI service for authentication integration, validation, business rules, and application endpoints.
- **Database:** PostgreSQL for authorized student records, academic events, imports, prediction metadata, and audit information.
- **ML pipeline:** Python pipelines for dataset validation, preprocessing, training, evaluation, and inference.
- **Experiment tracking:** MLflow for experiment metadata and model evaluation.
- **Data versioning:** DVC where appropriate for reproducible dataset and model workflows.

## 2. System context

~~~mermaid
flowchart TD
    U[Students / Faculty / Admins] --> FE[React + TypeScript Frontend]
    FE --> API[FastAPI Backend]
    API --> DB[(PostgreSQL)]
    API --> ML[Prediction Service]
    ML --> PIPE[Preprocessing + Trained Model]
    PIPE --> EXP[MLflow Experiment Tracking]
    ING[CSV / Approved Dataset] --> VAL[Data Validation Pipeline]
    VAL --> DB
    VAL --> PIPE
~~~

## 3. Suggested backend modules

- auth: identity integration, sessions, and authorization.
- students: student profiles and academic records.
- datasets: upload metadata, validation, and import history.
- analytics: aggregations and metric definitions.
- predictions: inference requests and prediction history.
- models: model registry metadata and version selection.
- reports: report generation and export.
- notifications: user notification preferences and records.
- audit: security-relevant and data-change events.

## 4. Suggested ML workflow

~~~mermaid
flowchart LR
    A[Approved Dataset] --> B[Schema and Quality Checks]
    B --> C[Exploratory Analysis]
    C --> D[Train / Validation / Test Split]
    D --> E[Preprocessing Pipeline]
    E --> F[Baseline Models]
    F --> G[Evaluation and Error Analysis]
    G --> H[Model Review]
    H --> I[Versioned Model Artifact]
    I --> J[Inference API]
~~~

All preprocessing must be fitted using training data only. Splits should reflect the data collection process and avoid leakage between related records where applicable.

## 5. Prediction tasks

### Regression
Estimate a defined academic score from features that are available at prediction time.

Candidate metrics:
- MAE
- RMSE
- R-squared

### Classification
Estimate a clearly defined academic risk or outcome category only when defensible labels exist.

Candidate metrics:
- Precision
- Recall
- F1-score
- ROC-AUC, where appropriate
- Confusion matrix and calibration analysis

Regression and classification are separate tasks and require separate target definitions and evaluation.

## 6. Data flow

1. An authorized user uploads a dataset.
2. The API validates file type, size, and access rights.
3. A data pipeline inspects schema, types, missingness, and duplicates.
4. The user reviews validation findings and column mappings.
5. Approved records are stored with provenance metadata.
6. A prediction request is validated against a specific model's feature schema.
7. The inference service applies the saved preprocessing pipeline and model.
8. The API returns the estimate, model version, and supported explanation metadata.
9. The application presents the result with limitations and human-review guidance.

## 7. Security and privacy

- Store secrets in environment variables or a secrets manager.
- Never commit .env files or credentials.
- Enforce authorization in the backend.
- Restrict access to student-level records.
- Validate uploaded files and limit size.
- Avoid logging personal or academic data unnecessarily.
- Use synthetic data for examples and screenshots.
- Define retention and deletion policies before production use.

## 8. Initial repository evolution

The implementation can be introduced incrementally:

- frontend/ — React application.
- backend/ — FastAPI service.
- ml/ — data, training, evaluation, and inference code.
- docs/ — product, architecture, and model documentation.
- tests/ — automated tests.

The exact structure should be finalized when the first executable scaffold is created.