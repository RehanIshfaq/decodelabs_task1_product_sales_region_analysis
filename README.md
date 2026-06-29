# DecodeLabs Project 1 — Product Sales Region Analysis

An end-to-end data science pipeline covering data ingestion, cleaning, exploratory analysis, visualization, and predictive modeling on a regional product sales dataset.

---

## Dataset

**File:** `Product-Sales-Region.xlsx`  
**Records:** 1,500 rows × 19 columns

| Column | Type | Description |
|---|---|---|
| `OrderID` | String | Unique order identifier |
| `Date` / `OrderDate` / `DeliveryDate` | Numeric | Order and delivery timestamps |
| `Region` | Categorical | East, West, North, South, Central |
| `Product` | Categorical | Laptop, Phone, Tablet, Desk, Chair, Monitor, Printer |
| `Quantity` | Integer | Units sold per order |
| `UnitPrice` | Float | Price per unit (USD) |
| `TotalPrice` | Float | Quantity × UnitPrice × (1 - Discount) |
| `Discount` | Float | Discount rate (0.0 – 0.15) |
| `ShippingCost` | Float | Shipping cost per order |
| `StoreLocation` | Categorical | Store A / B / C / D |
| `CustomerType` | Categorical | Retail or Wholesale |
| `CustomerName` | String | Anonymized customer ID |
| `Salesperson` | Categorical | Alice, Bob, Carlos, Diana, Eva, Frank |
| `RegionManager` | Categorical | Region-level manager |
| `PaymentMethod` | Categorical | Cash, Credit Card, Debit Card, Gift Card, Online |
| `Promotion` | Categorical | FREESHIP, SAVE10, WINTER15 (nullable) |
| `Returned` | Binary | 0 = Not Returned, 1 = Returned |

---

## Pipeline

### Task 1 — Data Collection & Understanding
- Loaded dataset via `pd.read_excel()`
- Inspected shape, dtypes, column inventory, and descriptive statistics

### Task 2 — Data Cleaning & Preprocessing
- Null check across all columns
- Categorical null imputation using column mode
- Duplicate detection
- Exported cleaned file: `Product-Sales-Region-Cleaned-Version.xlsx`

### Task 3 — Exploratory Data Analysis (EDA)
- Mean, median, mode for all numeric columns
- Min/max range analysis
- Pearson correlation matrix
- IQR-based outlier detection and capping per numeric column

---

## Task 4 — Data Visualization

### Total Sales by Region
> North leads all regions at ~$960K in total sales. South is the lowest at ~$820K.

![Total Sales by Region](Screenshots/total_sales_by_region.png)

---

### Quantity Sold by Product
> Tablet has the highest quantity sold (~2,580 units). Phone is the lowest (~1,975 units).

![Quantity Sold by Product](Screenshots/quantity_by_product.png)

---

### Distribution of Quantity
> Near-uniform distribution across quantity bins (1–20), with frequency ranging between 130–160 orders per bin.

![Distribution of Quantity](Screenshots/quantity_distribution.png)

---

### Payment Method Distribution
> All five payment methods are nearly equally distributed — Online (21.5%), Cash (20.8%), Credit Card (19.9%), Debit Card (19.3%), Gift Card (18.4%).

![Payment Method Distribution](Screenshots/payment_method_pie.png)

---

### Returned vs Non-Returned Orders
> 100% of orders in the cleaned dataset are marked as non-returned (label = 0).

![Returned vs Non-Returned Orders](Screenshots/returned_orders_pie.png)

---

### Discount vs Total Price
> Discount is applied at 4 discrete levels: 0.00, 0.05, 0.10, 0.15. Total price range is consistent across all discount tiers ($0–$9,800).

![Discount vs Total Price](Screenshots/discount_vs_totalprice.png)

---

## Task 5 — Predictive Model

**Target:** `TotalPrice`  
**Features:** `Quantity`, `UnitPrice`, `Discount`, `ShippingCost`  
**Algorithm:** Linear Regression (`sklearn`)  
**Split:** 80/20 train-test (`random_state=42`)  
**Metrics:** MAE, R² Score

### Actual vs Predicted Total Price
> Model tracks well at higher price ranges. Variance is higher in the low-price range (0–2000), indicating underfitting at lower values.

![Actual vs Predicted Total Price](Screenshots/actual_vs_predicted.png)

---

## Tech Stack

| Library | Usage |
|---|---|
| `pandas` | Data ingestion, cleaning, grouping, export |
| `numpy` | Numeric operations |
| `matplotlib` | All visualizations |
| `scikit-learn` | Model training, evaluation |

---

## How to Run

```bash
pip install pandas numpy matplotlib scikit-learn openpyxl
jupyter notebook DecodeLabs_Project_1.ipynb
```

Place `Product-Sales-Region.xlsx` in `/content/` if using Colab, or update the path in Task 1.

---

## Author

**Rehan Ishfaq		imchrehan@gmail.com**  
# DecodeLabs
# decodelabs_task1_product_sales_region_analysis
# decodelabs_task1_product_sales_region_analysis
