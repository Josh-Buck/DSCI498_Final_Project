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

Run the notebooks in numerical order from the repo root. Notebook 01 trains the two forests and creates `artifacts/baseline_experiment.joblib`, which later notebooks use. Notebook 10 extends the explanation audit to all 1,997 held-out compounds and reuses any existing SHAP checkpoints in `results/full_test_audit/shap_chunks/`.

## Where to find the results

| Result | Location |
|---|---|
| Prediction error under each marker condition | [`results/baseline/model_scores.csv`](results/baseline/model_scores.csv) |
| SHAP and LIME under changed marker conditions | [`results/marker_condition_audit/condition_summary.csv`](results/marker_condition_audit/condition_summary.csv) |
| Top-k marker visibility across the full test set | [`results/full_test_audit/marker_presence_by_group.csv`](results/full_test_audit/marker_presence_by_group.csv) |
| Correlation between explanation magnitude and the direct marker-flip effect | [`results/full_test_audit/magnitude_summary.csv`](results/full_test_audit/magnitude_summary.csv) |
| Figures | [`figures/`](figures/) |