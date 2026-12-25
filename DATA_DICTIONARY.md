# Data dictionary

## Reading the results

- `alpha` is the target error rate expressed as a fraction. A value of 0.10 means 10%. The settings in the study are 0.05, 0.10 and 0.15.
- `audit_n` counts labelled target units used for calibration. A blank field means the row specifies no fixed audit budget.
- `violation_pct` is the percentage of calibrations for which the error among released target labels exceeded the target. A calibration releasing no labels counts as no violation.
- `release_pct` is the mean percentage of target evaluation units released per snapshot. In the ledger analysis each unit keeps its first released label. `any_date_violation_pct` counts calibrations that exceeded the target at least once. `final_issued_pct` measures coverage at season end.
- The results pool snapshots and folds within the specified group when applicable. The study used eight snapshots, 30 calibration draws and one full-audit-half oracle calibration per fold and date in the revised comparison.
- Columns ending in `_pct` are on a 0–100 scale. AUCs and fractions are on a 0–1 scale. A printed 0.0 may reflect rounding. A dash in a source table gives empty metric fields and `reported=0` in the numeric comparison.

## Manuscript tables

The nine [source tables](tables/) contain 109 data rows. Each matches the corresponding table in the manuscript. Numbering in `table_row` starts at 1 below the header. Some comparisons appear in several tables. Select the appropriate table before pooling or counting results.

| Table | Analytical CSV | Row definition and units |
| --- | --- | --- |
| [1](tables/table_01.csv) | [Domains](data/domains.csv) and [main classes](data/main_classes.csv) | Region or site and selected class shares. Counts refer to parcels, parcel-years or sampled pixels. Observation bounds preserve the reported range of medians. Only the leading classes are listed, so their shares need not add to 100%. |
| [2](tables/table_02.csv) | [Folds](data/folds.csv) | One transfer fold. Accuracy refers to the final snapshot. Domain AUC and the percentage in the overlap set are averaged across dates. W1 uses input time series and W2 uses predicted crop probabilities. The overlap threshold is 19. |
| [3](tables/table_03.csv), [4](tables/table_04.csv), [5](tables/table_05.csv), [8](tables/table_08.csv) | [Snapshot results](data/snapshot_results.csv) | One method and target group at α = 0.10. Tables 3 and 8 compare methods, Table 4 varies label-free settings, and Table 5 varies the audit budget. Of 232 entries, 227 report both metrics and five are unreported. |
| [6](tables/table_06.csv) | [Issued ledger](data/issued_ledger.csv) | One ledger rule and target group at 200 labels. The two percentages refer to any-date violations and season-end coverage. The study uses δ = 0.10 or allocates δ/8 to each date. |
| [7](tables/table_07.csv) | [Candidates](data/candidates.csv) and [target results](data/candidate_targets.csv) | One classifier and audit test, with separate target results by budget. The development score averages release at 100 and 200 labels across six groups. Worst violations span all tested budgets and error targets. |
| [9](tables/table_09.csv) | [Component tests](data/component_tests.csv) | Post-hoc test comparison on both classifiers. Worst violation spans eight groups, four budgets and three error targets. Release uses 100 labels and α = 0.10. US and French target values average three and four group summaries respectively. |

The 20 folds comprise four Brittany transfers, seven US state transfers, three US year transfers, two forward transfers and four French targets. The 2020 targets are Mayenne and Eure-et-Loir. These two folds joined development for the Table 7 selection, making 18 folds. Orne and Gers in 2021 form the second blind test.

## Additional experimental outputs

The [experiments](experiments/) folder contains one original CSV and four extracts from the printed numerical outputs of the analysis notebook. No missing experiment values were simulated. Where the notebook omitted output, only complete identified result blocks were used.

| File | Coverage |
| --- | --- |
| [table9_components.csv](experiments/table9_components.csv) | Original export in percent. `L` denotes boosted trees and `E` denotes ELECTS. `worst` is the maximum violation frequency. `BZH`, `US` and `FR` give release at 100 labels, with `FR400` adding the French target mean at 400 labels. |
| [audit_by_group.csv](experiments/audit_by_group.csv) | All nine tests on both classifiers for eight groups at 100 labels. Seven tests on ELECTS also have complete printed comparisons at 50, 200 and 400 labels. The latter results exclude `unit` and `binskip`. All rows use α = 0.10. |
| [audit_maxima.csv](experiments/audit_maxima.csv) | One group, budget and α that achieved the worst frequency for each classifier and test across the full experiment. The maximum can occur outside the subset shown in the previous file. |
| [ledger_by_group.csv](experiments/ledger_by_group.csv) | Nine ledger configurations for eight groups at 200 labels and α = 0.10. |
| [ledger_maxima.csv](experiments/ledger_maxima.csv) | A maximizing setting for each ledger configuration across the tested budgets and error targets. The last column is a fraction. |

### Test codes

| Code | Meaning |
| --- | --- |
| `naive` | Most permissive threshold meeting the empirical audit error target |
| `bin` | Binomial test treating units as independent |
| `bindeff` | Binomial test with a design effect |
| `binskip` | Binomial test with the block test’s minimum-block rule |
| `unit` | Block statistic with each unit treated as its own block |
| `block` or ledger `ref` | Block test with reference labels |
| `pp` | Prediction-powered audit test |
| `A1` | Wild cluster bootstrap |
| `A2` | Tuning weight estimated on source calibration data |

Ledger names begin with the classifier, then the test, then the timing rule. `date` calibrates each date independently, `cum` calibrates the issued map at δ and `cumb` uses δ/8 per date.

## Earlier development outputs

The [development](development/) folder preserves the original five CSV exports. These experiments preceded the revised block test, forward transfers and French blind tests. In particular, `geostop` here used the earlier design-effect calibration. The development `oracle` uses resampled blocks. The manuscript oracle uses all labels in the audit half. Keep the two versions separate.

| File | Interpretation |
| --- | --- |
| [table1_datasets.csv](development/table1_datasets.csv) | Four Brittany regions and seven US sites. Slash-separated acquisition counts follow 2019, 2020 and 2021. |
| [table_shift_diagnostics.csv](development/table_shift_diagnostics.csv) | 14 folds. `iid` describes held-out source data, `tg` the target, and `final` the last snapshot. `auc` and `overlap_gbm_tg` use the boosted domain classifier. `auc_lr` and `overlap_tg` refer to the log-linear alternative. `aoa_out_tg` is the fraction outside the area of applicability. |
| [table_methods_by_fold.csv](development/table_methods_by_fold.csv) | 747 method, group, fold and α combinations. `viol` and `rate` are fractions. The no-shift group evaluates held-out source data. |
| [table_methods_by_setting.csv](development/table_methods_by_setting.csv) | 147 pooled comparisons. `err_med` gives median error as a fraction where available. |
| [table_trim_sensitivity.csv](development/table_trim_sensitivity.csv) | 18 comparisons at density-ratio bounds `c` of 9, 19 and 49. The file does not specify α. |

Here `naive` applies an uncalibrated confidence threshold, `iid` uses source binomial calibration, `worstdom` takes the conservative source-domain threshold, `geow` uses geographic weights, and `dr` uses density-ratio weights. The suffix `_cl` indicates a cluster design effect. The `gs_` variants remove the area gate (`noaoa`), clip weights (`notrim`), omit the design effect (`nocl`) or use a log-linear model (`lr`). The number after `ref` gives the reference-label budget.

## Data checks

The table cells were checked against two manuscript copies. The 14 overlapping folds match the final accuracies, W1 domain AUCs and W1 overlap rates in Table 2 at the reported precision. Group means of the early fold results match all 147 early setting rows for both violation and release. All 72 numeric entries shared by the original component export and Table 9 agree. These checks concern the exported values. The underlying experiments were not rerun.
