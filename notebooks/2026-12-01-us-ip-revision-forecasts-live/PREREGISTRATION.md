# Pre-registration: live forecasts of Fed industrial production revisions from weekly rail freight

Registered 1 December 2026, before the first forecast was issued. This file and the notebook in this folder are the protocol. The git history of this repository timestamps every forecast.

## Question

Does weekly rail freight predict how the Federal Reserve will revise its first estimate of monthly US industrial production, in forecasts issued before the revisions are published?

Back-tests support this: an out-of-sample test over 2022–2026 (`2026-11-30-us-weekly-activity-tracker`, test C) and a long sample over 2005–2026 with monthly BTS rail data (`2026-12-01-us-ip-revisions-rail-2000-2026`, test L1). This protocol tests it forward, on data no one has seen yet.

## Target

For month *t*, the **revision** is:

- growth of total industrial production (Fed G.17, series B50001, seasonally adjusted, month on month, log × 100) as published in the **third** G.17 release after the first estimate,
- minus growth as first published.

Units: percentage points of monthly growth.

## Models

The coefficients are estimated once and frozen. They are estimated on all three-release revisions resolved by the G.17 release of 17 November 2026 (months December 2020 to July 2026). They are written to `results/model_frozen.json` by the first run and **never re-estimated**.

- **Benchmark:** revision = a₀ + b₀ · first-published growth
- **Rail model:** revision = a₁ + b₁ · first-published growth + c₁ · rail

**Rail** is the month-on-month log growth × 100 of merchandise carloads originated by BNSF, CN, CSX, NS and UP, from STB EP 724 weekly filings, minus its calendar-month mean.

- Merchandise means all commodity groups except coal, grain, farm products, containers and trailers.
- The calendar-month means are frozen from months up to October 2026, excluding March 2020 to June 2021.
- The construction is otherwise identical to the 2026-11-30 tracker notebook: outlier cleaning, mapping report weeks to days, and full calendar months only.

The monthly BTS rail series used in the long sample is **not** used here. It is published about three months after the month ends, after the Fed's first revision.

## Issuing rule

A forecast for month *t* is valid only if all of the following hold:

1. **Timing.** It is committed to this repository after the G.17 release that first publishes *t* and before the next G.17 release. The notebook checks that no newer release exists at the time of the run. The commit time on `main` is the issue time.
2. **Data.** The STB filings used cover every day of month *t*.
3. **One forecast per month.** Only the first valid forecast for *t* counts. Rows already in `results/forecast_log.csv` are never changed or deleted.

Late or missing months are recorded as missing. They are not back-filled.

## Evaluation

A forecast is **resolved** when the third subsequent G.17 release is published.

**Primary test.** It runs when **24 forecasts** have resolved. The first forecast is for October 2026 and resolves with the release of 17 February 2027.

- RMSE ratio, rail model / benchmark, over resolved forecasts.
- Clark–West test of equal accuracy (one-sided, Newey–West variance with 3 lags).
- **Success:** ratio below 1 **and** Clark–West p < 0.10.
- **Failure:** anything else. The result is published either way.

**Reported every month, descriptive only:**

- running RMSE ratio;
- share of months where the rail model forecast the sign of the revision correctly;
- each forecast against its outcome.

## Things that are fixed and will not change

- target, models, frozen coefficients and frozen seasonal means;
- railroad panel and commodity groups;
- the 24-forecast evaluation point;
- the success criterion.

## Deviations

Any deviation is recorded in a dated section added below this line, never by editing the text above. A deviation might be needed if:

- the STB stops publishing;
- a panel railroad stops reporting;
- the Fed changes the G.17 series or its file format.

## Deviations log

None.
