# Zindi · Financial Stress Prediction

**Probability prediction of financial stress · post-competition case study**  
`Zindi` · `tabular` · `probability` · `validation design`

> One-line summary: in a tabular probability competition with few labeled batches and a noisy public leaderboard, a **structural probit baseline → finite-cohort marginal probability → transaction residual correction** route reached a personal public score of **0.7445**; the team's best public score was **0.7464** (public leaderboard #4 snapshot). The final locked submission chose **CX22 + B38**, the pair that was more stable on local validation.

![status](https://img.shields.io/badge/Zindi-Financial%20Stress%20Prediction-2f6f4e) ![public](https://img.shields.io/badge/public%20LB-0.7445-1f6feb) ![team best](https://img.shields.io/badge/team%20best-0.7464-8957e5)

[**English**](README.md) · [简体中文](README.zh-CN.md)

---

## 1. Task and evaluation

| Item | Content |
|---|---|
| Platform | Zindi |
| Task | Output a probability (0–1) of financial stress for each entity |
| Metric | Composite score: 0.6 × (1 − LogLoss / 0.595) + 0.4 × ROC AUC |
| Timeline | Upload deadline 2026-12-28 05:29 (UTC+8); private-leaderboard lock at 05:59 |
| Final result | Higher private score of the two selected submissions (public snapshot: team #4) |

**The two rules that shaped modeling most:**

1. Submissions must be **raw, unrounded probabilities**; clipping to 0.99999 or using thresholds to push rankings is not allowed.
2. Organizers perform code review and require **reproducibility**; top-10 teams must respond within 48 hours, and spot checks during the competition require a response within 24 hours.

> Official data, prediction files, and submission records are not published in this repository.

---

## 2. Method

```mermaid
flowchart LR
    A["Seven-factor structural baseline"] --> B["CX22: structural probit × finite-cohort marginal probability"]
    B --> C["CX24: transaction residual correction"]
    C --> D["CX25: weighted ensemble candidate (not submitted)"]
    B --> E["B38: second candidate line"]
    B --> F["Final lock: CX22 + B38"]
    E --> F
```

### 2.1 Seven-factor structural baseline

Turn domain intuition into 7 interpretable factors and build a stable structural baseline (local validation ≈ 0.7405). The purpose is not to chase the leaderboard but to create a reference point that is **not easily pulled off course by the public leaderboard**.

### 2.2 CX22 · structural probit × finite-cohort marginal probability

- Write the seven-factor structure as a **probit latent-variable model**;
- Apply **finite-cohort marginalization** within the same **cohort**: rather than scoring each entity independently, integrate out the latent distribution at cohort level and take marginal probabilities;
- Key point: explicitly model that entities in the same batch share environmental shocks instead of treating them as i.i.d.

→ Public **0.744516339** (submission id `oE2hRmoj`), selected for the final lock.

### 2.3 CX24 · transaction residual correction

Do not replace the structural model; add a residual-layer correction driven by transaction-behavior features:

- Parameters of the correction are selected only on training folds;
- Added to the structural model, still producing raw probabilities.

→ Public **0.744567776** (submission id `HHTAwAo7`).

### 2.4 CX25 · ensemble candidate

> 0.75 × CX24 correction + 0.10 × history learner + 0.10 × count learner + 0.15 × soft-selected channel correction

- Local validation on four views: month **0.740728905** / forward **0.741695476** / customer **0.740650252** / dual **0.740639796**;
- Improvement over CX24 is only ~1e-5, **smaller than uncertainty**; wins 5 of 6 paired-month splits;
- Correlation between CX25 and CX24 corrections is ~**0.982** → the two cannot occupy two submission slots together.

(CX25 remained a candidate and was not confirmed as submitted, so it has no public score.)

### 2.5 B38 · the final candidate line

Between B26 and B38, local multi-view validation chose **B38**:

| Candidate | Public Score | Log Loss | ROC AUC |
|---|---:|---:|---:|
| B26 | 0.744564261 | — | — |
| **B38** (selected) | **0.744531909** | 0.223698404 | 0.925275332 |

B38 beats B26 by about 2.4e-5–5.8e-5 on five aggregate validation views, but wins only 4 of 6 two-month splits and the customer-resampling interval crosses 0 — so this is only a **weak preference**, not a claim that it is "better".

**Final lock: CX22 + B38.**

---

## 3. Local validation design (the most valuable part of this competition)

The same data contains only four labeled batches, so it is easy to "validate yourself into overfitting". Four rulers were used together:

| Validation view | What it isolates | What it guards against |
|---|---|---|
| `month` holdout | Hold out months | Temporal extrapolation |
| `forward` holdout | Hold out only the final period | The real "future" at deployment |
| `customer` holdout | Hold out customers | Leakage from other records of the same customer |
| `dual` holdout | Hold out customers + months together | Strictest double isolation |

Additional checks:
- **Two-month train/val splits** (6 pairs) test directional consistency;
- **Customer resampling / bootstrap** checks whether differences really cross 0;
- All corrections, ensemble weights, and feature selection are done only inside training folds.

---

## 4. Results summary

| Round | Core change | Public Score | Note |
|---|---|---:|---|
| Structural baseline | Seven-factor structural model | ~0.7405 (local) | Reference point |
| C05 → C10 | Feature and structure iterations | 0.745313235 | C10 local validation dropped notably → **public up ≠ real improvement** |
| DSH / DSH2 | Public-score-oriented residual model | **0.746437473** | Team's best public score (snapshot #4); but local hold-month / forward only 0.7357 / 0.7340, and coefficients saw the public leaderboard |
| CX18 | — | 0.745772765 | Historical round |
| CX21 | — | 0.744196280 | Looked good locally, ordinary on public |
| **CX22** | Structural probit finite-cohort marginal probability | **0.744516339** | **Selected for final lock** |
| CX24 | CX22 + transaction residual correction | 0.744567776 | Same source as CX22; do not use together |
| CX25 | Weighted ensemble (candidate) | — | Not submitted |
| B26 | Candidate | 0.744564261 | Locally slightly worse than B38 |
| **B38** | Candidate | 0.744531909 | **Selected**, paired with CX22 |

Public leaderboard snapshot: SaB TEAM #4, **0.746437473**; 0.002607615 behind #3. Public score does not represent the private leaderboard.

---

## 5. Design Decisions

- **Use structural probit as the backbone, not a black-box stack.** With few labeled batches, an interpretable latent-variable structure is easier to sanity-check and less likely to be driven by leaderboard noise.
- **Model the cohort, not independent rows.** Finite-cohort marginalization explicitly integrates a shared latent environment, matching the data-generating process of same-batch entities.
- **Four validation views instead of one holdout.** Month, forward, customer, and dual holdouts probe temporal and identity leakage from different angles.
- **Prefer paired splits over single-point gains.** A 1e-5 difference is only trusted when it wins most paired splits and survives customer bootstrap.
- **Select submissions by robustness, not by public maximum.** DSH reached 0.7464 publicly but had weaker local holdout/forward scores and coefficients that had seen the public leaderboard; the final lock chose CX22 + B38.
- **Compliance from the start.** Raw probabilities, no clipping/rounding, and a reproducible review package were requirements during modeling, not after-the-fact paperwork.

---

## 6. Failed experiments and lessons

- **C10: public up, local down.** Public reached 0.7453 while local validation retreated clearly — a direct example that the public leaderboard is a low-signal validation set.
- **DSH / DSH2: public-best, locally fragile.** Public 0.7464 was the team's best, but local hold-month / forward were only 0.7357 / 0.7340 and coefficients had looked at the public leaderboard. The score was not selected for the final lock.
- **CX21: looked good locally, ordinary publicly.** Another reminder that local validation must be paired with a stable protocol.
- **CX25: improvement smaller than uncertainty.** Its edge over CX24 (~1e-5) was below uncertainty, and the correction correlation was 0.982, so putting CX24 and CX25 in two slots would be one bet, not two.
- **B38 vs B26 is a weak preference.** Wins 4 of 6 splits and the bootstrap interval crosses 0; reported as a weak preference rather than a definitive improvement.

---

## 7. My contributions and team boundary

This repository is a post-competition **methods case study** documenting the modeling and validation work I did within **SaB TEAM**. The team's best public score of **0.7464** (DSH/DSH2, public #4 snapshot) is a team-level result and is **not** claimed as my individual score; my recorded public score is **0.7445** (CX22). The final lock **CX22 + B38**, the four-view validation design, and the lessons above are documented here because they show how the team made decisions under a noisy leaderboard. The repository contains no official data, prediction files, or submission files; it currently contains no implementation code and is a method-layer case study.

---

## 8. Repository note

- This is a **post-competition case study**: problem setting, model ideas, validation design, and public scores.
- It does **not** include official data, prediction files, or submission files; it currently has no implementation code — method-layer review first.
- All scores are snapshots from the leaderboard/training time, not predictions of private-leaderboard results.

## 9. Contact

- **Xuhan Li / 李叙翰** · SUSTech undergraduate, enrolled in 2026 · Shuli College · Shenzhen
- Email: [2129210062@qq.com](mailto:2129210062@qq.com)
- GitHub: [@lgdlxh](https://github.com/lgdlxh)

---

*Turning real competition problems into reproducible work.*