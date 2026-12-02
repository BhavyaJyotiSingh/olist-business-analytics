# Olist E-Commerce Business Analysis

An end-to-end commercial and logistics analysis of 99,441 historical orders from the Brazilian marketplace Olist, connecting category revenue concentration, delivery SLA bottlenecks, customer repeat behavior, and Portuguese review text to concrete operational recommendations.

Live summary report: [https://ichiroulol.github.io/olist-business-analytics/](https://ichiroulol.github.io/olist-business-analytics/)

Notebook: [`olist_analytics.ipynb`](olist_analytics.ipynb)

![Order fulfillment funnel, monthly delivered GMV, and late-delivery rate](docs/charts/01_funnel_and_monthly_trends.png)

## The business problem

Marketplace operators need clear answers to four operational questions: where gross merchandise value (GMV) concentrates across categories, why deliveries run late across specific states and sellers, how often first-time buyers return, and how delays affect customer ratings. Answering these from raw relational CSV exports requires joining order, item, payment, customer, seller, product, and review tables at consistent grains without double-counting totals.

## Data pipeline and analytical workflow

All data loading, grain normalization, sanity checks, hypothesis tests, text extraction, and chart generation live in [`olist_analytics.ipynb`](olist_analytics.ipynb).

```mermaid
flowchart LR
    Raw["8 Olist CSV Tables (data/raw)"] --> Clean["Clean and deduplicate reviews (latest per order)"]
    Clean --> Grain["Normalize to orders and order_items grains"]
    Grain --> Checks["Grain uniqueness and revenue reconciliation checks"]
    Checks --> KPIs["Funnel, monthly GMV, and 80/20 category Pareto"]
    Checks --> SLA["State, cross-state, and seller late-delivery analysis"]
    Checks --> Retention["Repeat buyer rate, spend quartiles, and payments"]
    Checks --> Reviews["Mann-Whitney U test and CountVectorizer keywords"]
    KPIs --> Report["6 Matplotlib/Seaborn charts + GitHub Pages report"]
    SLA --> Report
    Retention --> Report
    Reviews --> Report
```

Two analytical boundaries apply to all figures in this project: gross order value (`price + freight_value`) measures gross sales because product costs and ad spend are absent from the dataset, and delivery-versus-review comparisons reflect historical associations in observational data.

## Findings and visual breakdown

### Order fulfillment and monthly trends

Out of 99,441 total orders, 96,478 (97.0%) were delivered, generating BRL 15.42M in delivered GMV at an average order value (AOV) of BRL 159.83 and an 8.1% overall late-delivery rate. Monthly delivered volume grew steadily through 2017, peaked during the November 2017 Black Friday surge, and stabilized above BRL 1M per month in early 2018. Late deliveries rose above 21% during the November 2017 peak and again in February to March 2018 before recovering.

### Category concentration (80/20 Pareto)

![Top 15 categories by delivered GMV and cumulative Pareto curve](docs/charts/02_category_pareto.png)

Out of 74 product categories, 18 account for roughly 80% of delivered GMV. Health & Beauty (BRL 1.41M), Watches & Gifts (BRL 1.26M), and Bed, Bath & Table (BRL 1.23M) lead total marketplace sales.

### Delivery SLA bottlenecks

![Late-delivery rate by state and shipping scope](docs/charts/03_delivery_sla_bottlenecks.png)

Delays concentrate heavily by lane and destination state. Among states with at least 1,000 eligible deliveries, Ceara, Bahia, and Rio de Janeiro run 13% to 15% late, compared to under 6% in Sao Paulo, Minas Gerais, and Parana. Cross-state orders (60,961 orders) average 15.2 delivery days and a 9.4% late rate, while same-state orders (34,234 orders) average 8.0 delivery days and a 6.1% late rate.

### Customer retention and payment mix

![Total GMV by customer segment and payment mix by order-value quartile](docs/charts/04_customer_segments_and_payments.png)

Across 93,358 unique customers with delivered orders, 2,801 (3.0%) placed a second delivered order inside the dataset window, with a median of 29 days (mean 81.2 days) between first and second purchase. High-value one-time buyers (top spend quartile, single order) generate BRL 8.43M, accounting for more than half of delivered GMV. Credit cards dominate across every order-value quartile, while boleto usage falls as order value rises.

### Late deliveries, review scores, and voice of the customer

![Review score distribution for on-time vs late deliveries](docs/charts/05_late_vs_ontime_reviews.png)

Late orders (`n = 7,661`) average a 2.57 review score compared to 4.29 for on-time orders (`n = 88,163`), a `-1.73` point gap (Mann-Whitney U test, `p < 0.001`). Nearly half of late deliveries receive 1 star, whereas over 60% of on-time deliveries receive 5 stars.

![Top Portuguese terms in 1-2 star vs 4-5 star reviews](docs/charts/06_review_keywords.png)

Written comments skew heavily toward dissatisfied buyers: 77% of 1-star reviews include text compared to 36% of 5-star reviews. Term and bigram counts show 1 to 2 star comments centering on non-delivery (`nao recebi`, `entrega`, `entregue`), while 4 to 5 star comments repeatedly praise early delivery (`antes prazo`, `recomendo`, `qualidade`).

## Recommendations

1. Recalibrate promised delivery estimates and carrier routing on cross-state lanes into high-delay states such as CE, BA, and RJ.
2. Audit high-volume sellers (at least 30 delivered orders) with late-delivery rates above 25% and low average review scores.
3. Run targeted second-purchase retention campaigns for high-value one-time buyers within 30 days of delivery, matching the observed 29-day median repeat window.

## Technology stack

| Layer | Technologies | Role in the project |
| --- | --- | --- |
| Data processing | Python, Pandas, NumPy | Cleaning 8 relational CSVs, normalizing order vs item grains, and computing KPIs |
| Statistics & NLP | SciPy (`mannwhitneyu`), scikit-learn (`CountVectorizer`) | Non-parametric rating comparison and Portuguese unigram/bigram extraction |
| Visualization & publishing | Matplotlib, Seaborn, Jupyter, GitHub Pages | Publication charts and static HTML executive report |

## Analytical decisions and trade-offs

1. Separating `orders` and `order_items` tables before calculating GMV, AOV, and delivery metrics avoids inflating order counts or order-level totals when carts contain multiple items.
2. Deduplicating reviews to the latest entry per `order_id` ensures one rating per order when running delivery-versus-review tests, trading away multi-review history on a small fraction of orders.
3. Using the non-parametric Mann-Whitney U test fits skewed 1-to-5 star ordinal ratings better than a parametric t-test that assumes normality.
4. Keeping the entire analysis inside a self-contained Jupyter notebook backed by raw CSVs makes every metric, sanity check, and chart reproducible from a single `pip install -r requirements.txt`.

## My contribution

I independently designed and executed the analysis workflow, grain-reconciliation checks, statistical test selection, Portuguese keyword extraction, visualization suite, and static GitHub Pages summary report. Data manipulation, statistical routines, and text vectorization rely on Pandas, NumPy, SciPy, scikit-learn, Matplotlib, and Seaborn.

## Running locally

1. Download the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle and place the CSV files in `data/raw/`.
2. Install dependencies and open the notebook:

```bash
pip install -r requirements.txt
jupyter notebook olist_analytics.ipynb
```
