# R. Bhargavi | Data Analytics Portfolio
B.Tech Data Science • 2027 batch • Practice project portfolio

Seven end-to-end analytics learning projects, with datasets, reproducible analysis, model outputs, report source files, and dashboard previews.

**[Download the complete portfolio (all seven projects)](All_Seven_Analytics_Projects.zip)** · [Dashboard gallery](index.html) · [Verification summary](verified_outputs.html)

## Projects

| Project | Core tools | Files |
| --- | --- | --- |
| Retail Sales Analysis | Power Query + DAX + Power BI | [Complete source ZIP](01_Retail_Sales.zip) · [Dashboard](01_Retail_Sales_Dashboard.png) |
| Customer Segmentation | Python / Colab + Power BI | [Complete source ZIP](02_Customer_Segmentation.zip) · [Dashboard](02_Customer_Segmentation_Dashboard.png) · [Notebook](02_Customer_Segmentation_Colab.ipynb) |
| Data Cleaning & Quality | Power Query + Power BI | [Complete source ZIP](03_Data_Cleaning.zip) · [Dashboard](03_Data_Cleaning_Dashboard.png) |
| Sentiment Analysis | Python / Colab + Power BI | [Complete source ZIP](04_Sentiment_Analysis.zip) · [Dashboard](04_Sentiment_Analysis_Dashboard.png) · [Notebook](04_Sentiment_Analysis_Colab.ipynb) |
| House Price Prediction | Python / Colab + Power BI | [Complete source ZIP](05_House_Price_Prediction.zip) · [Dashboard](05_House_Price_Prediction_Dashboard.png) · [Notebook](05_House_Price_Prediction_Colab.ipynb) |
| Wine Quality Prediction | Python / Colab + Power BI | [Complete source ZIP](06_Wine_Quality_Prediction.zip) · [Dashboard](06_Wine_Quality_Prediction_Dashboard.png) · [Notebook](06_Wine_Quality_Prediction_Colab.ipynb) |
| Fraud Detection | Python / Colab + Power BI | [Complete source ZIP](07_Fraud_Detection.zip) · [Dashboard](07_Fraud_Detection_Dashboard.png) · [Notebook](07_Fraud_Detection_Colab.ipynb) |

## Dashboard previews

### Retail Sales Analysis
Sales KPIs, product/category performance and trend analysis

![Retail Sales Analysis dashboard preview](01_Retail_Sales_Dashboard.png)

### Customer Segmentation
RFM and K-means customer grouping

![Customer Segmentation dashboard preview](02_Customer_Segmentation_Dashboard.png)

### Data Cleaning & Quality
Before/after data quality and cleaning audit

![Data Cleaning & Quality dashboard preview](03_Data_Cleaning_Dashboard.png)

### Sentiment Analysis
TF-IDF and sentiment classification

![Sentiment Analysis dashboard preview](04_Sentiment_Analysis_Dashboard.png)

### House Price Prediction
Regression, price prediction and residual analysis

![House Price Prediction dashboard preview](05_House_Price_Prediction_Dashboard.png)

### Wine Quality Prediction
Classification and model evaluation

![Wine Quality Prediction dashboard preview](06_Wine_Quality_Prediction_Dashboard.png)

### Fraud Detection
Imbalanced classification and risk review

![Fraud Detection dashboard preview](07_Fraud_Detection_Dashboard.png)

## Reproduce the analysis
1. Download and extract the complete ZIP (or download an individual project ZIP). Each project contains a README with ordered instructions, input CSVs, prepared outputs, report definitions, and DAX or notebook code as relevant.
2. For Retail Sales and Data Cleaning, open Power BI Desktop and follow the Power Query and DAX instructions. The other five projects include Google Colab-ready notebooks; upload the notebook and its CSVs, run the cells, and use the prepared results in Power BI.
3. Open the individual PBIP file and keep its .Report and .SemanticModel folders beside it. The complete source ZIP also includes a combined seven-report PBIP. Refresh and validate the actual reports in Power BI Desktop; if an authored PBIP does not load, rebuild it from the provided CSVs and mappings.

## What was verified
- Five Python notebooks executed locally: 32 code cells, 18 exported CSVs matched the included results.
- Retail and cleaning calculations were independently replicated and matched; the seven PBIP report structures were statically checked.
- Power BI Desktop execution, Power Query M execution, and report refresh were **not** verified here. The PNG and HTML dashboards are independently generated previews, not actual Power BI Desktop screenshots.
- All datasets are synthetic practice data, not real customers or employer records. This is a learning portfolio, not a claim of production deployment.

[Validation details](VALIDATION.txt) · [Expected results](expected_results.json)

## Tools
Power BI Desktop, Power Query, DAX, Python, pandas, scikit-learn, Jupyter / Google Colab and GitHub.
