# 🛒 E-Commerce Sales & Profitability Analysis  
**End-to-End Data Analytics Project using Python & Matplotlib**

This project analyzes historical **e-commerce transaction data** to uncover the relationship between **sales growth and profitability**. The focus is on identifying **profit drivers, margin risks, regional inefficiencies, and product-level performance** to support data-driven business decisions.

---

## 📌 Business Problem  
High sales volume often masks underlying profitability issues. This project addresses:

- Lack of visibility into **product-level profit margins**
- Hidden **regional performance gaps**
- Aggregated data obscuring **time-based and seasonal trends**
- Revenue growth occurring **without profit growth**

**Key Insight:** Revenue without profitability visibility creates costly business blind spots.

---

## 📂 Dataset Overview  

- **Total Transactions:** 3,500  
- **Variables (7):**
  - Date  
  - Product  
  - Category  
  - Region  
  - Quantity  
  - Sales  
  - Profit  

### Analytical Scope  
- Descriptive & Diagnostic Analytics  
- Historical performance analysis  
- No predictive modeling or machine learning  

---

## 🛠 Tech Stack  
- Python  
- Pandas  
- NumPy  
- Matplotlib  

---

## 🧹 Data Preparation & Feature Engineering  

### Data Cleaning  
- Date conversion for time-series analysis  
- Zero missing values and duplicates verified  
- Logical consistency checks applied  

### Feature Engineering  
New metrics created:
- Profit Margin (%)  
- Sales per Unit  
- Profit per Unit  
- Year & Month extraction  

Result: Clean, analysis-ready dataset with enhanced analytical dimensions.

---

## 📈 Key Analyses & Findings  

### Overall Performance  
- **Sales growth ≠ Profit growth**  
- Revenue expansion observed alongside margin compression  
- Dual-axis visualization of yearly sales vs profit  

---

### ⏱ Time & Seasonality Trends  
- Strong monthly seasonality patterns  
- **November & July** consistently outperform  
- Certain months generate **40%+ above baseline sales**

---

### 📦 Category Performance  

- **Electronics:** $850K sales | $125K profit | 14.7% margin  
- **Apparel:** $620K sales | $195K profit | 31.5% margin  
- **Home Goods:** $490K sales | $88K profit | 18.0% margin  

High revenue does not always translate into high profitability.

---

### 🌍 Regional Analysis  
- **West:** High sales, weaker margins  
- **East:** Best profit efficiency (27.8%)  
- **South:** Lowest profitability despite moderate sales  

---

### 🎯 Product & Efficiency Insights  
- Top 10 products generate **65% of total profit**  
- High sales volume ≠ high profit  
- Some high-volume products are loss-making  
- Weak correlation between quantity sold and profit reveals efficiency gaps  

---

## 💡 Business Recommendations  

1. Prioritize profitability over volume  
2. Optimize product portfolio  
3. Apply region-specific pricing and cost strategies  
4. Align inventory and marketing with seasonal demand  

---

## 🚀 Conclusion  
Profit concentration creates business risk. Sustainable growth requires diversification and continuous optimization of underperforming products and regions.
