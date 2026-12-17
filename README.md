# Econometrics-Project
# Econometrics Project: Female Labour Force Participation (FLFP)

Cross-country OLS of female labour force participation on development indicators
(World Bank WDI, 2022), with heteroscedasticity tests, diagnostic plots and
robust (HC3) standard errors. Two specifications are estimated: Model D (GDP per
capita in levels) and a variant using `log(gdppc)`.

## Data

Source: World Bank World Development Indicators (WDI), year 2022, fetched with `wbgapi`.

| WDI code | Variable | Description |
|---|---|---|
| SL.TLF.CACT.FE.ZS | `flfp` | Female labour force participation, % (dependent variable) |
| NY.GDP.PCAP.PP.KD | `gdppc` | GDP per capita, PPP (constant international $) |
| SP.DYN.TFRT.IN | `fertility` | Fertility rate |
| SE.SEC.ENRR.FE | `sec_edu` | Female secondary school enrolment |
| NV.SRV.TOTL.ZS | `services` | Services, % of GDP |
| SP.URB.TOTL.IN.ZS | `urban` | Urban population, % of total |
| SP.DYN.LE00.FE.IN | `life_exp` | Female life expectancy at birth |
| SP.POP.DPND | `dependency` | Age dependency ratio |
| SL.AGR.EMPL.FE.ZS | `agri_fem` | Female employment in agriculture, % |

Region dummies: `dummy_mena` (World Bank region `MEA`) and `dummy_ssa` (`SSF`).
Countries with a missing value in any model variable are dropped (listwise deletion).
Aggregates (regions, income groups) are excluded.

## Methods

1. Estimate Model D by OLS: `flfp` on all regressors above, with `gdppc` in levels.
2. Estimate the log model, which replaces `gdppc` with `log_gdppc`.
3. Test for heteroscedasticity with five tests:
   - Breusch-Pagan (F version)
   - Koenker studentized Breusch-Pagan (LM version)
   - White general test
   - Goldfeld-Quandt (two-sided)
   - Bartlett
4. Plot residuals vs. fitted values and a scale-location plot, each with a LOWESS trend.
5. Report coefficients with HC3 heteroscedasticity-robust standard errors.

## Repository structure

```
run_all.py            Reproduces all results and saves them to outputs/
requirements.txt      Python dependencies
src/data.py           WDI download (retry + CSV cache), merge, dummies, log_gdppc
src/models.py         Model D and log_gdppc OLS specifications
src/diagnostics.py    Heteroscedasticity tests, plots, HC3 summary
tests/smoke_test.py   Offline check on synthetic data
data/                 Cached WDI downloads (created on first run)
outputs/              Result tables and figures (created by run_all.py)
```

## How to run

### Locally

```bash
git clone https://github.com/uditaa887-ux/Econometrics-Project.git
cd Econometrics-Project
pip install -r requirements.txt
python run_all.py
```

### In Google Colab

```python
!git clone https://github.com/uditaa887-ux/Econometrics-Project.git
%cd Econometrics-Project
!pip install -q wbgapi
!python run_all.py
```

The first run needs internet access to download WDI data. Later runs use the cached
CSV files in `data/`. If the World Bank API returns a 502 error, wait a few minutes
and rerun; the code retries automatically and falls back to one indicator at a time.

To check the code without internet access:

```bash
python tests/smoke_test.py
```

## Outputs

After `python run_all.py`, the `outputs/` folder contains, for each model:

- `*_het_tests.csv`: heteroscedasticity test statistics, p-values and decisions
- `*_hc3_summary.txt`: regression table with HC3 robust standard errors
- `*_diagnostics.png`: residuals-vs-fitted and scale-location plots

## Notes and limitations

- Goldfeld-Quandt and Bartlett depend on how observations are sorted and split. Here
  they are sorted by fitted value (middle 20% dropped for Goldfeld-Quandt; Bartlett
  compares the lower and upper halves). Other choices can change the p-values.
- Breusch-Pagan, Koenker and White are one-sided by construction.
- P-values near 0.05 to 0.08 are weak evidence against homoscedasticity, not proof of
  constant variance. HC3 standard errors are reported for that reason.
- This is a single cross-section with a modest sample. The results show associations,
  not causal effects.
- Data revisions by the World Bank may change results slightly if the data is
  downloaded again later. The cached files in `data/` preserve the exact data used.

## Author

Udita (GitHub: [uditaa887-ux](https://github.com/uditaa887-ux))
