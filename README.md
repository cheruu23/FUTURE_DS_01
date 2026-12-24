# Business Sales Performance Analytics

Future Interns · Data Science & Analytics · Task 1 (2026)

An analysis of Superstore sales (2014–2017) that shows where the business earns money, where it loses it and what to do next.

## Business questions
- Which products generate the most revenue?
- How do sales change over time?
- Which categories and regions are most profitable?
- Where should the business focus to grow?

## Headline results

| Revenue | Profit | Margin | Orders | Customers |
|---|---|---|---|---|
| $2,297,201 | $286,397 | 12.5% | 5,009 | 793 |

## Key insights
- **Growth:** revenue rose about 20% and profit about 14% in 2017.
- **Seasonality:** September, November and December bring about 43% of revenue.
- **Categories:** Technology and Office Supplies earn about 17% margin, Furniture only 2.5%.
- **Losses:** Tables lost $17,725.
- **Discounts:** lines discounted over 20% lost $135,376.

## Recommendations
1. Require approval for discounts over 20%.
2. Reprice Tables and Bookcases, or stop discounting them.
3. Grow Copiers, Phones, Accessories and Paper.
4. Review discounting in the Central region.
5. Plan stock and campaigns ahead of the peak months.

## Charts
![Monthly revenue and profit](images/monthly_trend.png)
![Profit by sub-category](images/subcategory_profit.png)
![Profit by discount level](images/discount_profit.png)

## Project structure
```
├── dashboard/index.html   # interactive dashboard
├── data/                  # place Superstore.csv here
├── images/                # exported charts
├── notebooks/             # analysis notebook
├── reports/               # business report and summary tables
└── README.md
```

## How to run
```bash
git clone <your-repository-url>
cd <repository-folder>
pip install pandas matplotlib jupyter
jupyter notebook notebooks/business_performance_analysis.ipynb
```
Put `Superstore.csv` in `data/`, then choose **Restart & Run All**. To view the dashboard, open `dashboard/index.html` in a browser.

## Tools
Python, pandas, Matplotlib, Jupyter, HTML, CSS and JavaScript.

## Author
**Cherinet Asrat (Cheruu)** · [GitHub](https://github.com/cheruu23) · [Portfolio](https://cheruu23-personal-website-cheruu23.vercel.app)
