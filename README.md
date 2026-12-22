# Information Diffusion into Prices: An FOMC Event Study

**Question:** After an FOMC announcement, do mega-cap stock prices absorb the news immediately, or is there a measurable drift over the following minutes — evidence of slow information diffusion?

**Headline finding:** At 30-second resolution in mega-caps, I find **no evidence of slow diffusion**. Average cumulative abnormal returns (CARs) at every horizon from 1 to 120 minutes are indistinguishable from matched non-event periods (|z| ≲ 0.31 across all horizons and both adjustment methods). Whatever the market does with FOMC news, it appears to do it faster than this design can resolve — or the announcements in this sample contained too little surprise to move prices beyond normal afternoon noise. Distinguishing those two explanations is the main open item (see Limitations).

![Event study](https://img.shields.io/badge/method-event%20study-blue) ![Data](https://img.shields.io/badge/data-30s%20intraday%20bars-informational) ![Status](https://img.shields.io/badge/status-exploratory%2C%20null%20result-lightgrey)

---

## Key findings

- **Clean null result.** Across 15 usable FOMC events (Nov 2024 – Sep 2026), 8 mega-cap stocks, and horizons of 1–120 minutes, event CARs sit well inside the non-event distribution under both mean-adjusted and beta-adjusted definitions. No horizon, direction category, or adjustment method produces a signal distinguishable from ordinary non-event afternoons.
- **The null is informative about design, not just markets.** With ~15 events, mostly holds, and no measure of how *surprising* each decision was relative to expectations, this design has limited power to detect diffusion even if it exists. The honest conclusion is "no evidence at this resolution and sample size," not "markets are instantaneously efficient."
- **Beta estimates at intraday frequency are noisy.** 1-minute afternoon betas ranged widely (e.g. JNJ near 0, NVDA up to ~2.4 across events), which is itself a useful lesson: beta-adjusted CAR inherits that estimation noise, one reason I report both adjustment methods side by side.

## What I built

An intraday event-study pipeline in a single analysis notebook (`standardized_fixed.ipynb`):

| Component | Detail |
|---|---|
| Events | 16 FOMC announcements, Nov 2024 – Sep 2026 (15 usable after data checks) |
| Universe | 8 mega-caps (AAPL, MSFT, NVDA, TSLA, JNJ, JPM, WMT, XOM) + SPX500 benchmark |
| Data | 30-second bars around the 14:00 ET announcement |
| Horizons | CAR at 1, 5, 10, 15, 30, 60, 90, 120 minutes |
| Abnormal returns | (a) Mean-adjusted: pre-event mean/σ from −30 to −5 min the same day. (b) Beta-adjusted: $AR_{i,t} = R_{i,t} - \beta_i R_{m,t}$ |
| Beta estimation | Per stock–event pair, from 1-minute afternoon (13:00–16:00 ET) returns over the prior ~30 **calendar** days |
| Benchmark | Non-event null: same clock-time windows on prior non-event days |
| Aggregation | CAR paths averaged by realized decision direction (hike / hold / cut), plotted against the null band |

$$CAR_{[0,h]} = \sum_{t=1}^{h} AR_t$$

## Validation & design choices

Choices I made deliberately, because they're where event studies usually go wrong:

- **No lookahead in beta estimation.** Betas use only data strictly before each event, and other FOMC event days inside the estimation window are excluded so a previous announcement can't contaminate the "normal" relationship.
- **A non-event null, not just a zero line.** A nonzero CAR means nothing on its own; the question is whether event windows look different from comparable non-event windows at the same time of day. The null is built from the same clock time on prior non-event days to control for intraday seasonality.
- **Two abnormal-return definitions.** Mean-adjusted and beta-adjusted CARs have different failure modes (same-day mean is noisy; intraday beta is noisy). Agreement between them is more convincing than either alone — here they agree on "nothing distinguishable from null."
- **Data-quality checks surfaced, not hidden.** One event (2026-06-17) was dropped for all stocks due to missing data; the notebook reports skips rather than silently proceeding.

## Limitations & what I'd do next

I know where this study is weak. In rough order of how much each issue matters:

1. **No surprise variable.** FOMC decisions are largely anticipated; grouping by realized hike/hold/cut without an expectations measure (e.g. fed funds futures-implied change) is weak identification. *Next: build the surprise series and regress CAR on surprise, not direction.*
2. **Inference is conservative to a fault.** The summary compares the *mean* CAR across events to the distribution of *individual* non-event days, and the z-score isn't scaled by √n — so the band is too wide and would hide a real effect. *Next: bootstrap/permutation null distribution of means, clustered by event, with CIs and multiple-testing awareness across horizons.*
3. **Small, unbalanced sample.** ~15 events, mostly holds; after correcting a classification bug (the first event, a 25bp cut, is currently labeled "hold"), the hike category has n=1. *Next: longer history — daily-frequency FOMC sample or an earnings-announcement universe — beats adding horizons.*
4. **Confounds in the window.** Horizons out to 120 minutes run through the 14:30 ET press conference, and the event window currently includes the final pre-announcement bar. *Next: align windows to (t₀, t₀+h] and treat statement vs. press conference as separate events.*
5. **"Speed" is described, not measured.** CAR snapshots at 8 horizons don't estimate a diffusion half-life or time-to-peak. *Next: fit an explicit decay/response curve if a signal emerges with the surprise variable.*
6. **Universe and data caveats.** 8 hand-picked mega-caps (survivorship-flavored, and the most liquid names are where slow diffusion is least likely); SPX500 series has zero volume, suggesting a CFD/broker feed; split/dividend adjustment unverified. Volume and latency analysis are **not** in the main notebook, despite earlier drafts of this README implying otherwise.

## Repo guide

| File | What it is |
|---|---|
| `standardized_fixed.ipynb` | **Canonical analysis.** Functions, assertions, skip reporting, proper ET timezone handling, null construction. Start here. |
| `toy_implementation.ipynb` | **Archived v1 exploration.** Kept to show iteration, not for its results: it has known event-alignment and timezone issues that the standardized notebook was written to fix. Do not cite numbers from it. |
| `LICENSE` | Apache-2.0 |

## Reproducibility status

Honest status: **not currently reproducible from a fresh clone.** The intraday data is not in the repo (the notebook loads parquet files from local/Colab paths), the data provider isn't documented, and there's no pinned `requirements.txt` yet. To reproduce you'd need 30-second bars for the 8 tickers + SPX500 covering the event and estimation windows, then point the loading cell at them. Packaging this properly — data-acquisition script or sample dataset, pinned dependencies, core functions extracted into a tested module — is on the roadmap above; I'd rather say that plainly than imply a one-click rerun that doesn't exist.

## Skills demonstrated

Intraday event-study design · abnormal-return methodology (mean- and beta-adjusted CAR) · no-lookahead estimation windows · non-event null construction · intraday timezone/session handling · pandas / NumPy / matplotlib · honest null-result reporting

---

*Part of a series of market-microstructure and quant-research projects — see also my Hawkes-process order-flow implementation and DDPM VaR work on [my GitHub profile](https://github.com/dhanwariagarvit21).*
