#  Internet Connectivity Insights by Region

##  Project Overview
This project analyzes global data on school children’s internet connectivity, focusing on differences by region, income group, wealth quintile, and rural vs urban residence.  

The dataset contained 90 entries across multiple features such as region, income group, and household wealth quintiles. After cleaning (removing duplicates and handling missing values), 87 records remained for analysis.  

Goal: Explore how socioeconomic and geographic factors influence internet access among children.  

---
## Dataset
Source not included (due to restrictions). If needed, please contact me for details.

##  Data Preparation
- Removed duplicate rows (3 duplicates dropped).  
- Converted relevant columns from object → numeric datatypes.  
- Checked for missing values (only a few in Residence columns).  
- Exported a cleaned dataset for further exploration.  

---

##  Key Insights
1. Regional disparities:  
   - ECA (Eastern/Central Asia) had the highest median connectivity (~81%).  
   - SSA (Sub-Saharan Africa) had the lowest (~7%).  

2. Wealth inequality:  
   - Mean connectivity among the **richest quintile** was ~62%.  
   - Among the **poorest quintile**, it dropped to ~19%.  

3. Residence differences:
   - Urban children: ~44% average connectivity.  
   - Rural children: ~27% average connectivity.  

4. Country extremes:  
   - Some countries (e.g., Somalia, North Macedonia, Sri Lanka) appeared in both highest-poorest and highest-richest categories, showing within-country inequality.  

---

##  Visualizations
- Boxplot by region - clear regional gaps in connectivity.  
  ![Boxplot by region](plots/boxplot_region.png)


---

##  Tools Used
- Python (Pandas, Numpy) — data cleaning, aggregation.  
- Seaborn, Matplotlib — data visualization.  
- Jupyter Notebook — interactive analysis.  

---

