import random as rd
import statistics as st
import numpy.random as npr
import matplotlib.pyplot as plt

# ---------------------------------------------------------
# 1. Input Parameters
# ---------------------------------------------------------
insurance_holder = 400
pr_insurance_claim = 0.04
pr_totaled = 0.3
min_cost = 3000
max_cost = 35000
likely_cost = 15000
repair_mean = 2000
repair_std = 400

# ---------------------------------------------------------
# 2. Monte Carlo Simulation (10,000 Trials)
# ---------------------------------------------------------
trials = 10000
sample = list()

for i in range(trials):
    num_files = npr.binomial(insurance_holder, pr_insurance_claim)
    num_totaled = npr.binomial(num_files, pr_totaled)
    num_repair = num_files - num_totaled
    total_cost = 0.0

    for j in range(num_totaled):
        total_cost = total_cost + rd.triangular(min_cost, max_cost, likely_cost)

    for j in range(num_repair):
        total_cost = total_cost + rd.normalvariate(repair_mean, repair_std)

    sample.append(total_cost)

# ---------------------------------------------------------
# 3. Histogram Visualization
# ---------------------------------------------------------
plt.hist(sample, edgecolor='k')
plt.title('Simulated Annual Insurance Claims Cost (10,000 Trials)')
plt.xlabel('Total Annual Cost ($)')
plt.ylabel('Frequency')
plt.show()

# ---------------------------------------------------------
# 4. Mean & 95% Confidence Interval
# ---------------------------------------------------------
sample_mean = st.mean(sample)
sample_std = st.stdev(sample)
print('Mean Total annual claims = %.2f' % st.mean(sample))

moe = 1.96 * sample_std / (len(sample) ** 0.5)
lcl = sample_mean - moe
ucl = sample_mean + moe
print('The 95%% confidence interval for the true mean cost is (%6.2f, %6.2f)' % (lcl, ucl))

# ---------------------------------------------------------
# 5. Tail-Risk Probability & Reserve Adequacy
# ---------------------------------------------------------
proportion = sum(1 for x in sample if x > 160000) / len(sample)
print('There is a %5.2f%% chance of cost exceeding $160000.' % (100 * proportion))

moe = 1.645 * (proportion * (1 - proportion) / len(sample)) ** 0.5
lcl = proportion - moe
if lcl < 0.0:
    lcl = 0.0
ucl
