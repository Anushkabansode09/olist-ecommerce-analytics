# A/B Test Analysis: Payment Type vs Order Value
**Dataset:** Olist Brazilian E-Commerce (100K+ orders)  
**Tools:** Python, Pandas, SciPy, Matplotlib, Seaborn

## Objective
Test whether voucher-based orders have statistically different 
order values compared to credit card orders.

## Groups
| Group | Payment Type | Sample Size |
|-------|-------------|-------------|
| Control | Credit Card | 76,505 |
| Treatment | Voucher | 3,866 |

## Methodology
- Normality check via Shapiro-Wilk test → both groups non-normal
- Applied Mann-Whitney U test (non-parametric, appropriate for skewed data)
- Calculated rank-biserial correlation for effect size

## Results
| Metric | Credit Card | Voucher |
|--------|------------|---------|
| Mean Order Value | R$163.94 | R$98.15 |
| Median Order Value | R$107.08 | R$64.81 |
| Sample Size | 76,505 | 3,866 |

- **p-value:** < 0.0001 (statistically significant)
- **Effect size:** 0.34 (moderate)
- **Credit card orders are 67% higher in value than voucher orders**

## Business Recommendations
1. Avoid blanket voucher discounts — target them to high-AOV categories only
2. Prioritize credit card checkout optimization (UX, EMI options)
3. Implement voucher floor — restrict vouchers to orders above R$150

## Visualizations
![A/B Test Results] in screenshot.png
