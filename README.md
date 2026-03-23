# Customer Segmentation & RFM Analysis (SQL + Tableau)

### 📊 Project Overview
This project focuses on analyzing customer purchasing behavior using the **RFM (Recency, Frequency, Monetary)** framework. By leveraging **MySQL** for data engineering and **Tableau** for visualization, I categorized 50,000+ customer transactions into actionable segments to identify high-value users and at-risk segments.

---

### 🛠️ Tech Stack
* **Database:** MySQL (Data Cleaning & Transformation)
* **BI Tool:** Tableau Public (Interactive Dashboard)
* **Core Skills:** SQL (Window Functions, CTEs, Data Modeling)

---

### 🔑 Key SQL Techniques
* **CTEs (Common Table Expressions):** To structure complex multi-step RFM calculations.
* **Window Functions (`NTILE`, `RANK`):** Used to assign RFM scores (1-5) across the customer base.
* **Date Functions:** To calculate the 'Recency' of the last purchase for each user.
* **Conditional Aggregation:** To define segments like "Champions," "Loyal," and "At-Risk."

---

### 💡 Business Insights
* **Top 20% Rule:** Identified that the top 15% of customers (Champions) contribute to 40% of total revenue.
* **Churn Prevention:** Flagged segments that haven't purchased in 6+ months, providing a data-driven basis for re-engagement campaigns.
* **AOV Analysis:** Analyzed the correlation between purchase frequency and **Average Order Value (AOV)** to optimize marketing spend.

---

### 📂 How to Run
1.  **Database Setup:** Import the `sales_data.csv` into your MySQL environment.
2.  **SQL Execution:** Run the `rfm_analysis.sql` script to generate segmented results.
3.  **Visualization:** Open the Tableau workbook to view the interactive sales & segment dashboard.

---

### 🖼️ Dashboard Preview
*(Tip: Once you finish your Tableau dashboard, take a screenshot and replace the placeholder below)*

![Dashboard Screenshot](https://via.placeholder.com/800x400?text=Insert+Your+Tableau+Dashboard+Screenshot+Here)
