# ACADEX — Development Roadmap

This roadmap is a proposed sequence. Items are not marked complete until implemented and verified.

## Phase 0 — Product foundation
- [x] Define product name, category, and tagline.
- [x] Prepare initial product requirements.
- [x] Define the 13-screen UI/UX scope.
- [x] Document initial design tokens.
- [x] Create repository foundation.
- [ ] Add exported design screen source files to the repository.

## Phase 1 — Frontend foundation
- [ ] Create React + TypeScript + Vite application.
- [ ] Implement ACADEX design tokens and typography.
- [ ] Build shared sidebar, header, navigation, and theme system.
- [ ] Implement responsive application shell.
- [ ] Add route structure and reusable components.
- [ ] Add loading, empty, error, and success states.

## Phase 2 — Data and backend foundation
- [ ] Create FastAPI application.
- [ ] Configure PostgreSQL and SQLAlchemy.
- [ ] Define student and academic record schemas.
- [ ] Add Pydantic request and response validation.
- [ ] Implement authorized student CRUD endpoints.
- [ ] Add API tests and database migrations.

## Phase 3 — Dataset engineering
- [ ] Review candidate dataset licenses and documentation.
- [ ] Select an initial dataset and define its target.
- [ ] Build schema and data-quality checks.
- [ ] Perform exploratory data analysis.
- [ ] Build preprocessing pipelines.
- [ ] Document data provenance and limitations.

## Phase 4 — Machine learning
- [ ] Establish baseline regression model.
- [ ] Compare appropriate regression models.
- [ ] Define a defensible classification target if data supports it.
- [ ] Compare classification baselines.
- [ ] Use cross-validation and leakage-safe evaluation.
- [ ] Perform error analysis and fairness checks.
- [ ] Track experiments with MLflow.
- [ ] Document the selected model using a model card.

## Phase 5 — Prediction integration
- [ ] Build a versioned inference service.
- [ ] Validate prediction input schemas.
- [ ] Add prediction history.
- [ ] Integrate supported SHAP explanations.
- [ ] Display uncertainty and model limitations appropriately.
- [ ] Connect Prediction Studio and Results screens.

## Phase 6 — Analytics and reporting
- [ ] Connect dashboard metrics to database queries.
- [ ] Implement academic analytics filters.
- [ ] Implement risk review workflows.
- [ ] Add report generation and export.
- [ ] Add persistent notifications and preferences.

## Phase 7 — Quality and release
- [ ] Add end-to-end Playwright tests.
- [ ] Test responsive breakpoints and accessibility.
- [ ] Review authentication and authorization.
- [ ] Add Docker configuration.
- [ ] Prepare deployment and environment documentation.
- [ ] Publish a demo using synthetic or authorized data.
- [ ] Update README with verified setup and demo instructions.

## Release principle

A milestone should only be marked complete when the feature is implemented, tested, and documented. Planned technology or screen designs must not be represented as completed functionality.