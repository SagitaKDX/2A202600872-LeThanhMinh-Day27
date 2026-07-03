# Reflection (≤1 page)

**Which fault types were hardest to catch, and why?**

Subtle-tier faults on the private stream were hardest: `distribution_shift`,
`volume_spike`/`volume_drop`, `runtime_anomaly`, `embedding_drift`, and
`corpus_staleness`. Their metric values overlap the clean distribution — e.g.
lineage durations and batch row counts sit inside the range seen on healthy
traffic — so a single global 3σ threshold cannot separate them without false
alarms. The private phase deliberately mixes these near-normal faults; catching
them required a second layer: sliding-window z-scores on per-stream metrics
(row count, mean, null rate, staleness, std, lineage duration, embedding
centroid/age) once enough clean history accumulated.

**What would you change about your cost/coverage tradeoff, if you had another pass?**

The scoring formula caps at **50** with perfect TPR/FPR and zero cost overage.
Practice/public sacrifice a point or two of that ceiling when rolling stats fire
on borderline clean events (FPR ~2–3%). That trade is intentional: the graded
private phase rewards higher recall on subtle faults more than bragging-rights
public score.

I kept one metered tool call per event (private budget 320 covers ~300 credits
for 200 events). If I had another pass, I would tune per-metric z thresholds
separately — embedding age and lineage duration likely need different sensitivity
— and explore multivariate drift (joint deviation across batch mean + std) rather
than independent single-metric spikes.
