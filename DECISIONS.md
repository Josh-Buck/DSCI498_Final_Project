# Project decision log

Decisions are listed in the order I made them. Entries 1 to 8 were recorded in my pre-analysis plan (docs/pre_analysis_plan.md) before I fit any model. Later entries were made after seeing results, and exploratory work is labeled as such. I planned the early design with AI assistance, as described in my AI-use reflection.

## 1. Research question and stakeholder
**Decision:** Test whether short SHAP and LIME explanations keep evidence of a planted nonchemical shortcut, for a pharmaceutical scientist prioritizing compounds for laboratory solubility testing, using the simplicity principle.
**Why:** A planted shortcut gives a known ground truth to check explanations against. Lombrozo (2007) suggests people prefer explanations with fewer causes, which may drop a cause that matters. I worked alone and used practitioner literature instead of interviews.
**Where:** Pitch, proposal, stakeholder_notes.md

## 2. Data
**Decision:** Use the authors' AqSolDB file (9,982 compounds, logS target) with its 17 molecular descriptors. Exclude identifiers and the SD, Occurrences, and Group fields.
**Why:** AqSolDB is public, curated, large, and chemically diverse. The excluded fields describe measurements or identity, not chemistry.
**Where:** 01_solubility_baseline.ipynb

## 3. Train/test split
**Decision:** A fixed 80/20 split grouped by InChIKey, seed 42.
**Why:** Keep each compound on one side of the split. There were no duplicate InChIKeys, so this behaved like a random split. Related compounds such as salts may still appear on both sides.
**Where:** 01_solubility_baseline.ipynb

## 4. Models
**Decision:** Two random forests with identical settings (100 trees, min_samples_leaf 3, max_features 1.0, seed 42), one with descriptors only and one with descriptors plus the marker. No tuning.
**Why:** Matching settings isolates the effect of adding the marker. The goal was a controlled comparison, not the most accurate solubility model. The individual setting values were chosen during planning, and no reason for each specific value was recorded.
**Where:** 01_solubility_baseline.ipynb

## 5. Planted marker
**Decision:** A binary synthetic_source marker that matches the high/low solubility label (split at the training median) with probability 0.90. Realized training agreement was 89.6%.
**Why:** A strong but imperfect shortcut lets the forest benefit from the marker while the descriptors still matter, so the marker has to compete with chemical features in an explanation. The exact value of 0.90 was chosen during planning, and no further reason was recorded.
**Where:** 01_solubility_baseline.ipynb

## 6. Test conditions
**Decision:** Evaluate the same trained forest on the same held-out compounds with the marker association preserved, randomized, or reversed. (The plan calls randomized "independent", and the code calls it "removed".)
**Why:** These represent a shortcut that still works, one that carries no information, and one that misleads, which tests whether explanations hold up when conditions change. The preserved and reversed markers use the outcome, so they are stress tests, not deployment estimates.
**Where:** 01, 04, and 08 notebooks

## 7. Faithfulness test
**Decision:** Flip only the marker with descriptors fixed. Call a compound marker-sensitive if its prediction changes by at least 0.5 logS. Among sensitive compounds, count how often top-three explanations omit the marker, with top one and top five as checks. Report continuous effects too, and report results even if no omissions occur.
**Why:** The flip test directly measures the model's dependence on the marker. The 0.5 logS threshold is an operational audit choice made before any model was fit, and no reason for the exact value was recorded. In the report I justify it as about a 3.2-fold change in concentration, comparable to the measurement spread reported for AqSolDB. Several display lengths show whether the result depends on the choice of k.
**Where:** Pre-analysis plan, 02 and 03 notebooks

## 8. Robustness seeds
**Decision:** Plan to retrain both forests with seeds 43 and 44, keeping the split and marker assignments fixed.
**Why:** Check that the model's dependence on the marker is not specific to one fitted forest.
**Where:** Pre-analysis plan

## 9. Explanation audit sample
**Decision:** Explain 200 randomly sampled held-out compounds (seed 2026), the same compounds for SHAP and LIME. I committed this plan to the repository before computing any explanations.
**Why:** A shared sample allows a direct comparison between methods. The size of 200 was chosen during planning, and no reason was recorded.
**Where:** 02_explanation_audit.ipynb (plan cell)

## 10. SHAP method
**Decision:** Switch from exact TreeSHAP to sampled permutation SHAP (1,184 evaluations per compound, 100 training compounds as background).
**Why:** TreeSHAP failed my reconstruction check for 1 of 200 compounds (0.015 logS). I traced the error to reduced-precision tree thresholds. I recorded the switch before computing marker rankings and did not remove any compounds.
**Where:** 02_explanation_audit.ipynb

## 11. LIME settings
**Decision:** Regression mode, all 18 features, the marker as a category, descriptors kept continuous, 5,000 samples, LIME's default kernel width, and weighted ridge regression.
**Why:** With continuous descriptors, the marker coefficient can be converted into a predicted 0 to 1 change and compared directly with the flip test.
**Where:** 03_lime_audit.ipynb

## 12. Permutation importance
**Decision:** Shuffle each feature 20 times across all held-out compounds under each marker condition, and measure the change in MAE.
**Why:** It provides a global baseline. It answers a different question than the local methods, so I report it separately.
**Where:** 04_global_importance.ipynb

## 13. Follow-up checks (exploratory)
**Decision:** After the initial results, I tested LIME kernel widths from 0.1 to 1.0 with fresh validation samples, compared sampled SHAP with TreeSHAP, repeated some compounds with a larger SHAP budget, and correlated attribution size with the flip effect.
**Why:** To check whether the initial findings depended on these settings. I dropped the 0.10 LIME width as degenerate, because its effective sample size was about one.
**Where:** 05_validation_checks.ipynb

## 14. Seed robustness results
**Decision:** I ran the planned seed check from entry 8.
**Why:** Mean absolute flip effects were 0.984, 0.990, and 0.985 logS for seeds 42, 43, and 44, and the ordering of errors across conditions was the same. The model's dependence on the marker was stable, so I extended the explanation audits. I did not repeat the explanations for the other seeds.
**Where:** 07_forest_seed_robustness.ipynb

## 15. Explanations under changed conditions (exploratory)
**Decision:** Explain the same 200 compounds under the randomized and reversed conditions. For randomized, reuse the explanation that matches each compound's marker value.
**Why:** To test whether explanation behavior holds up when the shortcut stops working. The LIME runs reused seeds, so stable LIME ranks partly reflect this setup.
**Where:** 08_local_marker_explanations_conditions.ipynb

## 16. Magnitude diagnostics (exploratory)
**Decision:** Recompute correlations, AUROC, and below-threshold summaries in my own notebook.
**Why:** These values were first seen in an outside review, so I recomputed them so that every number in the report traces to my code.
**Where:** 09_magnitude_diagnotics.ipynb

## 17. Full test-set audit (exploratory)
**Decision:** Repeat the SHAP and LIME audit on all 1,997 held-out compounds with the same settings. LIME reused the original seeds for the 200 audit compounds and reproduced them exactly. SHAP used new seeds and saved results in checkpoints. The 200-compound audit remains the primary result.
**Why:** The below-threshold group in the original sample had only 64 compounds, so the full set gives more precise estimates.
**Where:** 10_full_test_audit.ipynb

## 18. Checkpoint validation
**Decision:** Validate each saved SHAP checkpoint against the model, inputs, and settings before reusing it, and recompute any that do not match.
**Why:** Reproducibility. Rerunning reproduced the reported results.
**Where:** 10_full_test_audit.ipynb

## Decided against
- **Tuning the forests:** this would break the controlled comparison and the plan.
- **Removing the compound that failed TreeSHAP's check:** I changed the method instead.
- **LIME's default binning of continuous features:** it would make the marker coefficient harder to compare with the flip test.