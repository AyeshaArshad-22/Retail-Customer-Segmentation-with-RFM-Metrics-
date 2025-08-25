This project demonstrates **Customer Segmentation** using **RFM (Recency, Frequency, Monetary) Analysis** on retail transaction data.  
The goal is to identify different customer groups (e.g., Champions, Loyal Customers, At Risk, etc.) to help businesses improve marketing strategies and customer relationship management.  

---

## 📂 Project Workflow
1. **Data Loading & Exploration**  
   - Load the dataset (`online_retail.csv`)  
   - Inspect columns, missing values, and data types  

2. **Data Cleaning**  
   - Remove missing `CustomerID`  
   - Convert `InvoiceDate` to datetime format  
   - Create a new feature: `TotalPrice = Quantity × UnitPrice`  

3. **RFM Calculation**  
   - **Recency**: Days since the last purchase  
   - **Frequency**: Number of unique invoices  
   - **Monetary**: Total money spent  

4. **RFM Scoring**  
   - Assign scores (1–5) for each R, F, M metric using quantiles  
   - Combine scores into an **RFM Score**  

5. **Customer Segmentation**  
   - Segment customers into groups such as:  
     - Champions  
     - Loyal Customers  
     - Big Spenders  
     - At Risk  
     - Hibernating  
     - New Customers  

---

## 🛠️ Technologies Used
- **Python**
- **Pandas**
- **Matplotlib**
- **Seaborn**

---

## 📊 Example Output
- Cleaned dataset with calculated RFM values  
- Customer RFM scores and assigned segments  
- Distribution of customers across different segments  

---

## 🚀 How to Run
1. download file
2. run on jupyter notebook
3. don't forget to download given dataset



 
