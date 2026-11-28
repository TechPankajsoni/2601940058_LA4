# 2601940058_LA4
# 📊 Superstore Sales Analytics – LA4

## Power BI and KNIME Analytics Platform

This project demonstrates an integrated approach to Business Intelligence, Predictive Analytics, Machine Learning, Sales Forecasting and Customer Segmentation using the Superstore dataset.

## 👨‍💻 Student Details

- **Name:** Pankaj Soni
- **Roll Number:** 2601940058
- **Course:** MCA (Artificial Intelligence & Machine Learning)
- **University:** K.R. Mangalam University
- **Assessment:** Lab Assessment 4 (LA4)

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard Development and Data Visualization |
| KNIME Analytics Platform | Machine Learning and Data Analytics |
| DAX | Calculated Columns and Measures |
| Power Query | Data Cleaning and Transformation |
| Decision Tree | Profit and Loss Classification |
| k-Means | Customer Segmentation |
| CSV | Data Storage and Exchange |

## 📁 Dataset Overview

| Attribute | Value |
|---|---:|
| Total Records | 9,994 |
| Original Columns | 21 |
| Unique Customers | 793 |
| Total Sales | 2.30M |
| Total Profit | 286.40K |
| Historical Period | 2014–2017 |
| Forecast Period | 2018 |

## 📌 Task 1: Sales Trend Analysis and Forecasting

Developed an interactive Power BI dashboard to analyze historical sales performance and forecast future sales.

### Features

- Total Sales, Total Profit and Total Orders KPI cards
- Yearly Sales and Profit Analysis
- Monthly Sales Trend
- Category-wise Sales Analysis
- Trend Line Analysis
- Monthly Sales Forecast for 2018
- Customized Dashboard Design

## 🌳 Task 2: Decision Tree Classification

Developed a classification model using KNIME to predict whether a transaction results in Profit or Loss.

### KNIME Workflow

CSV Reader → Rule Engine → Column Filter → Table Partitioner → Decision Tree Learner → Decision Tree Predictor → Scorer → CSV Writer

### Methodology

- Created the ProfitStatus target column.
- Removed unnecessary columns and the original Profit column.
- Used stratified sampling.
- Divided the dataset into 70% training and 30% testing data.
- Trained and evaluated the Decision Tree model.
- Exported predictions to a CSV file.

### Model Performance

| Metric | Result |
|---|---:|
| Training Records | 6,995 |
| Testing Records | 2,999 |
| Correct Predictions | 2,810 |
| Incorrect Predictions | 189 |
| Overall Accuracy | 93.70% |
| Cohen's Kappa | 0.795 |
| Profit Precision | 95.60% |
| Profit Recall | 96.70% |
| Loss Precision | 85.40% |
| Loss Recall | 81.40% |

### Confusion Matrix

| Actual / Predicted | Profit | Loss |
|---|---:|---:|
| Profit | 2,337 | 81 |
| Loss | 108 | 473 |

### Decision Tree Insights

- Discounts were identified as the primary splitting attribute.
- Transactions with discounts of 25% or less were predominantly profitable.
- Transactions with discounts above 25% were predominantly loss-making.
- Product sub-category also influenced profitability.

## 👥 Task 3: Customer Segmentation using k-Means

Performed customer segmentation using the k-Means clustering algorithm in KNIME.

### Clustering Features

- Total Customer Sales
- Total Customer Profit
- Average Discount
- Unique Order Count

### KNIME Workflow

CSV Reader → GroupBy → Normalizer → k-Means → Denormalizer

Additional nodes:

- GroupBy
- Color Palette Designer
- Scatter Plot
- CSV Writer

### Cluster Analysis

| Cluster | Customers | Avg. Sales | Avg. Profit | Avg. Discount | Avg. Orders |
|---|---:|---:|---:|---:|---:|
| Cluster 0 | 186 | 4,242.22 | 442.36 | 17.42% | 9.76 |
| Cluster 1 | 209 | 4,306.02 | 823.73 | 11.54% | 6.85 |
| Cluster 2 | 206 | 1,640.02 | -81.73 | 25.57% | 4.73 |
| Cluster 3 | 192 | 1,408.05 | 254.15 | 8.18% | 4.10 |
| **Total** | **793** | | | | |

### Customer Segment Interpretation

- **Cluster 0:** Frequent purchasing customers.
- **Cluster 1:** High-value and highly profitable customers.
- **Cluster 2:** High-discount customers with negative average profit.
- **Cluster 3:** Lower-spending customers with positive average profit.

## 📈 Task 4: Integrated Business Insights Dashboard

Integrated KNIME machine learning results into Power BI to develop a comprehensive Business Insights dashboard.

### Dashboard Features

- Total Sales KPI
- Total Profit KPI
- Total Customers KPI
- Prediction Accuracy KPI
- Key Influencers of Profit and Loss
- Profit Analysis using Decomposition Tree
- Discount-wise Profit and Loss Analysis
- Customer Segmentation Donut Chart
- Conditional Formatting for Profit and Loss

### Prediction Accuracy DAX Measure

```dax
Prediction Accuracy =
DIVIDE(
    COUNTROWS(
        FILTER(
            Predictions,
            Predictions[ProfitStatus] =
            Predictions[Prediction (ProfitStatus)]
        )
    ),
    COUNTROWS(Predictions),
    0
)
```

## 📂 Repository Structure

```text
2601940058_LA4/
│
├── 2601940058_LA4.pbix
├── 2601940058_LA4.knwf
├── Superstore.csv
├── Predictions.csv
├── Customer_Clusters.csv
├── Cluster_Summary.csv
├── 2601940058_LA4_Final_Ordered_Screenshots.pdf
└── README.md
```

## 📸 Practical Screenshots and Documentation

The complete practical documentation includes the front page, workflow configurations, model results, visualizations and final dashboards.

[View Complete Step-by-Step Screenshots](./2601940058_LA4_Final_Ordered_Screenshots.pdf)

Documentation sequence:

**Front Page → Task 2 → Task 1 → Task 3 → Task 4**

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Import the `.knwf` file into KNIME Analytics Platform.
4. Update CSV file paths if required.
5. Execute the KNIME workflow.
6. Refresh the Power BI dashboards.
7. Explore the visualizations and analytical results.

## 💡 Key Business Insights

- Higher discounts are strongly associated with losses.
- Cluster 1 represents the most profitable customer segment on average.
- Cluster 2 requires attention because of negative average profitability.
- Historical sales demonstrate an overall upward trend.
- The Decision Tree model achieved 93.70% classification accuracy.
- Combining Business Intelligence and Machine Learning supports data-driven decision-making.

## 🎯 Learning Outcomes

- Data Cleaning and Transformation
- Business Intelligence Dashboard Development
- DAX Measures and Calculations
- Time Series Forecasting
- Supervised Machine Learning
- Unsupervised Machine Learning
- Decision Tree Classification
- k-Means Clustering
- Model Performance Evaluation
- Integration of KNIME and Power BI

## 📝 Conclusion

This project successfully integrates Power BI and KNIME to transform raw retail data into meaningful business insights. Sales forecasting, profit classification and customer segmentation demonstrate how Business Intelligence and Machine Learning can support strategic business decisions.

## 👨‍💻 Author

**Pankaj Soni**

MCA – Artificial Intelligence & Machine Learning

K.R. Mangalam University

---

⭐ If you find this project useful, consider starring the repository.

**Developed for academic and educational purposes.**
