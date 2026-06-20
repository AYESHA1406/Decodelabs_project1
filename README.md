# Decodelabs_project1

**E-Commerce Order Data Cleaning & Analytics Preparation**


## Project Overview

* Raw e-commerce order dataset of **1,200 transactions** cleaned, audited, and converted into an analytics-ready dataset
* Work covers **data auditing, cleaning, validation, and final export** for downstream analysis (dashboards, BI tools, statistical modeling)
* Project produces two deliverables:

  * **Cleaned_Dataset.xlsx** — cleaned data + full documentation of every change + verification audit
  * **Dataset_for_Data_Analytics.xlsx** — lightweight, analytics-ready export of the same cleaned data, stripped of audit sheets

---

## Dataset Description

* Each record represents a **single customer order**
* Coverage: **1,200 orders from 1,189 unique customers**, spanning **January 1, 2023 – June 30, 2025**

### Columns Included:

* **OrderID** — unique identifier for each order
* **Date** — order date (standardized to YYYY-MM-DD)
* **CustomerID** — unique identifier for the customer
* **Product** — product purchased (Monitor, Phone, Tablet, Chair, Printer, Laptop, Desk)
* **Quantity** — units ordered (range: 1–5)
* **UnitPrice** — price per unit (range: $11.39–$699.93)
* **ShippingAddress** — delivery address
* **PaymentMethod** — Debit Card, Online, Credit Card, Gift Card, Cash
* **OrderStatus** — Shipped, Delivered, Pending, Cancelled, Returned
* **TrackingNumber** — shipment tracking reference
* **ItemsInCart** — number of items in cart at checkout
* **CouponCode** — SAVE10, FREESHIP, WINTER15, or "No Coupon"
* **ReferralSource** — Instagram, Referral, Email, Facebook, Google
* **TotalPrice** — final order value

---

## Data Cleaning Process

### Missing Value Investigation

* Only **CouponCode** contained nulls (**309 of 1,200 rows**)
* Confirmed this reflects orders placed **without a coupon**, not a data error

### Null Value Standardization

* Replaced 309 null CouponCode values with **"No Coupon"**
* Avoided deleting rows or leaving blanks, preserving all records

### Duplicate Detection

* Audited all 1,200 records for:

  * Duplicate OrderIDs
  * Full-row duplicates
* **Result:** Zero duplicates found

### Date Standardization

* Validated all dates as legitimate calendar dates
* Reformatted to **ISO 8601 (YYYY-MM-DD)** standard

### Numeric Consistency Check

* Verified **UnitPrice** and **TotalPrice** rounding precision
* Cross-checked: `TotalPrice = Quantity × UnitPrice`
* **Result:** Zero mismatches found

### Text Field Normalization

* Checked all text fields for:

  * Whitespace issues
  * Inconsistent casing
* **Result:** Zero issues found

### Numeric Range Validation

* Checked **Quantity, UnitPrice, TotalPrice, ItemsInCart** for:

  * Negative values
  * Zero values
  * Out-of-range values
* **Result:** Zero invalid values found

---

## Verification & Quality Assurance

* Formal verification gate logged in **Verification_Audit** sheet

### Results:

* Total records: **1,200**
* Duplicate OrderIDs: **0 → Pass (0% error rate)**
* Fully duplicate rows: **0 → Pass**
* Incorrectly formatted dates: **0 → Pass (0% error rate)**
* Missing values in required fields: **0 → Pass**
* CouponCode nulls: **0 (relabeled) → Pass**
* TotalPrice mismatches: **0 → Pass**

### Conclusion

* Dataset achieved a **0% error rate** on:

  * Unique identifiers
  * Date formatting
* Meets the threshold to proceed to the **analytics stage**

---

## File Structure

### Cleaned_Dataset.xlsx

* **Cleaned_Data** — final cleaned dataset (**1,200 rows × 14 columns**)
* **Change_Log** — documented list of all cleaning actions (**CR001–CR007**)
* **Verification_Audit** — quality gate results and pass/fail status

### Dataset_for_Data_Analytics.xlsx

* **Sheet1** — clean, analysis-ready export (no audit sheets)

---

## How to Use This Project

* Refer to **Cleaned_Dataset.xlsx** for the full audit trail (what was changed and why)
* Use **Dataset_for_Data_Analytics.xlsx** directly for:

  * Data analysis
  * Visualization
  * Modeling
* Import into tools such as:

  * Excel
  * Python (pandas)
  * Power BI
  * Tableau

---

## Key Takeaways

* No row deletions — **every record was preserved**
* Missing coupon codes resolved through **relabeling, not removal**
* Dataset passed all validation checks with a **0% error rate**
* Data is **fully reliable for downstream analytics and reporting**

---
