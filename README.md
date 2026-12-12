# Supply Chain Analysis & Late Delivery Prediction

An end-to-end Python data analytics project exploring shipping performance, profitability, operational bottlenecks and late-delivery risk using the DataCo supply chain dataset.

## Project Objectives

- Clean and analyze historical supply chain records.
- Calculate delay metrics and evaluate profitability across delay durations.
- Identify high-delay shipping modes, regions, customer segments and departments.
- Explore monthly, weekday and hourly patterns.
- Build a baseline Random Forest classifier for late-delivery risk.

## Tools & Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn (SMOTE), Jupyter Notebook.

## Dataset

| Metric | Value |
|---|---:|
| Original records | 180,519 |
| Original columns | 53 |
| Bundled analytical columns | 20 |
| Records after excluding canceled shipments | 172,765 |

The bundled compressed CSV retains the analytical columns and removes unused fields, including customer names, emails, passwords, addresses, identifiers and coordinates. Counts refer to order-line records, not unique orders. The notebook reads the compressed file directly.

Source: Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS*, Mendeley Data, V5. [Dataset and citation](https://doi.org/10.17632/8gx2fvg2k6.5). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); columns removed for this project.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Delayed records | 94,523 |
| Delay rate | 54.71% |
| On-time or early shipping | 45.29% |
| 90th percentile delay among delayed records | 3 days |
| Profitable records | 80.66% |
| Loss-making records | 18.69% |
| Break-even records | 0.65% |
| Sum of positive profit | $7.5M |
| Net profit on delayed records | $2.1M |

Delay is calculated as the difference in whole days between shipping and order timestamps minus scheduled shipment days. Net profit on delayed records is not an estimate of financial loss caused by delays.

## Analysis & Visualizations

### Delay Distribution and Profitability

![Delay distribution and profit analysis](Screenshots/delay-and-profit-analysis.png)

- Approximately 31% of records were delayed by one day.
- Approximately 15.9% were delayed by two days.
- Average profit was lowest for records delayed by three days among the observed delay categories.

### Bottleneck Detection

![Operational bottlenecks](Screenshots/bottleneck-analysis.png)

- First Class had a 100% engineered delay rate, followed by Second Class (79.8%) and Standard Class (39.8%).
- Central Africa had the highest regional delay rate shown (58.7%).
- Home Office had the highest delay rate among customer segments (55.4%).

### Regional Delay Factors

![Central Africa delay factors](Screenshots/regional-delay-drivers.png)

First Class, Second Class and payment-review status were among the highest-delay groups in Central Africa. These are associations, not established causal effects; group sizes should be checked before making operational decisions.

### Time-Based Analysis

![Monthly, weekday and hourly trends](Screenshots/time-based-analysis.png)

August and September had delay rates of approximately 55.4%. The highest hourly rate shown was at 20:00 (57.1%).

## Machine Learning

The notebook uses frequency encoding, a stratified 80/20 train/test split, SMOTE applied only to the training set, and Random Forest classification. Target: `Late_delivery_risk` (different from the engineered delay KPI).

| Test metric | Original notebook result |
|---|---:|
| Accuracy | 74% |
| Precision (positive class) | 79% |
| Recall (positive class) | 75% |
| F1-score (positive class) | 77% |

These are stored baseline results from the original notebook, not newly trained results. Frequency encoding was fitted before splitting; a stricter future evaluation should fit transformations only on training data, use time-based or order-grouped splits, and validate that all features are available at prediction time.

## Business Recommendations

- Investigate shipping commitments and actual processing times for First and Second Class.
- Review high-delay regions and payment-review workflows, accounting for sample sizes.
- Monitor delay rates and profit trends together; do not infer causal financial losses from descriptive comparisons.
- Validate the prediction model on future orders before operational deployment.

## Repository Structure

```text
Supply-Chain-Analysis/
├── Dataset/
│   └── DataCoSupplyChainDataset.csv.gz
├── Analysis/
│   └── Supply_Chain_Analysis.ipynb
├── Screenshots/
│   └── Analysis visualizations (.png)
├── requirements.txt
├── .gitignore
└── README.md
```

## How to Run

1. Download or clone this repository.
2. Open a terminal in the repository folder and install dependencies:

   ```bash
   pip install -r requirements.txt
   jupyter notebook
   ```

3. Open `Analysis/Supply_Chain_Analysis.ipynb` and choose **Run All**. No dataset extraction is required.

## Author

**Affan Tyagi** | [GitHub](https://github.com/affantyagi)
