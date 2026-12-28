# Time-Series Research Roundup — 2026-12-28

Run date: December 28, 2026, America/Chicago.

Coverage: December 18–28, 2026, as a recovery run after failed scheduled runs. The December 25 run identified these three papers but could not save its report. They are reverified here at the same versions; this is the first saved report, not a claim of new research updates since December 25. No additional qualifying December 25–28 work was verified in the searches used for this run.

Previous-report check: read all files under `topics/chatgpt-reports`, including its README; no dated reports in any naming format existed before this run. Automation memory and the failed-run findings were also consulted. The README's older filename convention is superseded by the requested `time-series-roundup-YYYY-MM-DD.md` convention.

## Overview

Three recent preprints offer practical evidence about hierarchical forecasting, correction layers, and transformer design. The hierarchical study includes both an ARIMA reconciliation baseline and hierarchical transformers. CorrNet offers a modular correction approach, while the architecture study cautions against assuming a representation improvement transfers to forecasting. Findings below are the authors' results, not independent reproductions.

## 1. Probabilistic End-to-End Hierarchical Forecasting with Conditional Flow Matching

- Original preprint: December 21, 2026. Version reviewed: **arXiv:2612.35874v1**; no subsequent revision listed when checked.
- Primary sources: [submission history](https://arxiv.org/abs/2612.35874), [exact-version paper](https://arxiv.org/html/2612.35874v1).

**Author findings.** HCFM generates coherent probabilistic forecast samples. HCFM-UNet has the lowest overall scaled CRPS on four of six datasets and an average 13.4% reduction against CLOVER. That percentage is a comparison with CLOVER, not ARIMA. Baselines include ARIMA with PERMBU-MinT reconciliation and hierarchical transformers.

**Practical implication and limits.** The study covers retail, traffic, tourism, employment and web traffic, with horizons from one daily step to 34 daily steps and quarterly/monthly tasks. Evaluation retrains on preceding data for three consecutive, nonoverlapping test blocks. This is useful evidence for aggregate/leaf uncertainty, but three blocks give limited temporal coverage. Coherence alone does not establish superior point accuracy or deployment cost.

**Why read it.** A direct comparison spanning classical reconciliation and neural approaches, with explicit attention to temporal evaluation. See Sections 5.1–5.3 and the implementation appendices before transferring rankings to another hierarchy. No independent code reproduction was performed here.

## 2. Adaptive Correction Learning for Time Series Forecasting with Future Exogenous Variables

- Original preprint: December 21, 2026. Version reviewed: **arXiv:2612.34208v1**; no subsequent revision listed when checked.
- Primary sources: [submission history](https://arxiv.org/abs/2612.34208), [exact-version paper](https://arxiv.org/html/2612.34208v1).

**Author findings.** CorrNet learns output corrections from future exogenous sequences using gating and variable weighting. Experiments cover 11 datasets across electricity prices, photovoltaic generation and residential load. Table III reports a 4.0% average MSE reduction when adding CorrNet to PatchTST across six PV/load datasets. The electricity-price investigation includes hourly data and a 24-hour horizon. The authors also test corrupted exogenous inputs.

**Practical implication and limits.** This is relevant when weather, load or generation forecasts are available at prediction time. Evaluate using archived forecasts available at each origin: realized future covariates would change the information set. Report results by horizon and covariate quality. The correction branch's stated linear scaling in variable count assumes fixed horizon, width and depth; it is not a complete runtime comparison.

**Why read it.** An accessible way to separate endogenous forecasting from external corrections. Applying this to ARIMA is our suggested experiment, not a demonstrated ARIMA result in this review. Code execution and reproducibility were not independently verified.

## 3. Deconstructing Time-Series Foundation Model: From Architecture to Attribution

- Original preprint: December 21, 2026. Version reviewed: **arXiv:2612.35789v1**; no subsequent revision listed when checked.
- Primary sources: [submission history](https://arxiv.org/abs/2612.35789), [exact-version paper](https://arxiv.org/html/2612.35789v1).

**Author findings.** A controlled patch-transformer study varies tokenization, positional encoding, attention, objectives and synthetic generators under a fixed training recipe. Some convolutional tokenizers and latent-prediction objectives help classification/anomaly detection but worsen zero-shot forecasting. Cross-channel attention and alternative generators have comparatively small effects in this setup.

**Practical implication and limits.** Choose components using the intended forecasting task. The appendix evaluates 97 GIFT-Eval configurations; pretraining uses eight 80-GB A100 GPUs and 100,000 steps per model, so reproducing the study is substantial work. Figure 1 explicitly selects the best variant on test data and labels that comparison optimistic. Treat it as analysis, not an unbiased deployment-selection rule. Main runs largely share one seed.

**Why read it.** It helps prioritize ablations before spending on larger models. Its findings concern the studied recipe and task set; they do not establish universal transformer-versus-ARIMA rankings. Reproduction was not attempted.

## Suggested experiments — our suggestions, not author findings

1. **Compare small correction layers first.** On identical rolling origins, compare seasonal naive, ARIMA/ETS, PatchTST, simple averaging and a validation-tuned correction using origin-available exogenous forecasts. Train correction targets causally; report accuracy, fit/adaptation time and inference time by horizon.
2. **For hierarchical data, separate uncertainty from coherence.** Start with ARIMA plus reconciliation and compare a neural coherent approach. Score aggregate and leaf forecasts, interval coverage, CRPS and runtime; check sample-wise sums explicitly.
3. **Use a modest, task-specific ablation budget.** Test one tokenizer or positional-encoding change at a time. Select on validation data and reserve the test period for final evaluation; avoid transferring anomaly/classification rankings to forecasting.

## Verification and handoff

The source histories and exact-version HTML were checked online during this run. Numerical claims above were checked against the authors' paper text/tables. This report does not claim independent replication, exhaustive discovery, or a current leaderboard audit. No backlog or literature-index updates were made. No commit or push was performed.