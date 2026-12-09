<!--
OUTLINE — not a draft yet. Status tracked in topics/backlog.md
(in-progress, post: strong-baseline).

Prose gets written only after the blind window has been scored once, per
notebooks/06-strong-baseline/PREREGISTRATION.md (to be written and frozen
before any model sees the blind data). Every [RESULT] slot below is filled
from that run's committed outputs. Anything not listed in the
preregistration is labelled post hoc in the text.

Working titles:
  - Is Your Foundation Model Beating a Strawman?
  - Chronos-2 vs. the Baseline You'd Actually Ship
  - A Fair Fight for Chronos-2
Recurring phrase: "the baseline you'd actually ship" (pairs with the series'
"earn its place").

Build plan (carried into the preregistration; not prose):
  - Data. Seen = Post 04's CISO test window (last 2,000 hourly origins in
    data/raw/electricity_ciso.csv; exploratory). Blind = every CISO hour after
    2026-08-18, fetched to a NEW file (data/raw/electricity_ciso_blind_<date>.csv;
    the original is never overwritten) via an --out option for electricity in
    src/dataimport.py. Needs an EIA API key in a local .env. Fetch prints only
    the row count and first/last timestamps.
  - Horizons 6 / 24 / 168 h, as in Posts 01-04. MAE headline, MASE for
    continuity, runtime per forecast (training amortized for fitted models).
  - Models: seasonal-naive (24 h and 168 h), SARIMAX-Fourier, Demo 3's
    lag+Fourier MLP, HistGradientBoosting (lags 1-3/24/48/168/336, 24 h and
    168 h rolling means, calendar of the TARGET hour in America/Los_Angeles
    local time incl. US holidays, lead as a feature; small grid tuned on
    validation only; refit cadence fixed in advance), Chronos-2 univariate at
    context 512 (the Posts 01-04 setting) and a long context (e.g. 2,048 or
    more), and Chronos-2 + known-future calendar covariates.
    t0: optional stretch, only if its weights and license check out before
    the freeze; otherwise cut, and the plan says so.
  - Primary comparison fixed in advance (e.g. GBM vs. each Chronos-2 variant
    at each horizon, paired block bootstrap on the loss differential, Holm
    correction across the family). Minimum detectable effect computed on the
    seen window before the freeze, Nicolaysen-style.
  - Tests: calendar features use local time, not the file's UTC stamps (DST
    is the trap); GBM features at an origin never read past it.
  - Out of scope, said plainly: weather. EIA demand files carry no
    temperature, and real utility forecasts lean on it heavily.
-->

# Is Your Foundation Model Beating a Strawman?

## Hook — "Chronos-2 wins on CISO. Against what?"

- Open on what this series has already shown on California's hourly demand:
  across 2,000 forecast dates in Post 04, frozen Chronos-2 cut error against
  a seasonal-naive forecast by about 42% six hours out and 29% a day out.
  *Taken at face value, that's a pretrained model doing a utility
  forecaster's job with no training at all.*
- Then the wrinkle, already sitting in the repo: a week out, the same
  Chronos-2 was about 4% *worse* than seasonal-naive (not significant), and in
  Post 03 (56 forecast dates) the same daily seasonal-naive beat it at 168
  hours, by about 10% in MAE. Neither post tried the weekly version.
- Rhetorical question: was the short-horizon win the model, or the
  opponent? Seasonal-naive and a hastily specified ARIMA are what papers beat,
  not what anyone ships.
- Introduce Nicolaysen (2026): a preregistered test on Nordic grid carbon
  intensity, where Chronos-2 and two smaller models beat SARIMA *and* a GBM on
  2025 data, but on the 2026 holdout planned in advance every gap fell inside
  the smallest effect the test could detect.
- State the promise: give Chronos-2 the opponent you'd actually ship, and
  then ask on data nobody has seen.

## What does a "strong baseline" mean for hourly demand? (intuition)

- Everyday framing: tomorrow at 5pm looks like today at 5pm, and like last
  Tuesday at 5pm, unless it's a holiday. A practitioner encodes exactly that.
- Introduce the GBM in plain terms: recent lags, the same hour yesterday and
  last week, and a calendar for the hour being forecast.
- Contrastive line: *the point isn't that boosting is clever; it's that the
  calendar is known in advance, and a fair comparison gives it to everyone.*
- Note what Chronos-2 normally gets: the history only, unless you hand it the
  calendar as known-future covariates. That's one of the arms.

## Three ways a foundation model's win can be the opponent's loss

Short, parallel subsections, each ending on a punchy line.

**1. The baseline didn't know what day it was.**
- Seasonal-naive at 24 h repeats yesterday, so every Monday is forecast from
  Sunday.
- [RESULT] S1: seasonal-naive 24 h vs. 168 h vs. GBM by horizon (seen window).
- Lesson: *a baseline that can't see the calendar is a baseline in name only.*

**2. The model was starved of context.**
- 512 hours is about three weeks of history: enough for the daily cycle,
  thin for the weekly one.
- [RESULT] S2: Chronos-2 at short vs. long context, by horizon, with runtime.
- Lesson tied to Vernier (Sikder & Pillutla 2026): settings nobody reports
  can move the ranking.

**3. Nobody gave the model the calendar.**
- [RESULT] S3: Chronos-2 with vs. without known-future calendar covariates.
- Lesson: *the fair question is model vs. model with the same information.*

## The fair fight (seen window, exploratory)

Verdict first, then numbers, then caveats.

- [RESULT] Table: MAE, MASE and runtime per forecast for every model at
  6 / 24 / 168 h, with % difference against the GBM.
- [RESULT] Paired bootstrap intervals for GBM vs. each Chronos-2 variant.
- Caveat: these are the windows earlier posts already looked at, so treat
  any pattern here as a hypothesis, which is why the next section exists.

## Declare it first, then look (blind window, confirmatory)

- Callback to Post 05 in two sentences: the plan was frozen and pushed
  before the new CISO hours were fetched.
- [RESULT] The minimum detectable effect, computed beforehand: how big a gap
  the blind window could resolve at all.
- [RESULT] Blind-window table and the preregistered comparison, with the
  multiplicity correction.
- [RESULT] If t0 made the cut, one paragraph; if not, one sentence saying why.
- Frame whichever way it lands:
  - *Chronos-2 holds:* a pretrained model earning its place against the
    baseline you'd actually ship, at least at these horizons.
  - *GBM ties or wins:* the earlier headline was a weak-baseline result, and
    the zero-shot pitch is really "good enough without training," a different
    and still useful claim.
  - *Undetermined:* Nicolaysen's outcome, reproduced. Say what sample would
    be needed to tell.

## What this tells us

- Generalize cautiously: one balancing authority, one season mix, no
  weather.
- Cost: runtime per forecast vs. the GBM's training cost, since "zero-shot"
  is partly a deployment claim.
- Close on the motif: *a win only counts against the baseline you'd
  actually ship.*

## References

- Nicolaysen, E. B. (2026). *Zero-shot time-series foundation models against
  the Khepri v1.5 baselines for 96-hour carbon-intensity forecasts in nine
  Nordic bidding zones: a preregistered comparison.* arXiv:2611.02895.
- Meyer, L., et al. (2026). *t0: A Time-Series Foundation Model for
  Forecasting with Context.* arXiv:2609.24559. (Only if t0 is included.)
- Sikder, A., & Pillutla, S. (2026). *What a Forecasting Leaderboard Can
  Establish: Resolution Reporting for Zero-Shot Time-Series Models.*
  arXiv:2611.31619.
- Ansari, A. F., et al. (2026). *Chronos-2: A foundation model for
  multivariate time series forecasting.* arXiv:2610.41956.

## Open before the freeze

- Read Nicolaysen in full: how the GBM was specified, and how the MDE was set.
- Check t0's weights and license; decide in or out.
- Confirm the EIA key works and add `--out` for electricity in
  `src/dataimport.py`.
- Pick the long-context length and the GBM grid on validation cost, not on
  test.
