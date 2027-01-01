# Time-Series Research Roundup — 2027-01-01

Run date: January 1, 2027, America/Chicago.

Coverage window: December 28, 2026–January 1, 2027, following the last successfully saved roundup on December 28. The scheduler lists December 25 as its last scheduled run; the December 28 manual recovery report is the deduplication baseline. Dates below are the sources' submission/publication dates, generally UTC for arXiv.

Previous-report check: read every existing file under topics/chatgpt-reports, without restricting filename format: README.md and time-series-roundup-2026-12-28.md. Also read automation memory. None of the four selected works appeared in that report or the memory's earlier selections. Auto-Chroma first appeared on December 28 and was revised December 31; it is new to this roundup, rather than a revisit of a previously covered item.

## Same-day follow-up check — January 1, 2027, 07:59 America/Chicago

This is an incremental check of the report saved earlier today at approximately 06:59 America/Chicago (12:59 UTC), not a second set of selections. The scheduler's last-run record is January 1 at 12:56:30 UTC. Incremental coverage is approximately 12:59–13:59 UTC on January 1; the four reviews below retain their original December 28–January 1 coverage.

Read all three existing report-folder files before this check: README.md, time-series-roundup-2026-12-28.md, and this report, without filtering naming formats. No additional qualifying paper or meaningful revision was verified for the incremental window. Fewer than three new items therefore qualify: **zero additions**. The existing four selections are preserved once each for a self-contained daily report; they are not represented as newly discovered or newly revised in this follow-up.

Searches covered recent ARIMA/transformer comparisons, time-series forecasting papers dated December 31/January 1, and the [recent arXiv machine-learning listings](https://arxiv.org/list/cs.LG/recent). Rechecked the primary histories linked below: TydFlow remains v1, FERN remains v1, Auto-Chroma remains v2, and the procurement article's version notes still list its December 31 original HTML. No new author findings are asserted for these unchanged works. The detailed reviews and suggested experiments below come from the earlier run.

A potentially relevant publisher result, [Adaptive inflation forecasting through regime-aware ensembles: Evidence from the United States](https://www.sciencedirect.com/science/article/pii/S105905602601364X), was not added: the search result supplied a January 2027 issue date, but the original online-publication date was not verified, and direct opening of the publisher page failed. This limits that candidate's verification; it does not imply the paper is weak. This was a selective scan, not proof that no other new work exists.

## Overview

Four papers offer useful evidence about classical-versus-transformer comparisons, seasonal copying, exogenous inputs, and forecast combinations. The procurement study directly compares ARIMAX with transformer baselines. TydFlow combines a transformer with explicit seasonal memory, but is not an ARIMA hybrid. FERN and Auto-Chroma inform correction and ensemble experiments; neither establishes that adding ARIMA improves its method.

The most useful modeling lesson is to qualify the comparison before transferring a ranking: information availability, benchmark training exposure, validation reuse, and the operational objective can all change what a reported improvement means. Findings below belong to the authors; proposed experiments are labeled separately. No independent replication was performed.

## 1. Sensor-Informed Joint Learning for Probabilistic Forecasting and Risk-Constrained Procurement

- Published: **December 31, 2026**; accepted December 30. Journal issue: Applied Sciences 2027, 17(1), article 358.
- Identifier: **10.3390/app0004743349**, as displayed by the publisher.
- Version reviewed: publisher HTML, original file dated December 31, 2026, 13:12 CET; no numbered revision supplied.
- Primary sources: [article](https://www.mdpi.com/2076-3417/17/1/358), [version notes](https://www.mdpi.com/2076-3417/17/1/358/notes).

**Author findings.** On 1,827 daily observations from one wheat processor, iTransformer has the lowest MAE at 7 and 14 days: 18.40/25.98 versus ARIMAX's 27.86/39.72. TimeGrad leads CRPS and variogram score. The proposed joint forecasting/procurement method instead lowers simulated operating cost by 0.58%/0.62% against TimeGrad.

**Practical implication and limits.** Accuracy and decision-value rankings differ. Comparisons use a 60-day lookback and chronological 70/15/15 split with training-only standardization. This is single-enterprise retrospective evidence; simulated savings are not live savings. The data statement directs inquiries to the corresponding author rather than linking a dataset.

**Why read it.** A concrete classical/transformer comparison that also asks whether forecast improvements help the downstream decision. Inspect Sections 3.2, 4.1–4.3 and Table 2 before adopting its rankings.

## 2. TydFlow 1.0: Sign-Equivariant Multi-Resolution Causal State Models with Non-Parametric Series Memory for Universal Time-Series Forecasting

- Original preprint: **December 29, 2026**. Exact version reviewed: **arXiv:2612.46161v1**; no subsequent revision listed.
- Primary sources: [submission history](https://arxiv.org/abs/2612.46161), [exact-version paper](https://arxiv.org/html/2612.46161v1).

**Author findings.** TydFlow combines ordered quantiles, multiple patch resolutions and causal copies of prior cycles/calendar partners. Base reports seasonal-naive-relative MASE 0.6489 and CRPS 0.4415 across 97 GIFT-Eval configurations. Removing memory from the finished model raises validation error by 4.7%; a separate fully trained 52.8M-model comparison finds only a 0.3% average memory gain, within single-seed noise.

**Practical implication and limits.** Inference ablation measures reliance on memory, not the gain from training with it. The authors explicitly say this is not strict zero-shot evaluation: training includes the benchmark's training split. The reported fourth-place result uses a December 28 leaderboard snapshot with their entries added, submission under review. Code/weights are released; training code is excluded.

**Why read it.** It makes seasonal copying an inspectable component of a transformer and reports a useful distinction between inference and training ablations. See Sections 3.3, 4, 5.1 and 7. This does not establish an ARIMA-versus-transformer ranking.

## 3. Rethinking Historical Exogenous Sequence Encoding for Time Series Forecasting with Known Future Exogenous Variables

- Original preprint: **December 30, 2026**. Exact version reviewed: **arXiv:2612.48031v1**; no subsequent revision listed.
- Primary sources: [submission history](https://arxiv.org/abs/2612.48031), [exact-version paper](https://arxiv.org/html/2612.48031v1).

**Author findings.** FERN retains historical covariate scale statistics while omitting full trajectory encoding, then uses future covariates and residual calibration. Across 12 datasets, it ranks first in MSE on 11 and MAE on all 12. Adding past-covariate encoding helps in 26/34 ultra-short settings, versus 7/24 longer settings in the horizon sweep.

**Practical implication and limits.** Input selection depends on horizon and covariate reliability. Main benchmarks include 24/360-step tasks and daily hydro horizons of 10/30; the separate horizon sweep uses shorter settings. Some wind tasks supply ERA5 reanalysis as idealized future weather, and other tasks use supplied future-condition proxies. These are conditional forecasting results, not proof of operational accuracy with archived weather forecasts. SARIMAX appears in related work, not the main comparison table. Code is promised upon acceptance.

**Why read it.** It turns a common modeling assumption—encode every covariate history—into a testable choice. Read Sections 4.3.7, A.1, A.7 and B.6 before copying its input protocol.

## 4. Auto-Chroma: Automating the Design of Test-Time Time-Series Model Portfolios with Memory-Augmented LLM Agents

- Original arXiv submission: **December 28, 2026**; revised **December 31, 2026**.
- Exact version reviewed: **arXiv:2612.44281v2**. The title above matches v2. This report makes no claim about which individual findings changed from v1.
- Primary sources: [submission/version history](https://arxiv.org/abs/2612.44281), [exact-version paper](https://arxiv.org/html/2612.44281v2).

**Author findings.** An offline search builds portfolios of small post-trained specialists. On CB-II and fev-bench-mini with three 4M–28M generalists, test improvements over frequency-based portfolios are modest and occur in five of six settings. Analysis separates optimism from fitting ensemble weights and from searching portfolios on the same validation data; transfer is more reliable on tasks with many forecasts.

**Practical implication and limits.** Better search scores need not yield proportionate test gains. Small active models do not imply a cheap development process: specialist training and repeated evaluation also consume compute. The study reports those costs separately from LLM token costs. One generalist, Chroma-4M, is pretrained from scratch because its checkpoint is unavailable.

**Why read it.** The validation analysis is useful even without adopting an agentic search. Sections 4.2, C.1 and E.3 help frame honest ensemble selection and cost accounting. Mixing classical and neural forecasts remains our suggested extension, not a result demonstrated here.

## Prioritized experiments — our suggestions, not author findings

1. **Start with a small classical/transformer comparison and combination.** Use identical rolling origins for seasonal naive, ARIMA/ETS, one compact pretrained transformer, equal-weight averaging, and a validation-fitted combination. Separate chronological windows for fitting combination weights and selecting models; reserve a final untouched test period. Report results by horizon, number of seasonal cycles, fit/adaptation cost, inference latency and memory.
2. **Test future-covariate availability before adding complexity.** Compare target-only, target plus future covariates, and target plus past/future covariates for SARIMAX and one neural model. Use archived origin-available forecasts, with timestamps and publication lags. Keep idealized realized-weather experiments separate and label them as an upper-information condition.
3. **Isolate the value of seasonal memory.** Compare a transformer, seasonal naive, and a simple validation-tuned blend; stratify by regular seasonality and available cycles. If retraining is feasible, distinguish memory-off inference from a model trained without memory.
4. **Add an operational score where a real decision exists.** Alongside MAE/MASE and probabilistic calibration, evaluate a fixed inventory or capacity policy on the same origins. Include simulation assumptions and uncertainty; do not infer realized savings from retrospective scores.

## Verification and handoff

Verified the requested main checkout directly: C:/Users/eclow/Documents/GitHub/forecasting_field_notes, branch main, with .git as its common Git directory. Read the existing report folder before final selection. Checked primary publication/submission histories and the exact paper versions linked above; version notes identify the publisher HTML reviewed.

This is a selective research scan, not an exhaustive search or a current leaderboard audit. No model code was executed. Only this dated roundup is added to the project; backlog.md and literature/index.md are untouched. No commit, push or report-sync script was run.