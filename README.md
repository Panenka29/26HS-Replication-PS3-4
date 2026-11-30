# 26HS-Replication-PS3

# Social Media and Protest Participation in Russia

Replication package for Problem Set 3 in Empirical Methods at the University of Zurich. We use city-level data from 625 Russian cities to reproduce the main estimates in Enikolopov, Makarin, and Petrova (2020) on the relationship between VK adoption and protest participation in December 2011.

## Repository contents

| File | Purpose |
| --- | --- |
| `Replication_code.Rmd` | Runs the first-stage, IV, and OLS regressions and generates the results used in Table 1 and Figure 1 of our report. |
| `socialmedia_data_main.dta` | City-level dataset from the authors’ replication package, used as the input to the analysis. |
| `README.md` | Data source, setup instructions, and guide to the outputs. |

## How to run the replication

1. Download or clone the repository. Keep `socialmedia_data_main.dta` in the same folder as `Replication_code.Rmd`.
2. Open RStudio and install the required packages once:

   ```r
   install.packages(c("haven", "ggplot2", "ivreg", "sandwich", "lmtest", "car", "knitr"))
   ```

3. Open `Replication_code.Rmd` in RStudio. Select **Session → Restart R**, then **Run → Run All** to execute the chunks from top to bottom. The notebook reads the Stata dataset directly and prepares the control variables before estimating the models.

## Where to find the results

- **Table 1 of our report** combines selected columns from three tables displayed in the notebook. The first-stage results come from column 5 of `table_I`. The protest-incidence results come from columns 1 (IV) and 5 (OLS) of `table_IIA`. The results for the log number of protesters come from the same columns of `table_IIB`. As a quick check, the IV and OLS coefficients on VK use are **0.466 and 0.060** for protest incidence and **1.911 and 0.377** for the log number of protesters.
- **Figure 1 of our report** is saved as `figure1_first_stage.pdf`. It plots the first-stage coefficients for the older, same-age, and younger cohorts relative to VK founder Pavel Durov. The error bars show approximate 95% confidence intervals based on standard errors clustered by region.

## Data source and reference

Enikolopov, R., Makarin, A., & Petrova, M. (2020). Social media and protest participation: Evidence from Russia. *Econometrica*, 88(4), 1479–1514.

[Published paper](https://doi.org/10.3982/ECTA14281) · [Authors’ original replication package — Data and Programs (ZIP)](https://onlinelibrary.wiley.com/action/downloadSupplement?doi=10.3982%2FECTA14281&file=ecta200145-sup-0002-dataandprograms.zip)
