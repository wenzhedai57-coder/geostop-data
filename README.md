# GeoStop data for in-season crop mapping

This archive contains the reported results for *A hundred random labels, not unlabelled imagery, control the error rate of transferred in-season crop maps* by Wenzhe Dai. The study evaluates crop labels transferred across regions and years in France and the United States.

**Start with [the 20 transfer folds](data/folds.csv) and [the method comparisons](data/snapshot_results.csv).** For each method, read the violation frequency together with the share of units released. A method can avoid violations by withholding most predictions.

| Directory | Contents | Intended use |
| --- | --- | --- |
| [data](data/) | Numeric fields for the nine manuscript tables, site metadata and class mappings | Compare methods, audit budgets and target regions |
| [tables](tables/) | Tables 1–9 in the original row and column order | Check a value against the manuscript |
| [experiments](experiments/) | Further results from the revised analysis, including 312 group comparisons and 72 ledger records | Examine results by classifier, test and region |
| [development](development/) | Five earlier exports from the 14-fold development study | Trace earlier experiments and sensitivity checks |
| [sources](sources/) | Links to the source collections and a list of the four BreizhCrops Level-2A archives | Locate the underlying third-party data |

The [data dictionary](DATA_DICTIONARY.md) explains the units, denominators, method codes and differences between versions. The early 14-fold exports use a different calibration procedure. Use the revised results for comparisons with the manuscript.

## Reading an example

In [Table 5](tables/table_05.csv), the reference-label test with 100 labels in Brittany has the entry **3.1 / 27.9**. The error rate exceeded the 10% target in 3.1% of calibrations. The method released an average of 27.9% of target units. The two numbers appear in separate columns in [snapshot_results.csv](data/snapshot_results.csv).

## Coverage and limits

This release provides aggregate experiment data. It excludes the original satellite imagery, individual parcels and pixels, sampled IDs, train/test assignments, predictions, per-draw calibration records and model code. These files support checks of reported results. Repeating the full analysis would also require the underlying observations, exact samples and experiment workflow.

All CSV files use UTF-8. The manuscript values retain the reported precision. Empty result fields mark unreported entries. [SHA256SUMS.txt](SHA256SUMS.txt) lists file checksums for download verification.
