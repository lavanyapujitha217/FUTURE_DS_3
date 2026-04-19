# FUTURE_DS_03 - Marketing Funnel & Conversion Performance Analysis

## Objective
Analyze Superstore data to identify marketing funnel 
conversion drop-offs, channel performance, and opportunities 
to improve lead-to-customer conversion.

## Tools Used
- Python (Google Colab)
- Pandas, Matplotlib, Seaborn

##  Funnel Overview
| Stage | Description | Count |
|-------|-------------|-------|
| Stage 1 | Total Orders (Awareness) | 5009 |
| Stage 2 | Discounted Orders (Engagement) | ~2900 |
| Stage 3 | Profitable Orders (Conversion) | ~4000 |
| Stage 4 | Repeat Customers (Retention) | 781 |

## Drop-off Analysis
- Stage 1→2: Many orders without discount engagement
- Stage 2→3: Discounted orders not always profitable
- High discounts = lower profit margin

## Channel Performance
- Best Channel: First Class / Same Day (highest margin)
- Worst Channel: Standard Class (lowest margin)

## Segment Insights
- Consumer segment: largest volume
- Home Office: highest profit margin
- Corporate: most consistent conversion

## Recommendations
1. Reduce discount dependency — hurts overall profit
2. Focus campaigns on best converting segment
3. Optimize worst performing shipping channel
4. Re-target drop-off customers at Stage 2→3
5. Push high-margin products during peak months
6. Increase repeat customer rate with loyalty programs

## Files
- `FUTURE_DS_Task3.ipynb` - Complete analysis notebook
- `Sample - Superstore.csv` - Dataset
- `funnel_dashboard.png` - Dashboard visualization
