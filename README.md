# Olist E-Commerce Business Analysis

A business analysis of the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (~99K orders), all in [`olist_analytics.ipynb`](olist_analytics.ipynb).

Read the summary report on [GitHub Pages](https://bhavyajyotisingh.github.io/olist-business-analytics/).

## What the notebook covers

1. Data prep and sanity checks: loads 8 Olist CSVs, keeps the latest review per order, builds `orders` and `order_items`, and checks grain and revenue totals.
2. Executive KPIs and monthly trends: fulfillment funnel, delivered GMV, AOV, month-over-month growth, and late-delivery rates.
3. Category Pareto (80/20): categories that account for 80% of GMV and how much freight adds to each.
4. Delivery bottlenecks: late rates across high-volume states, same-state vs. cross-state vs. multi-seller orders, and high-volume sellers with frequent delays.
5. Customer retention and payment mix: repeat purchase rate, spend quartiles, and payment types by order value.
6. Late deliveries and review scores: Mann–Whitney U test and rating distribution comparison.
7. Voice of the customer: most common terms in 1–2 star vs. 4–5 star Portuguese review comments.
8. Findings and recommendations for operations, category management, and retention.

## Running it locally

1. Download the Olist CSVs from Kaggle and put them in `data/raw/`.
2. Install the dependencies and open the notebook:
   ```bash
   pip install -r requirements.txt
   jupyter notebook olist_analytics.ipynb
   ```

Gross order value (`price + freight_value`) measures sales rather than profit, because the dataset has no product cost or ad spend data.
