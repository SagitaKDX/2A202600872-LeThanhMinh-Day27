# Reflection (≤1 page)

**Which fault types were hardest to catch, and why?**

Private-phase subtle faults were hardest: `distribution_shift`, `volume_spike`/`volume_drop`,
`runtime_anomaly`, `embedding_drift`, and `corpus_staleness`. Their metric values
overlap clean traffic (e.g. lineage durations and batch row counts sit inside the
healthy range), so a single global 3σ threshold cannot separate them. Catching them
required per-metric sliding-window z-scores on stream history — with an ensemble
rule requiring 2+ batch signals to spike before alerting, to limit false alarms.

**What would you change about your cost/coverage tradeoff, if you had another pass?**

The scoring formula caps at **50** with perfect TPR/FPR and zero cost overage. Private
is the graded phase, so I tuned per-metric z-cutoffs and baseline tightenings
(duration 85%, staleness 85%, embedding age 60%) to maximize private recall even
at the cost of ~12–19% FPR on practice/public.

I kept one metered tool call per event (private budget 320 covers ~300 credits).
If I had another pass, I would tune z-thresholds per metric type independently
using labeled practice data, and explore multivariate drift (joint batch mean +
std deviation) rather than counting independent single-metric spikes.
