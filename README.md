# BMIDAS-GIGG-toolbox

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22149453.svg)](https://doi.org/10.5281/zenodo.22149453)

A MATLAB toolbox for the Bayesian MIDAS models in **Kohns and Potjagailo (2025), _Flexible Bayesian MIDAS: time-variation, group-shrinkage and sparsity_**, *Journal of Business & Economic Statistics* 43(4), 1034–1050.

The toolbox runs a pseudo-real-time nowcasting exercise for UK GDP growth using a MIDAS regression with

- a **stochastic-volatility trend-cycle decomposition** of the target,
- a **GIGG (group-inverse-gamma-gamma) prior** on the MIDAS coefficients, giving group-level shrinkage across indicators and within-group shrinkage across lags,
- an optional **ex-post group sparsification** step (group-SAVS),

and evaluates nowcasts along a stylised intra-quarter data release calendar.

Alternative specifications (horseshoe prior, Mogliani–Simoni MAL prior, no trend, no stochastic volatility, U-MIDAS lag structure, Student-*t* errors) are all available as switches in `Main.m`, so the toolbox covers the full set of models reported in the paper.

---

## Requirements

| | |
|---|---|
| MATLAB | R2020b or newer (uses `tiledlayout`, string arrays, `dateshift`) |
| Statistics and Machine Learning Toolbox | **required** — `gamrnd`, `quantile`, `pca`, `heatmap`, `tcdf` |
| Parallel Computing Toolbox | **recommended** — the evaluation loop is a `parfor` over quarters (see [Running without the Parallel Computing Toolbox](#running-without-the-parallel-computing-toolbox)) |



## Toolbox layout

```
Main.m                       Main estimation + evaluation script  <- start here
dm_eval_simplified.m         Post-hoc comparison of several saved model runs
Data/
  BMIDAS_data_public.xlsx    Public data subset (see "Data" below)
functions/                   Samplers, MIDAS utilities, scoring and plotting helpers
output/                      Created on first run; one sub-folder per specification
```

---

## Quick start

1. Launch MATLAB and **set the working directory to the toolbox root**. This matters: `Main.m` resolves `output/`, `Data/` and `functions/` relative to the current directory.

   ```matlab
   cd /path/to/BMIDAS-GIGG-toolbox
   ```

2. Open and run the main script:

   ```matlab
   Main
   ```

   Nothing needs to be edited to get a first run — the defaults reproduce the baseline **T-SVt-BMIDAS with GIGG prior and ex-post sparsification**, estimated on the public data.

3. When it finishes, results and figures are written to a sub-folder of `output/` named after the specification, e.g.

   ```
   output/T_fixed_SV_OBS_fixed_SV_norm_BMIDAS_almon_gigg_hier_a_data_actlabmort_postspars_yes/
   ```

### First run: use a short test configuration

The defaults (`MCMC = 1000`, `BURNIN = 1000`, full evaluation sample from 2007Q1) estimate the model separately for every quarter in the evaluation window and every release date within each quarter — this takes **hours**. To check that everything works end to end in a few minutes, temporarily set:

```matlab
eval_full = 0;    % line ~106: evaluate only the latest quarter instead of the full sample
MCMC      = 200;  % line ~273
BURNIN    = 200;  % line ~274
```

---

## Configuring `Main.m`

All user choices live in the top ~275 lines of `Main.m`; everything below the `Automatic from here` banner runs unattended.

### 1. Sample and evaluation window (lines ~37–43)

```matlab
beg_s        = 'Mar-1997';      % first quarter of the estimation sample
end_s        = 'Jun-2023';      % last quarter of the estimation sample
beg_eval_per = '31-Mar-2007';   % first quarter of the out-of-sample evaluation
```

Quarters are denominated by their last month (`Mar`, `Jun`, `Sep`, `Dec`).

### 2. Indicator groups (lines ~45–60)

Toggle whole groups of monthly indicators on or off:

```matlab
sur  = 0;   % surveys (CBI, PMI, GfK) -- NOT in the public data, keep at 0
act  = 1;   % activity and trade      (IoP, IoS, Exp, Imp)
lab  = 1;   % labour market           (UR, EMP, Vacancies, Hours)
mort = 1;   % mortgage approvals      (Mortgage)
```

Individual series within a group are edited in the `Vara` / `Varl` / `Varmt` cell arrays just below. Group selection is recorded in the output folder name via a data tag (`data_actlabmort`, `data_suractlabmort`, …); changing the composition *within* a group is **not** reflected in the folder name, so rename or move such runs yourself to avoid overwriting.

### 3. Release calendar (lines ~103–147)

`pseudo_cal = 1` uses the stylised intra-quarter release calendar (the paper's baseline): `cal.*_delay` gives each series' publication lag in months at quarter end, and `cal.*_pubseq` gives the within-month release ordering. `pseudo_cal = 0` instead nowcasts only the latest quarter from whatever data are currently available.

`input.mstart` / `input.mend` set how far before and after the reference quarter the nowcast cycle runs; `input.mlags` sets how many monthly lags enter each quarterly observation.

### 4. MIDAS lag polynomial (lines ~175–186)

```matlab
midas_type = "almon";   % "almon" (3rd-degree Almon polynomial, endpoint-restricted) | "umidas"
poly       = 4;         % polynomial degree
post_spars = "yes";     % ex-post group sparsification: "yes" | "no"
```

### 5. Priors (lines ~189–270)

| Setting | Options | Default |
|---|---|---|
| `prior.midas` | `"gigg"`, `"horseshoe"`, `"MAL"` | `"gigg"` |
| `prior.gigg_hyper` | `"fixed"`, `"hier_a"`, `"hier_b"`, `"hier_a_b"` | `"hier_a"` |
| `prior.trend_sv` | `"none"`, `"fixed_SV"`, `"PC"` | `"fixed_SV"` |
| `prior.sv_obs` | `"none"`, `"fixed_SV"`, `"PC"` | `"fixed_SV"` |
| `prior.tail_type` | `"norm"`, `"terr"` | `"norm"` |

`"PC"` selects penalised-complexity hierarchical priors on the volatility-of-volatility parameters (tightness via `xi_g`, `xi_h`); `"fixed_SV"` uses the fixed variances `V_omegag`, `V_g0`, `V_tau0`, `V_omegah`, `V_h0`. Hyperparameters for the hierarchical GIGG options follow the paper. Prior settings belonging to switched-off components are simply ignored.

### 6. MCMC (lines ~272–274)

```matlab
MCMC   = 1000;   % retained draws
BURNIN = 1000;   % discarded draws
```

---

## Output

Each run writes into `output/<specification>/`:

| File | Contents |
|---|---|
| `results.mat` | The `output` struct: predictive draws, residuals, CRPS, inclusion probabilities, trend/SV paths, dates |
| `Figure_Eval_Metrics.pdf` | RMSFE and CRPS across the nowcast cycle, by subsample |
| `Figure_InclProb.pdf` | Heatmap of posterior group inclusion probabilities |
| `Figure_Trend_decomp.pdf` | Posterior trend, cycle and stochastic volatility (skipped when `prior.trend_sv = "none"`) |
| `eval_results_abs_<date>.xlsx` | Absolute RMSFE and CRPS by subsample |
| `dm_results_vs_MS_<date>.xlsx` | Ratios vs. the MS benchmark with Diebold–Mariano stars (only if that benchmark run exists) |

Subsamples are *Full*, *GFC*, *Tranquil* (2010–2019), *Pandemic* (2020–) and *Pre* (–2019).

Figures are produced **per specification**, not as combined model-comparison charts.

### Getting the benchmark-relative tables

The relative/DM columns require a compatible Mogliani–Simoni benchmark run to already exist on disk. To produce it, run `Main.m` once with

```matlab
prior.midas    = "MAL";
prior.trend_sv = "none";
prior.sv_obs   = "none";
```

keeping the sample, group selection and calendar settings identical. That writes `output/T_none_OBS_none_norm_BMIDAS_almon_MAL__<dataTag>_postspars_yes/`. Re-running your main specification afterwards will then pick it up and export `dm_results_vs_MS_<date>.xlsx`. Without it, the script warns and exports absolute scores only.

### Comparing several models

Once two or more specifications have been run and saved, `dm_eval_simplified.m` builds a combined Excel workbook of score ratios and DM statistics across subsamples. Edit the `model_spec` table at the top to list the display names and output folder names to compare, and set `benchmark_names` to the rows to use as benchmarks:

```matlab
model_spec = { ...
    'T-SV-fixed-GIGG-hier-a', 'T_fixed_SV_OBS_fixed_SV_norm_BMIDAS_almon_gigg_hier_a_postspars_yes', 'single'; ...
    'MS',                     'T_none_OBS_none_norm_BMIDAS_almon_MAL__postspars_yes',                'single'; ...
};
benchmark_names = ["MS"];
```

All listed runs must share the same evaluation sample and calendar, otherwise their score matrices are not conformable.

---

## Data

`Data/BMIDAS_data_public.xlsx` is the **public subset** of the dataset used in the paper, with three sheets:

- `quarterly` — dates plus `GDP_Q`, `CONS`, `INV`, `HOURS`
- `monthly` — dates plus `GDP_M`, `IoP`, `IoS`, `Exp`, `Imp`, `UR`, `EMP`, `Hours`, `Vacancies`, `AWE`, `Mortgage`
- `monthly_metadata` — the transformation code applied to each monthly series

The **survey indicators (CBI, PMI, GfK) are licensed and cannot be redistributed**, so they are absent here. Keep `sur = 0`; results reproduce the qualitative patterns of the paper but will not match the published numbers exactly.

If you hold the full dataset, place it at `Data/BMIDAS_data.xlsx` and switch the `readtable` calls at the top of `Main.m` (lines ~27–33) to the commented-out block that points at it. That path is covered by `.gitignore`, so the restricted data will not be committed.

Missing monthly observations are imputed with a PCA/EM step (`fillmisspca`, 6 principal components) before estimation.

---

## Running without the Parallel Computing Toolbox

`Main.m` opens a pool of 6 workers before the evaluation loop:

```matlab
desiredWorkers = 6;
pool = gcp('nocreate');
...
```

Without the toolbox this block errors. Comment out lines ~312–319; the `parfor` at line ~328 then executes serially, producing identical results but taking considerably longer. With the toolbox, set `desiredWorkers` to at most the number of physical cores on your machine.

---

## License

Released under the GNU General Public License v2.0 — see [LICENSE](LICENSE).

---

## Citation

If you use this toolbox in your work, please cite:

```bibtex
@article{kohns2025flexible,
  title   = {Flexible Bayesian MIDAS: Time-Variation, Group-Shrinkage and Sparsity},
  author  = {Kohns, David and Potjagailo, Galina},
  journal = {Journal of Business \& Economic Statistics},
  volume  = {43},
  number  = {4},
  pages   = {1034--1050},
  year    = {2025},
  doi     = {10.1080/07350015.2025.2467898}
}
```

To cite the software itself, use the archived release on Zenodo. The DOI below
is the *concept* DOI: it always resolves to the most recent version.

```bibtex
@software{bmidas_gigg_toolbox,
  title     = {{BMIDAS-GIGG-toolbox}},
  author    = {Kohns, David and Potjagailo, Galina},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22149453},
  url       = {https://doi.org/10.5281/zenodo.22149453}
}
```

David Kohns (Aalto University) · Galina Potjagailo (Bank of England)
