# ACADEX — Project Overview

## Product identity

- **Name:** ACADEX
- **Full name:** Student Performance Intelligence System
- **Category:** Education Technology / AI & Analytics
- **Tagline:** Understand Performance. Predict Potential.
- **Primary users:** Students, faculty members, academic advisors, and authorized academic administrators.

## Vision

Make academic information easier to understand and use by presenting transparent performance estimates, relevant trends, and explainable indicators that can support timely academic guidance.

## Problem context

Academic information is often distributed across assessment records, attendance systems, spreadsheets, and learning platforms. Reviewing these records manually can make it difficult to spot patterns or understand which factors are associated with academic outcomes.

ACADEX is being designed as a unified workspace to explore these signals and support informed academic conversations.

## Product objectives

1. Organize student academic information in a consistent structure.
2. Explore historical performance and learning patterns.
3. Experiment with supervised models for score estimation and risk classification.
4. Explain model outputs in a way that users can understand.
5. Present class-level and individual-level analytics.
6. Support data quality checks and reproducible ML experiments.

## Non-goals

ACADEX is not intended to:

- Guarantee a student's future marks.
- Replace teachers, academic advisors, or institutional judgment.
- Automatically make disciplinary, admission, grading, or progression decisions.
- Infer sensitive personal traits.
- Treat a risk score as a permanent label.

## User groups

### Students
May review their own academic information, understand performance trends, and see evidence-based suggestions where enabled.

### Faculty and academic advisors
May review authorized student records, understand potential support needs, and add context to model-generated indicators.

### Academic administrators
May review aggregated trends and reports according to their access permissions.

## Product principles

- **Clarity:** Explain metrics, units, and limitations.
- **Trust:** Distinguish observed records from model estimates.
- **Privacy:** Minimize collection and restrict access.
- **Fairness:** Evaluate model behavior and limitations.
- **Human oversight:** Keep consequential decisions with qualified people.
- **Reproducibility:** Track datasets, preprocessing, experiments, and model versions.

## Success criteria for an initial release

- Users can securely access authorized student records.
- Data imports are validated and errors are visible.
- Model evaluation is documented and reproducible.
- Prediction outputs identify the model version and relevant limitations.
- Explanations are available for supported model outputs.
- Dashboard metrics are traceable to documented data definitions.
- Core workflows work across desktop and mobile layouts.

## Current stage

Product definition and multi-screen UI/UX design are prepared. The production frontend, backend, database, data pipeline, trained models, and deployment are still planned work.