# sot-calibration-study
# Evolving a Production Shots-on-Target (SOT) Prediction Engine
### From a Multiplicative Poisson Baseline to Additive Rates and a Calibrated Negative Binomial Distribution

**Project:** European Big Five Football Leagues Team-Level Shots-on-Target Scanner  
**Period Covered:** October – December 2026 (Ongoing Longitudinal Production Validation)  
**Methodology:** Empirical bias diagnosis, distributional ablation, walk-forward validation, and pre-registered decision gates.

---

## Why This Matters Beyond Sports Analytics
While evaluated on European football match data, the statistical and software architecture in this project directly addresses core challenges in **operations research, demand forecasting, and program monitoring (MEAL)**:
* **Overdispersed Count Processes:** Modeling discrete event arrivals where variance exceeds the mean (\(\operatorname{Var}(X) > \operatorname{E}(X)\)), such as inventory stockouts, emergency clinic visits, or call-center spikes, replacing uncalibrated Poisson assumptions with Negative Binomial dispersion.
* **Proper Scoring Rules Over Binary Accuracy:** Optimizing probability distributions using **Brier Score**, **Log Loss**, and **Reliability Diagrams** rather than classification accuracy, ensuring forecasts support risk-weighted decision policies.
* **Disciplined Production Decision Gates:** Distinguishing genuine structural improvements from small-sample variance through hypothesis testing (e.g., two-proportion z-tests) before modifying live production parameters.
* **Leakage-Proof Walk-Forward Architecture:** Enforcing strict pre-kickoff immutability triggers to ensure zero lookahead bias or post-event data leakage.

---

## Executive Summary
This production engine models team-level offensive output across the English Premier League, La Liga, Serie A, Bundesliga, and Ligue 1. The architecture evolved through two controlled ablations:

1. **Rate Formulation (λ Generator):** A 4-season, **5,111-match** backtest proved that multiplicative team/opponent ratings compounded extreme errors in high-volume matchups (bias slope \(-0.223/\lambda\)). An additive rate blend resolved the bias across 5 of 6 diagnostic criteria.
2. **Probability Engine (CDF):** Replacing a standard Poisson model with an overdispersed **Negative Binomial distribution (\(r = 10.9\))** improved Brier error on primary decision lines and shifted production calibration from negative drift (over-promising) to a conservative positive buffer.

In live production tracking, high-confidence selections (\(P(\text{Over 3.5}) > 70\%\)) converted at **75% (October)**, **82% (November)**, and **86% (December MTD)**. In keeping with rigorous data science practice, these headline hit rates are treated as operational monitoring metrics pending the completion of our pre-registered **1,500-pick review gate**.

---

## The Engineering Problem
The scanner estimates expected team-level shots on target (\(\lambda\)) and computes the probability of clearing discrete threshold lines (\(L \in \{2.5, 3.5, 4.5, 5.5\}\)). 

Initial baseline testing uncovered two systemic failure modes:
1. **Multiplicative Tail Distortion:** Multiplying team offensive volume by opponent concession relative to league averages inflated \(\lambda\) above \(9.5\) in marquee matchups, overestimating extreme right-tail events.
2. **Poisson Variance Compression:** Under the Poisson assumption (\(\operatorname{Var}(X) = \lambda\)), confidence intervals were artificially narrow, failing to reflect match-state dynamics (e.g., a leading team downshifting attacking intensity).

To prevent confounding, each component was isolated, backtested, and validated sequentially.

---

## Phase 1 — Diagnose the Rate Formulation

**Research Question:** Does a multiplicative attack/defense cross-product outperform an additive blend for estimating expected match SOT (\(\lambda\))?

**Empirical Evidence (5,111 matches | 5 European leagues | Sep 2023 – Sep 2026):**
* The additive model won **5 of 6 pre-registered diagnostic tests** (aggregate score **+10 / +12**).
* The multiplicative baseline exhibited severe decile bias (\(-0.223\) slope per \(\lambda\)-unit, where \(\text{Bias} = \text{Actual} - \text{Predicted}\)):
  * **Bottom Decile (\(D_0, \lambda \approx 7.3\)):** \(+0.56\) (under-projected low-volume teams).
  * **Top Decile (\(D_9, \lambda \approx 10.7\)):** \(-0.26\) (heavily over-projected dominant teams).
* Monthly temporal drift ranged from \(-0.19\) to \(+0.76\) (\(+0.016/\text{month}\)), whereas additive rates remained stable.

**Production Implementation:**
$$\lambda = 0.60 \times \text{Rate}_{\text{attack}} + 0.40 \times \text{Rate}_{\text{conceded}}$$

* **Rolling Window:** Trailing current-season completed matches, capped at \(n = 12\).
* **Venue Policy:** Role-based split (home attack vs. away conceded) if venue samples \(n \ge 3\); otherwise falls back to overall matches if \(n \ge 5\).
* **Strict Fallback Rule:** Venue and overall means are never blended; matches with \(n < 5\) are flagged as `insufficient_data`.

---

## Phase 2 — Ablate the Probability Distribution

Holding the additive \(\lambda\) fixed, the standard Poisson CDF was ablated against a **Negative Binomial distribution**:

$$\operatorname{Var}(X) = \lambda + \frac{\lambda^2}{r}, \qquad r = 10.9$$

Parameterizing with success probability \(p = \frac{r}{r + \lambda}\), the survival probability of clearing threshold line \(L\) is computed via the regularized incomplete beta function \(I_x(a, b)\):

$$P(X > L) = 1 - I_{\frac{r}{r+\lambda}}\bigl(r, \lfloor L \rfloor + 1\bigr)$$

### Live Walk-Forward Validation (Oct Poisson \(n = 298\) vs. Nov NB \(n = 270\))

| Line | Oct Poisson Brier | Nov NB Brier | Oct Raw Accuracy | Nov Raw Accuracy | Calibration Gap (Oct → Nov)* |
|---|---:|---:|---:|---:|---:|
| **Over 3.5** | `0.2219` | **`0.2014`** | `65.8%` | **`70.0%`** | `-0.0347` → `+0.0438` |
| **Over 4.5** | `0.2384` | **`0.2266`** | `60.7%` | **`62.6%`** | `-0.0113` → `+0.0413` |
| **Over 5.5** | **`0.2108`** | `0.2209` | **`68.1%`** | `64.8%` | `-0.0277` → `+0.0543` |

*\* Calibration Gap = Observed Hit Rate − Mean Predicted Probability. Reference: An uninformative coin toss scores 0.2500 Brier error.*

**Analytical Takeaways:**
1. **Error Reduction:** Brier error dropped substantially on Over 3.5 (\(-0.0205\)) and Over 4.5 (\(-0.0118\)).
2. **Calibration Inversion:** The model shifted from negative drift (over-promising probability) to a conservative positive buffer (real-world events clearing the line at higher rates than modeled).
3. **Metric Decoupling:** Over 5.5 Brier error slightly degraded, proving that no single probability distribution uniformly dominates across all threshold tails.

**The December 3 Decision Gate:**
A two-proportion hypothesis test on the Over 3.5 accuracy increase (65.8% vs. 70.0%) yielded \(z = 1.077, p = 0.282\). Because the gain did not reach statistical significance at \(\alpha = 0.05\), production parameters were **frozen** to prevent reactionary hyperparameter tuning, establishing the **1,500-pick sample gate** before any further model revisions.

---

## Phase 3 — Production Monitoring & Execution Policy

In live production, we decouple **Signal Generation** from **Execution Policy**:

```text
[ Statistical Engine ]              [ Execution Policy ]
Negative Binomial (r=10.9)   --->   Down-Stepping Buffer:
P(Over 3.5) > 70%                   Execute on Over 2.5 Floor Line
Expected SOT >= 4.5                 Sidestep Inflated O5.5 Game-State Traps
