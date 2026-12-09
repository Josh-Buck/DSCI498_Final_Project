# Can Short Explanations Reveal a Planted Shortcut in Aqueous Solubility Prediction?

This is my final project for DSCI 498, explainable AI. This project tests whether short model explanations reveal a shortcut learned by a random forest. I trained two forests to predict aqueous solubility using AqSolDB. The first used molecular descriptors alone, and the second also received an artificial marker correlated with solubility. By flipping the marker while keeping each compound's descriptors fixed, I measured how much the model relied on it.

I used SHAP and LIME to explain individual predictions and permutation importance to measure how shuffling the marker affected overall prediction error. Across 1,997 held-out compounds, the marker changed the prediction by at least 0.5 logS for 1,343 compounds. Among those 1,343 cases, SHAP showed the marker in the top three for 99.3%, and LIME showed it for all of them. The marker also appeared in most explanations below that threshold, so seeing it in a short list told us little about how much it mattered for a given prediction.

## Reproducing the results

I ran these notebooks with Python 3.13.12. From the repository root, create an environment and install the pinned dependencies:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

**Review the results.** The CSVs and figures are included in the repository. See
the links below to inspect them without training the models or rerunning the
notebooks.

**Run a specific analysis.** From a fresh clone, run Notebook 01 first if the
analysis needs the trained models. It creates `artifacts/baseline_experiment.joblib`
locally. Later notebooks can use the committed intermediate results when their
inputs are available.

**Reproduce everything from scratch.** Run Notebooks 01 through 10 in order from
the repository root. Notebook 10 validates each saved SHAP checkpoint in
`results/full_test_audit/shap_chunks/` against the saved model artifact, ordered
test inputs, background sample, and explanation settings. It recomputes missing,
mismatched, or invalid chunks. To recompute every SHAP chunk, move the checkpoint
folder aside before running Notebook 10.

## Where to find the results

| Result | Location |
|---|---|
| Prediction error under each marker condition | [`results/baseline/model_scores.csv`](results/baseline/model_scores.csv) |
| SHAP and LIME under changed marker conditions | [`results/marker_condition_audit/condition_summary.csv`](results/marker_condition_audit/condition_summary.csv) |
| Top-k marker visibility across the full test set | [`results/full_test_audit/marker_presence_by_group.csv`](results/full_test_audit/marker_presence_by_group.csv) |
| Correlation between explanation magnitude and the direct marker-flip effect | [`results/full_test_audit/magnitude_summary.csv`](results/full_test_audit/magnitude_summary.csv) |
| Figures | [`figures/`](figures/) |

## Project records
- [Decision log](DECISIONS.md)
- [Pre-analysis plan](pre_analysis_plan.md)
- [AI-use reflection](AI_USE_REFLECTION.md)