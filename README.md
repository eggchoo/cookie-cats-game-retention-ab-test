# Cookie Cats Game — A/B Testing of Retention & Engagement

A complete A/B test analysis of the Cookie Cats mobile game's progression-gate placement experiment (gate_30 vs gate_40), demonstrating **decision-making under realistic statistical ambiguity** — triangulating statistical significance, effect size, and business significance to reach a defensible product call.

## Project highlights

- **End-to-end A/B testing SOP**: SRM check → distribution diagnostics → method selection → hypothesis testing → effect size → decision
- **Method matching to data type**: **Mann-Whitney U** for skewed continuous metric, **two-proportion z-test** for binary retention metrics
- **Pragmatic SRM judgment**: detected statistically significant SRM (p=0.009) but waived based on <1% absolute deviation (large-sample sensitivity)
- **Effect-size aware decision**: rejected the "statistically significant but practically zero" engagement gain (rank-biserial r = -0.008) in favor of the **business-material 7.1% relative D7 retention loss**
- **Conclusion**: **Keep gate_30** — early retention dominates LTV in mobile games

## Why this project matters

The key skill shown is **triangulating three signals — statistical sig + effect size + business sig — rather than mechanically reporting p-values**. Most junior analysts would either (a) declare gate_40 a winner based on `sum_gamerounds` p<0.05, or (b) declare no winner based on retention_1 p>0.05. The mature decision requires reading all three metrics together.

## Method stack

| Component | Tool | Why |
|---|---|---|
| SRM check | `scipy.stats.chisquare` | Validate randomization |
| Distribution check | histogram + boxplot + log-scale | Confirm skewness |
| Engagement metric test | `scipy.stats.mannwhitneyu` | Non-parametric for skewed data |
| Effect size for U | rank-biserial correlation | Standard for Mann-Whitney |
| Retention metric tests | `statsmodels.proportions_ztest` | Standard for binary outcomes |
| 95% CI | `statsmodels.proportion_confint` | Quantify uncertainty |

## Key findings

| Metric | gate_30 | gate_40 | Test | p-value | Effect size | Verdict |
|---|---|---|---|---|---|---|
| sum_gamerounds | mean 24.0 | mean 24.0 | Mann-Whitney U | 0.039 | r_rb = **-0.008** | Stat sig but **practically zero** |
| D1 retention | 38.9% | 38.3% | z-test | 0.096 | -0.6pp | **Not significant** |
| D7 retention | **11.81%** | 10.97% | z-test | **0.0002** | -0.84pp (-7.1% rel) | **Stat sig AND business material** |

**Decision**: **Keep gate_30**. Engagement gain from gate_40 is essentially zero, while D7 retention loss (-7.1% relative) translates to estimated -4% to -8% LTV impact.

## Repository structure

```
.
├── cookie_cats_ab_test_game_retention.ipynb   # Main notebook
├── cookie_cats.csv                            # User-level data (90k users)
└── README.md
```

## Running the notebook

```bash
pip install pandas numpy scipy seaborn matplotlib statsmodels
jupyter notebook cookie_cats_ab_test_game_retention.ipynb
```

## Decision-making framework

| Question | This project's answer |
|---|---|
| Is SRM present? | Yes (p=0.009), but |
| Is SRM material? | No (<1% absolute deviation, large-sample sensitivity) → proceed |
| Is the engagement effect stat sig? | Yes (Mann-Whitney p=0.039) |
| Is the engagement effect material? | No (r_rb=-0.008 ≈ random) → ignore |
| Is the retention effect stat sig? | Yes (D7 p=0.0002) |
| Is the retention effect material? | **Yes** (-7.1% relative D7 → ~-4-8% LTV) → decisive |
| **Final decision** | **Reject gate_40, keep gate_30** |

## Limitations

See **"Limitations & Future Work"** in the notebook. Key points:

- 14-day observation window only (no true LTV signal)
- No monetization data (ARPU, ARPPU)
- No user profile (cannot do segmented analysis)
- Fixed-horizon test (not sequential; cannot peek safely)

## Future work

1. Extend to 30-90 day observation for LTV impact
2. Add monetization metrics (essential for games)
3. Segmented analysis — gate_40 may be optimal for specific user types
4. Sequential testing design (mSPRT) for production environment
5. Multi-armed test (25/30/35/40 simultaneously) to find optimum
6. Cohort effect check (stratify by install week)

## License

MIT for the notebook. Underlying data: see Kaggle.
