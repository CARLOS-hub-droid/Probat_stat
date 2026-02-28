# Probat_stat
# Probat_stat projet: Tooth Growth Analysis in Guinea Pigs
This project investigates the effect of Vitamin C supplementation on tooth growth in guinea pigs using the classic ToothGrowth dataset. The analysis explores how different delivery methods and dosage levels impact odontoblast length, a key indicator of tooth development.

# I - Research Questions
Does orange juice have a significantly greater impact on tooth growth than pure Vitamin C?

Does the dose level (0.5, 1.0, 2.0 mg/day) significantly affect tooth growth?

Is there an interaction between delivery method and dosage?

# II - Dataset Overview
The ToothGrowth dataset contains measurements from 60 guinea pigs:

Sample size: 60 observations

Supplement types: VC (ascorbic acid) and OJ (orange juice)

Dose levels: 0.5, 1.0, and 2.0 mg/day

Response variable: Odontoblast length (measure of tooth growth)

# III - Key Findings
# Overall Statistics
Mean tooth length: 18.81 units

Standard deviation: 7.65 (high variability)

Range: 4.2 to 33.9 units

#  Supplement Comparison
Orange juice: Mean length = 20.66 mm

Vitamin C: Mean length = 16.96 mm

Average difference: 3.70 mm in favor of orange juice

# Dose-Dependent Effects
Dose Level	Comparison	Result
0.5 mg	OJ vs VC	Orange juice significantly better (p = 0.0052)
1.0 mg	OJ vs VC	Orange juice significantly better (p = 0.0008)
2.0 mg	OJ vs VC	No significant difference (p = 0.9638)
Main Conclusions
Orange juice is generally more effective than pure Vitamin C, except at the highest dose (2.0 mg/day) where both methods are equally effective.

The advantage of orange juice is most pronounced at lower supplementation levels.

# IV - Visualizations
The analysis includes:

Histogram of tooth length distribution

Boxplots comparing supplement types

Boxplots showing interaction between supplement type and dose level

# V - Statistical Methods
Two-sample t-tests for overall supplement comparison

Stratified t-tests at each dose level

Descriptive statistics and data visualization

# VI -Requirements
R (with ggplot2 for visualizations)

Or Python (with pandas, matplotlib, seaborn, scipy)

# How to Run
Clone this repository

Load the ToothGrowth dataset (built-in in R, or available in various Python libraries)

Run the analysis scripts to reproduce the statistical tests and visualizations
