# 🛒 E-Commerce Orders — Exploratory Data Analysis (EDA)

**By:** [Your Name Here]
**Level:** Beginner Data Scientist
**Tools:** Python · Pandas · Matplotlib

---

## 📌 Project Overview

In this project I performed a complete Exploratory Data Analysis (EDA)
on an E-Commerce Orders dataset containing 1200 orders.

The goal of EDA is to understand the data deeply before building
any machine learning model. I asked business questions and found
answers using Python code and visualizations.

---

## ❓ Business Questions I Answered

- Which product is ordered the most?
- What is the most common order status?
- How do customers prefer to pay?
- Where do most customers come from?
- Which month has the highest number of orders?
- What is the average order value?
- Are there any missing values in the data?

---

## 📂 Dataset Description

| Column | Type | Description |
|---|---|---|
| OrderID | Text | Unique ID for each order |
| Date | Date | When the order was placed |
| CustomerID | Text | Unique ID for each customer |
| Product | Text | Product ordered (Laptop, Phone, Tablet etc.) |
| Quantity | Number | How many units ordered |
| UnitPrice | Number | Price of one item |
| ShippingAddress | Text | Delivery address |
| PaymentMethod | Text | How customer paid |
| OrderStatus | Text | Delivered / Cancelled / Returned / Shipped / Pending |
| TrackingNumber | Text | Package tracking ID |
| ItemsInCart | Number | Items in cart at checkout |
| CouponCode | Text | Discount coupon used (if any) |
| ReferralSource | Text | Where customer came from |
| TotalPrice | Number | Final price paid |

**Total rows    :** 1200 orders
**Total columns :** 14
**Missing values:** CouponCode had 309 missing (filled with NoCoupon)
**Duplicates    :** None found

---

## 🔍 What I Did — Step by Step

### Step 1 — Loaded the Excel file
Used `pd.read_excel()` to load the `.xlsx` file into Python
and checked the shape, column names, and data types.

### Step 2 — Checked data quality
- Found 309 missing values in CouponCode column
- Fixed by filling empty cells with the word "NoCoupon"
  because empty means the customer did not use any coupon
- Checked for duplicate rows — none found

### Step 3 — Analyzed text columns
Used `value_counts()` on every text column to count
how many times each unique value appears:
- Products sold
- Order status breakdown
- Payment method usage
- Referral source breakdown
- Coupon usage

### Step 4 — Analyzed number columns
Used `describe()` to get full statistics for number columns:
- Average, minimum, maximum order value
- Quantity ordered per order
- Items in cart at checkout

### Step 5 — Extracted date features
Extracted Month, Day of Week, and Year from the Date column
to find time-based patterns in ordering behavior.

### Step 6 — Group analysis using groupby()
Used `groupby()` to compare groups:
- Average order value per product
- Total orders per referral source
- Average order value per payment method

### Step 7 — Created 6 visualizations
Drew charts to communicate findings visually.

---

## 📊 Key Findings

### Finding 1 — Products are ordered almost equally
```
All 7 products (Laptop, Phone, Tablet, Chair, Printer, Monitor, Desk)
have similar order counts around 170 each.
No single product dominates sales.
```

### Finding 2 — Order statuses are balanced
```
Cancelled   → ~240 orders
Returned    → ~240 orders
Pending     → ~240 orders
Shipped     → ~240 orders
Delivered   → ~240 orders
All statuses are almost equal — unusual for real e-commerce.
```

### Finding 3 — Payment methods are spread evenly
```
Debit Card, Credit Card, Online, Gift Card, Cash
are all used at similar rates by customers.
```

### Finding 4 — Referral sources are balanced
```
Instagram, Google, Facebook, Email, Referral
all bring similar numbers of customers.
```

### Finding 5 — Average order value is $1053
```
Minimum order : $11.39
Average order : $1053.97
Maximum order : $3456.40
Wide range shows customers buy both cheap and expensive items.
```

### Finding 6 — CouponCode had missing data
```
309 out of 1200 orders had no coupon code
This simply means those customers did not use any coupon
Fixed by filling with "NoCoupon" label
```

---

## 📈 Visualizations Created

| Chart | Type | What it shows |
|---|---|---|
| chart1_order_status.png | Bar chart | Count of each order status |
| chart2_products.png | Horizontal bar | Which product sells most |
| chart3_payment_methods.png | Pie chart | Payment method share |
| chart4_monthly_orders.png | Line chart | Orders per month trend |
| chart5_price_distribution.png | Histogram | How prices are spread |
| chart6_referral_source.png | Bar chart | Where customers come from |

---

## 💡 Conclusions

1. The dataset is very balanced across all categories
   which is typical of synthetic/practice datasets

2. CouponCode was the only column with missing values
   and it was easy to fix with a logical assumption

3. Average order value of $1053 suggests mostly
   electronics and furniture purchases

4. No single product, payment method, or referral
   source dominates — all are used equally

5. This data is now clean and ready for machine
   learning models like classification or regression

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `pandas` | Loading Excel file, cleaning, analysis, groupby |
| `matplotlib` | Drawing all 6 charts |

---

## 📁 Project Files

```
📂 ecommerce-eda/
│
├── Dataset_for_Data_Analytics.xlsx   ← original dataset
├── eda_excel.py                      ← complete EDA code
├── chart1_order_status.png           ← bar chart
├── chart2_products.png               ← horizontal bar chart
├── chart3_payment_methods.png        ← pie chart
├── chart4_monthly_orders.png         ← line chart
├── chart5_price_distribution.png     ← histogram
├── chart6_referral_source.png        ← bar chart
└── README.md                         ← this file
```

---

## ▶️ How to Run

**Step 1 — Install required libraries:**
```
pip install pandas matplotlib openpyxl
```

**Step 2 — Put all files in same folder**

**Step 3 — Run the EDA file:**
```
python eda_excel.py
```

**Step 4 — Check your folder**
6 chart images will be saved automatically.

---

## 📚 What I Learned

- How to load Excel files using `pd.read_excel()`
- How to find and fix missing values using `fillna()`
- How to check for duplicate rows using `duplicated()`
- How to analyze text columns using `value_counts()`
- How to analyze number columns using `describe()`
- How to extract month and year from date columns
- How to compare groups using `groupby()`
- How to draw bar charts, pie charts, line charts, histograms
- How to save charts as PNG image files

---

## 🔗 About Me

I am a beginner data scientist currently learning:
- Python (Pandas · NumPy · Matplotlib · Seaborn)
- Machine Learning (Scikit-learn)
- SQL basics
- Data Visualization

This is part of my data science portfolio.
Each project covers one step of the data science pipeline.

---

## 📬 Portfolio Projects

| Project | Description |
|---|---|
| Project 1 | Student Pass/Fail Prediction (Random Forest) |
| Project 2 | E-Commerce EDA (This project) |
| Project 3 | Health Insurance Lead Prediction (Random Forest) |

---

*EDA completed as part of Decodelabs Data Science Internship*
