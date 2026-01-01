# 🛡️ Insurance Analytics Dashboard

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Status](https://img.shields.io/badge/Status-Completed-green)

> **A Power BI project to analyze insurance policy trends, claim settlement ratios, and financial performance across different demographics.**

---

## 📊 Dashboard Overview

This interactive dashboard provides a 360-degree view of the insurance portfolio. It enables stakeholders to drill down into specific policy types (Auto, Health, Home, etc.) and analyze the efficiency of the claims processing department.

### 📸 Dashboard Preview

> ![Dashboard Screenshot](assets/dashboard_preview1.png)
> ![Dashboard Screenshot](assets/dashboard_preview2.png)
---

## 📌 Problem Statement
The insurance company needs to understand its portfolio performance to optimize pricing and risk management. Key business questions addressed include:
* Which **Policy Type** generates the highest revenue (Premium Amount)?
* What is the **Claim Settlement Ratio** across different categories?
* Are there specific age groups or genders that file more claims?
* How does the **Coverage Amount** correlate with the **Premium** charged?

---

## 📂 Dataset Description
The dataset contains **10,004 records** of policyholders with the following key attributes:

| Column | Description |
| :--- | :--- |
| `PolicyNumber` | Unique identifier for the insurance policy |
| `Gender` & `Age` | Demographics of the policyholder |
| `PolicyType` | Category (Auto, Travel, Health, Home, Life) |
| `PremiumAmount` | Amount paid by the customer for the policy |
| `CoverageAmount` | Maximum liability amount for the insurer |
| `ClaimAmount` | Amount claimed by the customer |
| `ClaimStatus` | Status of the claim (Settled, Pending, Rejected) |

---

## 🧠 Key Insights & Features

### 1. Financial Performance
* **Total Premium vs. Total Claims:** A direct comparison to measure profitability.
* **Premium by Policy Type:** Identifies which products (e.g., Life vs. Auto) are the primary revenue drivers.

### 2. Claims Analysis
* **Claim Status Distribution:** Visualizes the % of claims that are **Settled**, **Pending**, or **Rejected**.
* **High-Risk Segments:** Highlights policy types with disproportionately high claim amounts.

### 3. Customer Demographics
* **Age Binning:** Analysis of policy preferences across different age groups (e.g., "Do younger people prefer Travel insurance?").
* **Gender Analysis:** Comparative view of premiums and claims between Male and Female policyholders.

---

## 🛠️ Tech Stack
* **Tool:** Microsoft Power BI
* **Data Source:** CSV (Flat File)
* **Data Cleaning:** Power Query (ETL)
* **Data Modeling:** Star Schema (if applicable)

---

## 🚀 How to Run
1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/Insurance-Analytics.git](https://github.com/YOUR_USERNAME/Insurance-Analytics.git)
    ```
2.  **Open the Report:**
    * Launch **Power BI Desktop**.
    * Open the `Insurance.pbix` file.
3.  **Refresh Data (Optional):**
    * If you want to connect your own data, go to `Transform Data` -> `Data Source Settings` and point it to your local `InsuranceData.csv`.

---

## 🤝 Contributing
Contributions are welcome! Please create a Pull Request for any suggestions or improvements.

**Author:** [Vedant Pawar]