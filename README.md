# Olist Customer Retention & Segmentation (Python)

**Question:** Why do so few e-commerce customers come back, and which customers should marketing focus on to win a second purchase?

**Data:** ~100,000 real, anonymised orders from Olist, a Brazilian e-commerce marketplace (public dataset, 2016–2018): orders, customers, payments and reviews.
**Stack:** Python, pandas, matplotlib, seaborn, Jupyter.

## Key findings
1. **97% of customers buy only once.** After cleaning, just **3.0%** of 93,104 customers ever placed a second order.
2. **Low retention is business-wide, not seasonal.** On average only **0.48%** of customers bought again the month after their first purchase, and **every monthly cohort stayed below 1%** for the following 12 months.
3. **A small, recent, high-spending group is the best target.** "New – high value" customers are **9.6% of customers but 22.9% of revenue**, spending about **2.5×** more than other new customers.
4. **Late deliveries wreck satisfaction.** Only 6.8% of orders were late, but **62% of late orders got a 1–2 star review vs. 9% of on-time orders**, rising to **~80%** when more than a week late.

![Bad reviews by delivery lateness](docs/images/late_delivery_reviews.png)

## Recommendations
- **Protect the delivery promise:** set realistic delivery estimates and prioritise orders at risk of being late. Even 1–3 days late triples bad reviews (9% → 32%).
- **Run a second-purchase campaign for recent high-value buyers** (bought in the last 180 days, top 25% of spend).
- **Test a "sorry" voucher for late orders** with an A/B test, and measure whether it raises repeat buying.

## Analysis
### 1. Data checks and cleaning: [`01_explore_and_clean.ipynb`](notebooks/01_explore_and_clean.ipynb)
- **Customer ID trap:** `customer_id` is new for every order (99,441 values). The real person is `customer_unique_id` (96,096). Using the wrong one would make every customer look like a first-time buyer.
- Kept **delivered orders from Jan 2017 to Aug 2018** (96,211 orders). 2016 and Sept–Oct 2018 had only a handful of orders because the data is incomplete, and cancelled orders aren't real purchases.

### 2. Cohort retention: [`02_cohort_retention.ipynb`](notebooks/02_cohort_retention.ipynb)
Customers grouped by first-purchase month and tracked for up to 12 months. Months a cohort hadn't reached yet are left blank rather than shown as 0%.

![Cohort retention heatmap](docs/images/cohort_retention.png)

### 3. Customer segments: [`03_rfm_segments.ipynb`](notebooks/03_rfm_segments.ipynb)
Classic 5-band RFM scoring **fails** here: with 97% of customers on one order, frequency can't be split into five groups. So I adapted it, treating frequency as *one vs. repeat* and segmenting on **recency** (last 180 days) and **spend** (top 25%).

| Segment | % of customers | % of revenue | Avg spend |
|---|---:|---:|---:|
| One-time – inactive | 57.7% | 55.3% | 158 |
| New – regular | 29.7% | 16.2% | 90 |
| **New – high value** | **9.6%** | **22.9%** | **395** |
| Loyal – slipping away | 1.7% | 3.0% | 298 |
| Loyal – active | 1.3% | 2.5% | 322 |

![Customer segments](docs/images/rfm_segments.png)

### 4. Delivery vs. reviews and repeat buying: [`04_delivery_vs_reviews.ipynb`](notebooks/04_delivery_vs_reviews.ipynb)
| | Orders | Avg review | 1–2 star reviews (95% CI) |
|---|---:|---:|---|
| On time | 89,182 | 4.29 | **9.2%** (9.0–9.4%) |
| Late | 6,378 | 2.27 | **62.4%** (61.2–63.5%) |

Customers whose **first order was late** came back **2.5%** of the time (CI 2.1–2.9%) vs **3.0%** (CI 2.9–3.2%) for on-time customers. The gap is small and **not proof of cause**: customers in remote areas, or buying bulky products, may get more late deliveries *and* buy less often anyway.

## Run it
1. Download the Olist dataset from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and unzip the CSV files into `data/raw/`.
2. Install the libraries:
   ```bash
   python -m pip install pandas numpy matplotlib seaborn jupyterlab
   ```
3. Run the notebooks in order (01 → 04). Notebook 01 creates the cleaned file used by the others.

## Project structure
```
├── notebooks/       # 01 clean → 02 cohorts → 03 segments → 04 delivery vs. reviews
├── docs/images/     # charts used in this README
└── data/            # raw/ and processed/ (not committed; see "Run it")
```

## Limitations
- 20 months of data, so long-term loyalty can't be measured.
- "Spend" is the total paid per order (including freight). The dataset doesn't state the currency, so amounts are unlabelled.
- Reviews and delivery dates show association, not causation.

---
Bogapriya Muralikannan · [LinkedIn](https://www.linkedin.com/in/boga-priya-96008hb)
