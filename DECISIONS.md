# Project decision log

## Plan after the progress talk

Existing notebooks and results document the initial experiment and validation checks.

The current findings come from one data split and one forest training seed. Human decision benefit has not been measured.

### Next experiment

Retrain both forests using training seeds 43 and 44.

Keep the existing training/test split, molecular descriptors, artificial marker assignments, and forest settings fixed except for the forest training seed. This isolates variation from model training.

For each seed, compare:
- Mean absolute prediction error under preserved, removed, and reversed marker associations.
- Mean absolute prediction change when flipping the marker.
- Percentage of compounds with an absolute marker effect of at least 0.5 logS.

Save each run separately so the original results remain available.

Review these results before extending the explanation audits.