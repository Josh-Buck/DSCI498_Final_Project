# Solubility explanation project: plan before model results

Recorded on October 31, 2026, before fitting any project model. Later added to the project repo with minimal modifications. Source documentation and a preview of the data have been inspected. No project model results have been examined yet at this point.

## Question and hypotheses

For a pharmaceutical scientist auditing solubility predictions before prioritizing laboratory testing, do shorter explanations retain evidence of a deliberately planted nonchemical shortcut?

- H1: The model with a training-correlated source marker will have higher held-out prediction error when that association is removed or reversed than when it is preserved.
- H2: Among predictions that substantially depend on the marker, top-three SHAP or LIME summaries may omit the marker. The study will measure the omission frequency rather than presume simplification is harmful.

## Data and population

Use the authors' AqSolDB file at https://raw.githubusercontent.com/mcsorkun/AqSolDB/master/results/data_curated.csv.

Target: the provided Solubility field, expressed as log10 molar aqueous solubility (logS). This is a chemically diverse benchmark, not a collection exclusively of approved drugs.

Predictors: the 17 supplied molecular descriptors MolWt, MolLogP, MolMR, HeavyAtomCount, NumHAcceptors, NumHDonors, NumHeteroatoms, NumRotatableBonds, NumValenceElectrons, NumAromaticRings, NumSaturatedRings, NumAliphaticRings, RingCount, TPSA, LabuteASA, BalabanJ, and BertzCT.

Exclude identifiers, names, structural strings, SD, Occurrences, Group, and any other fields from the predictor matrix. Record missingness and duplicate identifiers. Remove rows with nonfinite target or descriptor values and report the count. Do not overwrite the source file. Keep matching InChIKey identifiers together when splitting. Use SMILES only as a fallback group identifier if necessary.

## Split, models, and constructed marker

Use a fixed 80/20 train/test group split with seed 42. No model tuning against the test set. Use two matched random forests, each with 100 trees, min_samples_leaf=3, max_features=1.0, and random_state=42. The chemistry-only model is a just a reference. The descriptor-plus-marker model is the focal explanation target.

Define high/low solubility using the training-set median only. Construct a binary synthetic_source marker that matches that high/low indicator with probability 0.90 in training. It is an intentionally label-derived experimental shortcut, not an available deployment feature or a true assay identifier.

Evaluate on the same held-out molecules under three constructed marker conditions: (1) aligned, with the same 0.90 agreement rule: (2) independent, sampled with probability 0.50 without using the held-out target: and (3) reversed, the complement of the aligned marker. Using labels to construct aligned/reversed evaluation conditions is part of the artificial stress test and must be disclosed: these scores are not deployment-valid performance estimates. Fixed marker seeds: 142 for train, 242 for aligned test, and 342 for independent test.

## Tests and comparisons

- Predictive performance: report MAE in logS units for both models on each marker condition. Use the same molecules for every comparison.
- Direct dependence: for each held-out molecule compute f(descriptors, marker=1) - f(descriptors, marker=0), keeping all molecular descriptors fixed. Report the mean and median absolute difference. This is a model-sensitivity reference, not a biochemical causal effect.
- Explanation simplicity: compare top-three SHAP and LIME feature summaries with their full-feature versions for the same focal model and inputs. Rank local features by absolute attribution. Also report top-one and top-five sensitivity analyses.
- Define a marker-sensitive prediction before results as absolute direct dependence at least 0.5 logS units. This is an operational audit threshold. Report continuous dependence too. If there are no such predictions, report that rather than change the threshold to find failures.
- Within marker-sensitive predictions, measure how often the marker is absent from each top-k explanation. A shortened display's omission is not automatically proof the full explanation method is unfaithful.
- Compare SHAP and LIME settings/baselines transparently. Their attribution values need not equal a single-feature flip effect, especially with interactions and different reference definitions.
- Permutation importance is a third, dataset-level inspection method. Report the change in held-out MAE and keep its units/scope separate from local attributions. Negative importance under a broken shortcut can indicate harmful reliance, not independence.

## Preliminary work and later work

For the proposal, first verify the dataset, run the paired model comparison, and measure direct marker sensitivity. Report exactly which explanation experiments have and have not been run. Explain the test design before reporting its results.

For the full project, implement SHAP/LIME summaries and permutation importance, inspect a predetermined evaluation sample, and repeat with additional prespecified seeds 43 and 44 for robustness. Record any design changes with reasons before new results.

Use practitioner literature to establish stakeholder tasks and assess whether source dependence is visible in an audit. No practitioner contact or interview has been conducted.