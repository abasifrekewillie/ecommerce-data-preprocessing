# Data Science Project 1 – Data Preprocessing for an E-Commerce Dataset

## Project Objective

Clean, transform and prepare an e-commerce transaction dataset for analysis and machine learning. The project covers data exploration, quality assessment, missing value treatment, outlier detection, feature engineering, encoding, scaling, validation and export.


## Dataset

**File:** `dataset/Dataset_for_Data_Analytics.xlsx`

Customer transaction records from an e-commerce business (1,200 orders, 1 Jan 2023 – 30 Jun 2025).

| Column | Description |
|---|---|
| OrderID | Unique order identifier |
| Date | Order date |
| CustomerID | Customer identifier (1,189 unique customers) |
| Product | Product purchased (7 categories) |
| Quantity | Units purchased (1–5) |
| UnitPrice | Price per unit |
| ShippingAddress | Delivery address |
| PaymentMethod | Payment type (5 categories) |
| OrderStatus | Order status (5 categories) |
| TrackingNumber | Unique tracking number |
| ItemsInCart | Items in the cart (1–10) |
| CouponCode | Coupon used (missing = no coupon) |
| ReferralSource | Traffic source (5 categories) |
| TotalPrice | Order total (equals Quantity × UnitPrice in every raw row) |

* **Rows:** 1,200
* **Original features:** 14


## Libraries Used

pandas, numpy, matplotlib, seaborn, scikit-learn, scipy, openpyxl (see `requirements.txt`).


## Project Structure

```text
Data Science Project 1/
│
├── dataset/
│   └── Dataset_for_Data_Analytics.xlsx
│
├── notebooks/
│   └── Data_Cleaning.ipynb
│
├── outputs/
│   ├── cleaned_dataset.csv
│   ├── cleaned_dataset.xlsx
│   ├── model_ready_dataset.csv
│   └── plots/
│
├── report/
│   └── Data_Preprocessing_Report.docx
│
├── .gitignore
├── LICENSE
├── requirements.txt
└── README.md
```


## Steps Performed

1. **Data loading** – imported the Excel file, checked shape, types and sample rows.
2. **Data exploration** – descriptive statistics, distributions, category counts, correlation matrix.
3. **Data quality assessment** – missing values, duplicates, category consistency, unique-ID checks and a business-rule check (TotalPrice = Quantity × UnitPrice).
4. **Missing value treatment** – only `CouponCode` was missing (309 rows, 25.75%). Missingness was checked against other columns and showed no strong pattern. Mode imputation was compared with a "No Coupon" label. Mode imputation would assign `FREESHIP` to all 309 rows and nearly double its count (313 → 622), so "No Coupon" was used. Mean, median and KNN imputation do not apply to a nominal text column.
5. **Outlier detection and treatment** – IQR (1.5 × IQR) and Z-score (|z| > 3). IQR found 8 outliers, all in `TotalPrice` (orders of 5 units at about 667–691 each). The Z-score method found none. Values were capped at the IQR bounds rather than deleted. The raw value is kept in `TotalPrice_Original`.
6. **Feature engineering** – `AverageSpendPerCartItem`, `OrderMonth`, `OrderQuarter`, `OrderYear`, `WeekendOrder`. The ratio feature had 19 IQR outliers, which were capped too.
7. **Encoding** – one-hot encoding (`drop_first=True`) of Product, PaymentMethod, OrderStatus, CouponCode and ReferralSource. `WeekendOrder` is already binary, so no label encoding was needed.
8. **Scaling** – `StandardScaler` on Quantity, UnitPrice, ItemsInCart, TotalPrice and AverageSpendPerCartItem (model-ready file only).
9. **Validation** – ten automated checks (no missing values, no duplicates, 1,200 rows kept, no remaining IQR outliers, features present, scaling correct, fully numeric model file, CSV/Excel exports match).
10. **Export** – two datasets (below).


## Output Files

| File | Contents | Use for |
|---|---|---|
| `outputs/cleaned_dataset.csv` / `.xlsx` | 1,200 × 20. Cleaned, **unscaled**, original category labels, engineered features, `TotalPrice_Original` | Analysis and reporting |
| `outputs/model_ready_dataset.csv` | 1,200 × 30. One-hot encoded, standardised, ID columns and `Date` removed | Machine learning |

The scaler in the notebook is fitted on the full dataset for demonstration. For a real model, split into train and test sets first and fit the scaler on the training set only, to avoid data leakage.


## Key Results

* No duplicate records; all 1,200 orders retained.
* 309 missing coupon values labelled "No Coupon".
* 8 `TotalPrice` values capped at 3,330.41. These were genuine high-value orders, so check `TotalPrice_Original` if exact revenue matters. Capped rows no longer satisfy Quantity × UnitPrice.
* 19 `AverageSpendPerCartItem` values capped.
* Weekend orders make up 29.8% of orders (2 of 7 days would be 28.6%).
* The data covers 2.5 years, so January–June appear in three years and July–December in two. The monthly and quarterly charts show this coverage effect, not seasonality.


## Visualisations

Saved in `outputs/plots/`:

* Histograms and boxplots before cleaning, and before vs after treatment
* Category count plots
* Correlation heatmaps (before, and before vs after)
* Missing-value heatmap and scatterplots
* Orders by month, quarter and weekday/weekend


## How to Run

```bash
git clone <repository-url>
cd "Data Science Project 1"
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/Data_Cleaning.ipynb` and run all cells from top to bottom. The notebook uses relative paths (`../dataset/`, `../outputs/`), so keep the folder structure unchanged. It regenerates the cleaned datasets and plots in `outputs/`.


## Author

**Abasifreke Willie**

Data Analyst | Data Science Enthusiast
