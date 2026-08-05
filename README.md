# Case Study: Telecom Customer Churn & Retention Analysis

**Author:** Jose Carlos Flores Muñoz  
**Field:** Data Analytics & Business Intelligence  
**Tools Used:** Google Sheets, SQL, Tableau / Data Visualization  

---

## 1. Executive Summary
This strategic data analytics case study measures and mitigates customer churn within the telecommunications sector. By analyzing a dataset of **7,043 customers**, the overall churn rate was identified at **26.5%** (1,869 customers), representing a direct monthly revenue loss of **$139,130.85 USD** (30.5% of total monthly billed revenue).

---

## 2. Key Performance Indicators (KPIs)

| Key Metric (KPI) | Recorded Value | Financial Impact / Percentage |
| :--- | :--- | :--- |
| **Total Customers** | 7,043 | 100% of active customer base |
| **Total Monthly Revenue** | $456,116.60 USD | Monthly Recurring Revenue (MRR) base |
| **Lost Customers (Churn: Yes)** | 1,869 | **26.5%** Overall Churn Rate |
| **Monthly Revenue Lost to Churn** | $139,130.85 USD | **30.5%** loss in financial volume |

---

## 3. Critical Risk Factors Identified

### A. Vulnerability by Contract Type
Pivot table analysis reveals that short-term contracts pose the highest operational risk for customer loss:

| Contract Type | Total Customers | Retained (No) | Churned (Yes) | Churn Rate (%) | Lost Revenue (USD) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Month-to-month** | 3,875 | 2,220 | 1,655 | **42.7%** | $120,847.10 |
| **One year** | 1,473 | 1,307 | 166 | **11.3%** | $14,118.45 |
| **Two year** | 1,695 | 1,647 | 48 | **2.8%** | $4,165.30 |

* **Key Finding 1:** 88.5% of all cancellations occur among customers on month-to-month contracts.
* **Key Finding 2:** Securing a 1-year or 2-year contract drops the churn rate dramatically from 42.7% to under 12%.

### B. Frictional Loss by Internet Service Type
Connectivity infrastructure analysis shows that **Fiber Optic** customers exhibit the highest churn rate across the portfolio (exceeding **40%**), compared to **DSL** (~20%) and non-internet users (~10%). This is primarily driven by high monthly rates coupled with a lack of bundled value-add services such as technical support and online security.

---

## 4. SQL Queries for Data Extraction and Validation

```sql
-- Query 1: Churn Rate and Monthly Lost Revenue by Contract Type
SELECT 
    Contract,
    COUNT(customerID) AS Total_Customers,
    SUM(CASE WHEN Churn = 'Yes' THEN 1 ELSE 0 END) AS Churn_Customers,
    ROUND(SUM(CASE WHEN Churn = 'Yes' THEN 1 ELSE 0 END) * 100.0 / COUNT(customerID), 2) AS Churn_Rate_Pct,
    ROUND(SUM(CASE WHEN Churn = 'Yes' THEN MonthlyCharges ELSE 0 END), 2) AS Lost_Monthly_Revenue
FROM 
    telco_churn
GROUP BY 
    Contract
ORDER BY 
    Churn_Rate_Pct DESC;

-- Query 2: Churn Rate by Internet Service Type
SELECT 
    InternetService,
    COUNT(customerID) AS Total_Customers,
    SUM(CASE WHEN Churn = 'Yes' THEN 1 ELSE 0 END) AS Churn_Customers,
    ROUND(SUM(CASE WHEN Churn = 'Yes' THEN 1 ELSE 0 END) * 100.0 / COUNT(customerID), 2) AS Churn_Rate_Pct
FROM 
    telco_churn
GROUP BY 
    InternetService
ORDER BY 
    Churn_Rate_Pct DESC;

