# ACADEX — Model Card Template

Copy this document for every trained model version.

## Model identity
- Model name:
- Model version:
- Model type:
- Training date:
- Owner / maintainer:
- Code commit:
- Experiment tracking reference:

## Intended use
- Prediction task:
- Intended users:
- Intended decision-support context:
- Prediction time:
- Out-of-scope uses:

## Training data
- Dataset name and source:
- Dataset version:
- License:
- Population and collection context:
- Number of records:
- Feature schema:
- Target definition:
- Excluded features and rationale:

## Preprocessing
- Missing-value handling:
- Categorical encoding:
- Numerical scaling:
- Feature engineering:
- Split strategy:
- Leakage prevention checks:

## Evaluation
- Evaluation dataset:
- Cross-validation strategy:
- MAE / RMSE / R-squared for regression:
- Precision / Recall / F1 / ROC-AUC for classification:
- Calibration results, if applicable:
- Error analysis:
- Baseline comparison:

## Fairness and limitations
- Relevant subgroup evaluation:
- Known data limitations:
- Potential sources of bias:
- Population or domain shift risks:
- Features that may act as proxies:
- Limitations of explanations:

## Explainability
- Explanation method:
- Supported output:
- Important caveats:
- Confirmation that feature contribution is not causation:

## Deployment and monitoring
- Model artifact location:
- API version:
- Input schema version:
- Monitoring metrics:
- Retraining criteria:
- Rollback procedure:

## Approval
- Technical review:
- Responsible-use review:
- Release decision:
- Review date:

---

**Important:** Do not publish a model card with missing evaluation results represented as successful metrics. Clearly label sections that have not yet been evaluated.