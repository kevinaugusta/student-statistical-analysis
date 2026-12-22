# Original-course aggregate analysis results

## Validation scope

The original inputs contained 100 student rows (26 columns) and 200 survey rows (30 questions and a record ID). Underlying data provenance and publication authorization are unconfirmed, so results are presented only as aggregate summaries. No raw or identifying values are published. Hypothesis-test results were independently recalculated using Python (pandas, NumPy and SciPy), not a newly executed R notebook.

## Descriptive statistics

| Variable | N | Mean | Median | Sample SD | Modes (all ties) | Frequency per mode |
| --- | ---: | ---: | ---: | ---: | --- | ---: |
| IPK | 100 | 1.915 | 1.965 | 1.230 | Not published (low count) | 2 |
| Jam_Belajar | 100 | 22.970 | 23.000 | 10.382 | 20, 34 | 6 |
| Waktu_Tempuh | 100 | 64.000 | 62.500 | 30.160 | 60 | 8 |

The full modal lists are not included in this public portfolio when they reflect only a few records; the notebook computes them locally. The original source did not explicitly document units for study and travel time, so their reported values are left in source units.

## Chi-square goodness-of-fit

H0: equal category probabilities. Alternative: not all category probabilities are equal. Significance level: 0.05.

| Variable | Chi-square | df | p-value | Decision |
| --- | ---: | ---: | ---: | --- |
| Transportasi | 3.6800 | 5 | 0.596343 | Fail to reject |
| Fakultas | 5.9200 | 7 | 0.549121 | Fail to reject |
| Jenis_Kelamin | 0.0400 | 1 | 0.841481 | Fail to reject |

## Chi-square independence

H0: the two categorical variables are independent. Non-significance does not prove independence.

| Variable pair | Chi-square | df | p-value | Minimum expected count | Cells with expected count below 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Transportasi x Gaya_Hidup | 5.0680 | 15 | 0.991535 | 2.42 | 19/24 |
| Jenis_Kelamin x Kepuasan_Kuliah | 4.6103 | 4 | 0.329668 | 6.86 | 0/10 |
| Fakultas x Makanan | 22.0411 | 21 | 0.397142 | 1.36 | 29/32 |

The asymptotic chi-square tests are especially limited for transportation/lifestyle and faculty/food because 19 of 24 and 29 of 32 expected cells, respectively, are below 5. The coursework reported non-significant p-values; sparse-table results should not be treated as conclusive.

## Normality (Shapiro-Wilk)

H0: the numerical variable follows a normal distribution.

| Variable | W | p-value | Decision at 0.05 |
| --- | ---: | ---: | --- |
| IPK | 0.940667 | 0.00021177 | Reject normality |
| Jam_Belajar | 0.954827 | 0.00174971 | Reject normality |
| Waktu_Tempuh | 0.965052 | 0.00936781 | Reject normality |

All three are below 0.05. This is evidence against the normality null for the original sample.

## Reliability analysis: correction

There are 200 complete responses across 30 items with values from 1 to 5. ID is not a survey item.

| Metric | Recomputed coefficient | Interpretation |
| --- | ---: | --- |
| Cronbach's alpha, as coded | -0.133302 | Negative internal consistency estimate |
| Exploratory automatically oriented items (first correlation-matrix principal component) | 0.344117 | Low; orientation was chosen from data and has no confirmed instrument key |
| Pearson correlation of sums, questions 1–15 vs. 16–30 | -0.058141 | Weak negative association |
| Corrected Spearman-Brown coefficient | -0.123461 | Low/negative split-half reliability |

The original coursework reported approximately 0.34 for Cronbach's alpha after exploratory key handling and 0.2573 for split-half reliability. The submitted split-half code took data-frame columns 1–15 and 16–30; because column 1 is ID, the calculation included ID and omitted Question 30. The portfolio uses the exact 30 item names, splits them into two sets of 15, calculates the Pearson correlation of summed half scores, and applies the Spearman-Brown correction. The revised estimate is negative. The original value is retained here only as a historical reported result, not an endorsed finding.

Without a validated scoring key and construct documentation, automatic reverse-keying is only exploratory. The negative/raw and low exploratory coefficients do not demonstrate reliable measurement. The refactored R notebook's `psych::alpha(check.keys = TRUE)` output has not been independently executed in R. The 0.344117 figure above is a separate Python calculation using principal-component-based orientation, not a claimed fresh psych package result.

## Publication boundaries

Original exam documents, raw datasets, student identifiers, raw Q-Q plot points and R history/session files are omitted. The marginal chart was recreated from counts, not from a private screenshot. All public results are descriptive of the course records; sample representativeness and data provenance are unconfirmed. All revised notebook code and demo inputs remain separate from the original results.
