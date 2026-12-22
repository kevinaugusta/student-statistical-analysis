# Student Statistical Analysis and Survey Reliability

A semester 2 **Probability and Statistics** academic project that applies descriptive statistics, categorical inference, normality testing and survey reliability analysis using R and RStudio.

| Course | Semester | Year | Tools |
| --- | --- | --- | --- |
| Probability and Statistics (IS240) | 2 | 2025 | R, RStudio, R Markdown, ggplot2, readr, psych |

## Project overview

The original coursework used two instructor/course datasets: 100 student records and 200 survey responses across 30 question items. This portfolio investigates student characteristics, categorical distributions and associations, the normality of numerical variables, and instrument reliability.

**Data privacy:** the generation or redistribution status of the original course datasets could not be confirmed. Raw data, student IDs, original exam materials, local file paths and R session/history files are excluded. The public R Markdown notebook uses reproducible synthetic demonstration data by default; it does not reproduce the original results without authorized local inputs.

## Analytical methods

| Analysis | Technique |
| --- | --- |
| Descriptive statistics | Mean, median, all tied modes, standard deviation |
| Categorical visualization | Frequency distribution bar charts |
| Categorical inference | Chi-square goodness-of-fit and independence tests |
| Probability distribution | Shapiro-Wilk test and normal Q-Q plots |
| Survey reliability | Raw and exploratory auto-keyed Cronbach's alpha; corrected Spearman-Brown split-half coefficient |

## Visualization

![Aggregate categorical frequencies](visualizations/categorical-distributions.png)

This public-facing visualization was recreated from independently verified marginal counts, with no individual records included.

## Results from original course data

| Variable | Mean | Median | Shapiro-Wilk p-value |
| --- | ---: | ---: | ---: |
| GPA (IPK) | 1.915 | 1.965 | 0.000212 |
| Study time (Jam_Belajar) | 22.97 | 23 | 0.001750 |
| Travel time (Waktu_Tempuh) | 64.00 | 62.5 | 0.009368 |

All three normality tests rejected the normality null at the 5% significance level. None of the original categorical hypothesis tests was significant at 5%, but two independence tables have sparse expected counts and require cautious interpretation. These results do not establish population-level equivalence or causal relationships.

The reliability analysis was also independently reviewed. The corrected split-half coefficient is **-0.1235** after excluding ID and using all 30 question items; the unkeyed Cronbach's alpha is **-0.1333**. Exploratory data-driven keying produces approximately 0.3441, but there is no confirmed item scoring key. None of these estimates supports a reliable instrument. See the [analysis results and correction](docs/analysis-results.md).

## Repository files

- [R Markdown analysis](analysis/statistical-analysis.Rmd) – demonstration mode and local-data mode
- [Aggregate results](docs/analysis-results.md) – verified statistics, methodological correction and limitations
- [Categorical frequency table](results/categorical-frequencies.csv) – marginal counts only
- [Input and data privacy instructions](data/README.md)
- [Visualization](visualizations/categorical-distributions.png)

## Run the notebook

Install R and RStudio, open `analysis/statistical-analysis.Rmd`, and install the dependencies if needed:

```r
install.packages(c("rmarkdown", "knitr", "readr", "ggplot2", "psych"))
```

Knit the notebook in RStudio. It generates a clearly labeled synthetic demonstration in memory with a fixed seed. To use authorized original records, place your local files in `data/` using the expected filenames and set `use_demo_data: false` in the R Markdown parameters. Do not commit private inputs or record-level outputs.

## Validation and limitations

The portfolio notebook was refactored from the original coursework and has not been executed or knitted because an R runtime was unavailable. The original course data were checked locally, and the published numerical results were independently recomputed using pandas, NumPy and SciPy; the results match the original descriptive hypothesis-test p-values and correct the split-half selection issue. This work demonstrates academic statistical methods and does not claim a validated research instrument, population-level inference, or causal findings.
