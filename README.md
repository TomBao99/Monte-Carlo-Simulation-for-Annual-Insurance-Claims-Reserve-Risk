![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Stochastic%20Modeling-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Data%20Viz-11557C?style=flat)
![Domain](https://img.shields.io/badge/Risk%20Analytics-Monte%20Carlo-2EA44F?style=flat)

# 🛡️ Monte Carlo Simulation: Annual Insurance Claims & Capital Reserve Adequacy

A **10,000-trial stochastic model** in Python simulating claim frequency, total-loss vs. repair severity, and minimum capital reserve requirements for insurer solvency.

---

## 📊 Executive Summary

| Simulations | Mean Annual Claims | 95% Confidence Interval | 95% Capital Reserve Threshold |
| :---: | :---: | :---: | :---: |
| **10,000 Trials** | **$107,007.02** | **$106,201.11 – $107,812.94** | **$182,000** |

> [!IMPORTANT]
> **Strategic Recommendation:** The insurer needs at least **$182,000** in reserve assets to maintain a **95% probability** of covering total annual claims without insolvency.

---

## ⚙️ Simulation Methodology & Parameters

Each of the **10,000 simulated years** models claim generation and cost aggregation across a portfolio of 400 policyholders:

| Parameter / Component | Distribution / Value | Description |
| :--- | :--- | :--- |
| **Policyholders** | $N = 400$ | Total active insurance holders in the portfolio |
| **Claim Frequency** | $\text{Binomial}(n=400, p=0.04)$ | Number of claims filed in a given year |
| **Totaled Vehicle Frequency** | $\text{Binomial}(n=\text{claims}, p=0.30)$ | Subset of claims resulting in a total loss |
| **Repairable Vehicle Frequency** | $\text{Total Claims} - \text{Totaled Claims}$ | Subset of claims requiring standard repairs |
| **Totaled Vehicle Severity** | $\text{Triangular}(\$3,000, \$15,000, \$35,000)$ | Cost distribution (min, mode, max) per totaled vehicle |
| **Repair Severity** | $\text{Normal}(\mu=\$2,000, \sigma=\$400)$ | Cost distribution per repairable claim |


---

## 📐 1. Mean & 95% Confidence Interval

```python
import statistics as st

sample_mean = st.mean(sample)
sample_std = st.stdev(sample)
print(f"Mean Total Annual Claims = ${sample_mean:,.2f}")

moe = 1.96 * sample_std / (len(sample) ** 0.5)
lcl, ucl = sample_mean - moe, sample_mean + moe
print(f"95% Confidence Interval: (${lcl:,.2f}, ${ucl:,.2f})")
```

> [!TIP]
> **Simulation Results**
> * **Mean Total Annual Claims:** `$107,007.02`
> * **95% Confidence Interval:** `($106,201.11, $107,812.94)`

---

## 🛡️ 2. Tail-Risk Probability & Reserve Adequacy

```python
# Probability of annual claims exceeding $160,000
proportion = sum(1 for x in sample if x > 160000) / len(sample)
print(f"Probability exceeding $160,000: {proportion * 100:.2f}%")

moe = 1.645 * (proportion * (1 - proportion) / len(sample)) ** 0.5
lcl = max(0.0, proportion - moe)
ucl = proportion + moe
print(f"90% Confidence Interval: ({lcl:.4f}, {ucl:.4f})")
```

| Risk Metric | Result |
| :--- | :--- |
| **Tail-Risk Probability ($\text{Cost} > \$160,000$)** | **10.68%** |
| **90% Confidence Interval** | `[10.17% – 11.19%]` |
| **95% Capital Adequacy Requirement** | **$182,000** |

---
## Conclusion
```
Across 10,000 simulated years, annual claims average $107,007, while maintaining at least $182,000 in capital reserves ensures a 95% probability of covering severe tail-risk losses
```

