import matplotlib.pyplot as plt

plt.figure(figsize=(10, 5), dpi=300)
plt.hist(sample, bins=35, edgecolor="#1E3A8A", alpha=0.85, label="Simulated Claims")
plt.axvline(x=182000, color="#EF4444", linestyle="--", linewidth=2, label="95% Reserve Threshold ($182,000)")
plt.title("Simulated Annual Insurance Claims Cost (10,000 Trials)", fontsize=12, fontweight="bold")
plt.xlabel("Total Annual Claims Cost ($)", fontsize=10)
plt.ylabel("Frequency", fontsize=10)
plt.legend()
plt.tight_layout()
plt.savefig("claims_histogram.png", dpi=300, bbox_inches="tight")
plt.show()
