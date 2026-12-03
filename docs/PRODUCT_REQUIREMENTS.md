# ACADEX — Product Requirements (Initial)

## 1. Product summary

ACADEX is a planned academic analytics platform for organizing student information, exploring academic performance, and presenting machine-learning estimates with clear explanations and limitations.

## 2. Primary problem

Academic performance information can be spread across multiple records. Users need a consistent way to explore trends, inspect individual records, and identify students who may benefit from additional academic support.

## 3. Users and permissions

| Role | Intended capabilities |
|---|---|
| Student | View own authorized academic information and permitted insights |
| Faculty / Advisor | Review assigned students and relevant academic indicators |
| Administrator | Manage authorized users, datasets, and institution-level settings |

Exact permissions must be implemented and enforced by the backend. Hiding a button in the frontend is not access control.

## 4. Core functional requirements

### Student records
- Create, view, update, and archive student records according to permissions.
- Search by student identifier and permitted profile fields.
- Filter and sort records.
- View individual academic history.
- Validate identifiers and numeric ranges.

### Data management
- Upload supported tabular files.
- Preview data before import.
- Map source columns to supported fields.
- Report missing, duplicate, and invalid records.
- Provide an import summary and downloadable error report.
- Preserve import history and data provenance.

### Prediction
- Accept only features supported by the selected model.
- Validate ranges, types, and missing values.
- Return the prediction, model identifier, and relevant metadata.
- Distinguish estimates from observed academic results.
- Return clear errors when required inputs are missing or incompatible.

### Explainability
- Provide feature-contribution explanations for supported models.
- Explain that feature contribution is not proof of causation.
- Avoid unsupported confidence claims.
- Keep model limitations visible.

### Analytics
- Show cohort-level trends and distributions.
- Define each metric and its denominator.
- Apply filters consistently across charts and tables.
- Avoid displaying metrics when the underlying data is insufficient.

### Reporting
- Generate student, cohort, and model evaluation reports.
- Include reporting period, data source, and generation timestamp.
- Respect user permissions and data minimization.

## 5. Non-functional requirements

- Responsive desktop, tablet, and mobile layouts.
- Accessible keyboard navigation and readable contrast.
- Secure authentication and role-based authorization.
- Server-side validation for all important inputs.
- Structured logs without sensitive student data.
- Reproducible model training and evaluation.
- Clear API error responses.
- Automated tests for critical workflows.

## 6. Initial MVP scope

The first usable release should focus on:

1. Student record management.
2. Validated CSV import.
3. Dataset cleaning and exploratory analysis.
4. A baseline academic score prediction task.
5. A separately defined academic risk classification task, if reliable labels are available.
6. Model evaluation and documentation.
7. Prediction API integration.
8. Basic dashboard and student-level results.

Advanced reporting, automated alerts, and broader institution management can follow after the core workflow is validated.

## 7. Acceptance principles

A feature is not complete merely because its screen exists. It should have:

- A defined user workflow.
- Validated inputs.
- Real data or clearly labelled demo data.
- Loading, success, empty, and error states.
- Permission checks where applicable.
- Tests or documented manual verification.

## 8. Out of scope for the initial release

- Automated high-stakes academic decisions.
- Claims that predictions guarantee outcomes.
- Production use of unvalidated models.
- Combining unrelated datasets without schema and population analysis.
- Using sensitive attributes without a documented lawful and ethical basis.