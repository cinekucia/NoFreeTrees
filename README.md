# No Free Trees — supplementary results

Supplementary material for *No Free Trees: Sizing Ensembles Across Concurrent Data Streams*
(F. J. Kucia and M. Grzenda, submitted to IDA 2027).

All runs share a budget of B slots between K = 2, 3 or 4 streams; B = 100 unless stated. Method names,
scenario groups and statistics are as in the paper:

- **100k**: 13 scenarios × K ∈ {2, 3, 4} × seeds 1–4 = 156 runs per method.
- **extended**: the 12 synthetic scenarios at 1M instances per stream, seeds 1–3 = 108 runs per method.
- **long**: MultiGen-Abrupt-1M, MultiGen-MixedDrift-1M and Real-Full, seeds 1–3 = 27 runs per method.

Accuracy is mean test-then-train accuracy (%), averaged over the streams of a run and then over runs. *Trees* is the
time-averaged number of active trees, all streams together. *CPU* is process CPU time relative to Equal on the
same base ensemble and data. *Better / worse* counts paired runs against Equal. p is the raw Wilcoxon
signed-rank p on the (scenario, K) means, seeds averaged first; "<0.001" is a bound, not a rounded zero.
The sizing price (ε = 0.03), all racing settings and the components were tuned with ARF on seed 0 only and
were not retuned for the other ensembles.

Never compare accuracies across base ensembles: each is compared only with its own Equal.

## S1. Online bagging and SRP as the base ensemble

Online bagging: Poisson mean 1, all features at every split, ARF's ADWIN detectors. SRP: random patches of
60% of the features per tree, Poisson mean 6, ADWIN warning 1e-4 and drift 1e-5. ARF columns repeat
Table 2 of the paper.

### S1a. 100k scenarios (156 runs per method; p on 39 means)

| Method | Bagging acc | trees | CPU | better / worse | p | SRP acc | trees | CPU | better / worse | p | ARF acc | trees | CPU |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Equal | 89.16 | 80 | 1.00 | – | – | 87.38 | 80 | 1.00 | – | – | 88.88 | 80 | 1.00 |
| Equal-NR | 89.21 | 100 | 1.22 | 127 / 28 | <0.001 | 86.96 | 100 | 1.28 | 58 / 98 | 0.001 (worse) | 88.98 | 100 | 1.27 |
| Racing | 89.25 | 80 | 1.20 | 136 / 19 | <0.001 | 88.15 | 80 | 1.18 | 144 / 12 | <0.001 | 89.11 | 80 | 1.21 |
| Equal+ | 89.76 | 80 | 1.05 | 148 / 7 | <0.001 | 90.11 | 80 | 1.17 | 156 / 0 | <0.001 | 89.91 | 80 | 1.09 |
| Racing+ | 89.85 | 80 | 1.25 | 149 / 7 | <0.001 | 90.53 | 80 | 1.43 | 156 / 0 | <0.001 | 90.29 | 80 | 1.36 |
| Sized Racing+ | 89.47 | 32 | 0.62 | 95 / 61 | <0.001 | 90.42 | 49 | 0.97 | 153 / 3 | <0.001 | 90.15 | 43 | 0.83 |

### S1b. Extended scenarios (108 runs per method; p on 36 means)

| Method | Bagging acc | trees | CPU | better / worse | p | SRP acc | trees | CPU | better / worse | p | ARF acc | trees | CPU |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Equal | 94.34 | 80 | 1.00 | – | – | 90.54 | 80 | 1.00 | – | – | 93.45 | 80 | 1.00 |
| Equal-NR | 94.36 | 100 | 1.23 | 91 / 17 | <0.001 | 89.97 | 100 | 1.22 | 48 / 60 | 0.002 (worse) | 93.50 | 100 | 1.23 |
| Racing | 94.42 | 80 | 1.20 | 100 / 7 | <0.001 | 93.73 | 80 | 1.00 | 108 / 0 | <0.001 | 93.89 | 80 | 1.17 |
| Equal+ | 94.54 | 80 | 1.02 | 95 / 13 | <0.001 | 94.03 | 80 | 1.34 | 108 / 0 | <0.001 | 93.99 | 80 | 1.13 |
| Racing+ | 94.61 | 80 | 1.24 | 99 / 9 | <0.001 | 94.68 | 80 | 1.04 | 108 / 0 | <0.001 | 94.54 | 80 | 1.25 |
| Sized Racing+ | 94.34 | 26 | 0.40 | 33 / 75 | 0.957 | 94.44 | 32 | 0.43 | 107 / 1 | <0.001 | 94.32 | 32 | 0.54 |

### S1c. Long scenarios (27 runs per method; p on 9 means, so the smallest possible p is 0.004)

| Method | Bagging acc | trees | CPU | better / worse | p | SRP acc | trees | CPU | better / worse | p | ARF acc | trees | CPU |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Equal | 85.65 | 80 | 1.00 | – | – | 85.08 | 80 | 1.00 | – | – | 86.78 | 80 | 1.00 |
| Equal-NR | 85.74 | 100 | 1.18 | 27 / 0 | 0.004 | 85.02 | 100 | 1.26 | 12 / 15 | 0.496 | 86.88 | 100 | 1.24 |
| Racing | 85.72 | 80 | 1.12 | 25 / 2 | 0.008 | 87.90 | 80 | 1.04 | 26 / 1 | 0.004 | 87.16 | 80 | 1.12 |
| Equal+ | 86.65 | 80 | 1.04 | 27 / 0 | 0.004 | 88.19 | 80 | 1.12 | 27 / 0 | 0.004 | 87.88 | 80 | 1.09 |
| Racing+ | 86.74 | 80 | 1.19 | 27 / 0 | 0.004 | 88.82 | 80 | 1.15 | 26 / 1 | 0.004 | 88.29 | 80 | 1.18 |
| Sized Racing+ | 86.86 | 32 | 0.54 | 17 / 10 | 0.426 | 88.64 | 41 | 0.63 | 24 / 3 | 0.008 | 88.24 | 39 | 0.65 |

Long scenarios per scenario (accuracy, %):

| Method | Bagging: Abrupt-1M | MixedDrift-1M | Real-Full | SRP: Abrupt-1M | MixedDrift-1M | Real-Full |
|---|---|---|---|---|---|---|
| Equal | 91.25 | 93.55 | 72.15 | 87.82 | 88.87 | 78.54 |
| Equal-NR | 91.29 | 93.61 | 72.31 | 88.14 | 88.79 | 78.12 |
| Racing | 91.34 | 93.65 | 72.16 | 91.66 | 93.15 | 78.89 |
| Equal+ | 91.63 | 93.71 | 74.60 | 91.21 | 93.03 | 80.32 |
| Racing+ | 91.72 | 93.79 | 74.71 | 92.27 | 93.91 | 80.30 |
| Sized Racing+ | 91.25 | 93.53 | 75.80 | 91.92 | 93.69 | 80.31 |

**Reading.** On all three ensembles and in all three groups the methods keep the same order:
Equal < Racing < Equal+ < Racing+, with Sized Racing+ close to Racing+ on fewer trees. How much they gain depends
on the ensemble. Gains are largest with SRP, where challengers often win their races (Racing: 49 of 146 races
won at 100k, 181 of 2,039 on the extended scenarios). They are smallest with online bagging, where challengers
rarely win (9 of 206 at 100k, 21 of 2,381 extended) and the components carry most of the gain. With bagging,
Sized Racing+ ties Equal on the extended scenarios with 26 trees and 0.40 of the CPU time; on the long scenarios
its higher mean comes from Real-Full alone and is not significant.

## S2. Budgets of 50, 100 and 200 slots (ARF)

![Accuracy against active trees in use](rose_budget.png)

Figure S2 ([PDF](rose_budget.pdf)), Fig. 3 in the paper: accuracy against the active trees in use, one line per method through
budgets of 50, 100 and 200 slots. Equal and Racing+ keep 0.8 B active trees.

| Group (runs per point) | Method | 50 slots | 100 slots | 200 slots |
|---|---|---|---|---|
| 100k (156) | Equal | 88.45 | 88.88 | 89.07 |
| | Racing | 88.67 | 89.11 | 89.29 |
| | Racing+ | 89.54 | 90.29 | 90.58 |
| | Sized Racing+ (trees) | 89.61 (34) | 90.15 (43) | 90.29 (44) |
| extended (108) | Equal | 93.17 | 93.45 | 93.57 |
| | Racing | 93.55 | 93.89 | 94.04 |
| | Racing+ | 94.16 | 94.54 | 94.71 |
| | Sized Racing+ (trees) | 94.18 (29) | 94.32 (32) | 94.35 (32) |
| long (27) | Equal | 86.36 | 86.78 | 86.95 |
| | Racing | 86.74 | 87.16 | 87.35 |
| | Racing+ | 87.83 | 88.29 | 88.46 |
| | Sized Racing+ (trees) | 87.94 (34) | 88.24 (39) | 88.26 (38) |

With 50 slots, Sized Racing+ is more accurate than Equal with 200 slots in all three groups.

## S3. Sizing alone across budgets, extended scenarios (ARF)

Seven synthetic extended scenarios (H1, H2, E1, ST, STE, SI, SIE at 1M), K ∈ {2, 3, 4}, 63 runs per point;
p on 21 means. Budget 100 is in Table 2 of the paper (all twelve extended scenarios).

| Budget | Equal acc | trees | Sizing acc | trees | CPU | better / worse | p |
|---|---|---|---|---|---|---|---|
| 25 | 92.42 | 20 | 92.46 | 19.5 | 0.99 | 27 / 15 | 0.084 |
| 50 | 92.96 | 40 | 92.97 | 32.0 | 0.82 | 37 / 26 | 0.585 |
| 200 | 93.39 | 160 | 93.23 | 38.2 | 0.22 | 14 / 49 | <0.001 |
| 400 | 93.41 | 320 | 93.31 | 38.3 | 0.12 | 19 / 44 | 0.032 |

A sized forest stops growing with the budget: 32 trees at 50 slots and 38 at 200 and 400. From 200 to 400
slots Equal gains 0.02 points and doubles its CPU time. Against Equal interpolated to the same number of trees,
Sizing is ahead by 0.11 (50 slots), 0.33 (200) and 0.40 points (400), p < 0.001 each.

## S4. What each stage adds at 100 slots (ARF)

![Accuracy change and CPU time as sizing, racing and the three components are added](sizing_stages.png)

Figure S4 ([PDF](sizing_stages.pdf)): accuracy change against Equal (left) and CPU time as a percentage of Equal's
(right) as sizing, racing, and the three components are added in turn, at a shared budget of 100 slots. Each
scenario group uses its own Equal baseline. The points are the Equal, Sizing, Sized Racing and Sized Racing+ rows
of Table 2 in the paper:

| Group | Sizing | Sized Racing | Sized Racing+ |
|---|---|---|---|
| 100k: accuracy change, CPU | −0.12, 60% | +0.14, 75% | +1.27, 83% |
| extended: accuracy change, CPU | −0.14, 48% | +0.29, 55% | +0.87, 54% |
| long: accuracy change, CPU | −0.40, 53% | +0.45, 61% | +1.46, 65% |

Adding racing to sizing raises accuracy in all three groups and costs some of the CPU time sizing saved.
