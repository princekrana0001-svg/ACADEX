# ACADEX — Dataset Strategy

## Purpose

Choose datasets that support a clearly defined academic prediction task while preserving provenance, reproducibility, and responsible use.

## Candidate sources

### 1. UCI Student Performance
Source: https://archive.ics.uci.edu/dataset/320/student+performance

Potential use:
- Initial exploratory data analysis.
- Understanding academic, study-time, and attendance-related variables.
- Baseline score-prediction experiments, subject to target and feature review.

### 2. Open University Learning Analytics Dataset (OULAD)
Source: https://analyse.kmi.open.ac.uk/open_dataset

Potential use:
- Further learning-analytics experiments.
- Exploring assessment and virtual learning environment activity.
- Studying outcome definitions and temporal data structures.

### 3. Students Performance in Exams
Source: https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

Potential use:
- Separate benchmarking experiments.
- Exploring score distributions and preparation-related attributes.

These sources represent different populations and data collection processes. They should be evaluated independently before any cross-dataset comparison.

## Dataset selection checklist

For every candidate dataset, record:

- Dataset name and source URL.
- Publisher and publication date, if available.
- License and permitted use.
- Population and collection context.
- Row and column counts.
- Feature definitions and data types.
- Target definition.
- Missing-value patterns.
- Duplicate and outlier handling.
- Sensitive or proxy attributes.
- Known limitations and potential biases.

## Leakage prevention

- Define the prediction moment before selecting features.
- Exclude any feature that reveals or is derived from the target after the prediction moment.
- Split data before fitting preprocessing transformations.
- Fit imputers, encoders, scalers, and feature selection on training data only.
- Use group-aware or time-aware splits when the data structure requires them.
- Keep the final test set separate from model selection.

## Regression task

The target must be a clearly defined score with a documented scale and prediction time.

Candidate evaluation:
- MAE
- RMSE
- R-squared
- Residual analysis

## Classification task

A risk label must be grounded in observed outcomes or an explicitly documented institutional definition. Do not invent labels merely to make a classifier possible.

Candidate evaluation:
- Precision
- Recall
- F1-score
- Confusion matrix
- ROC-AUC when appropriate
- Calibration and threshold analysis

## Combining datasets

Do not directly concatenate unrelated datasets.

Before any combined analysis:
1. Compare population and collection context.
2. Compare feature meanings and measurement scales.
3. Compare outcome definitions.
4. Identify missing and incompatible fields.
5. Document domain shift and sampling differences.
6. Decide whether separate models or a carefully justified harmonization process is more appropriate.

## Data privacy

- Do not commit private or identifiable student data.
- Use public datasets only within their license terms.
- Use synthetic records for screenshots and development examples.
- Keep raw data out of Git unless its license and repository policy explicitly permit it.
- Document data retention and access controls before production use.