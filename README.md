# Retail Analytics Capstone

**Boston University | M.S. in Data Science | December 2026**

An end-to-end retail analytics project integrating machine learning, cloud data engineering, SQL, business intelligence, and model deployment across four retail datasets.

The project examines different datasets for four stages of the retail lifecycle:

- **Amazon Reviews 2023**: Product popularity and demand
- **Instacart Market Basket Analysis**: Repeat purchasing behavior
- **US E-Commerce 2020**: Order profitability
- **Olist E-Commerce**: Post-purchase customer satisfaction


## Project Showcase

- [Live Olist Prediction App](https://olist-satisfaction-predictor.streamlit.app/)
- [Technical & Non-Technical Capstone Reports](capstone_report/Final_Integrated_CapstoneProject.pdf)
- [Power BI Dashboard Documentation](powerbi/README.md)
- [Azure Data Engineering Documentation](azure/README.md)
- [SQL Scripts](sql/)

## Project Highlights

- Analyzed four retail datasets spanning product performance, purchasing behavior, profitability, and customer satisfaction.
- Developed supervised and unsupervised machine learning models using scikit-learn.
- Built reusable Azure Data Factory pipelines for data ingestion and processing.
- Created curated analytical views using Azure Synapse Serverless SQL.
- Developed interactive Power BI dashboards for business reporting.
- Deployed a customer satisfaction prediction application using Streamlit.
- Completed technical and non-technical reports with modeling results and business recommendations.

## Live Prediction Application

### Olist Customer Satisfaction Predictor

[Launch Interactive Streamlit App](https://olist-satisfaction-predictor.streamlit.app/)

[![Olist Customer Satisfaction Predictor](streamlit_app/images/olist_prediction_app.png)](https://olist-satisfaction-predictor.streamlit.app/)

The application estimates the probability of a positive customer review using order characteristics, delivery performance, payment information, and customer location.

Users can adjust 11 input features and generate predictions through an interactive interface.

| Model Detail | Result |
|---|---|
| Model | HistGradientBoostingClassifier |
| Test ROC-AUC | 0.706 |
| Test Accuracy | 82.3% |
| Test F1 Score | 0.897 |
| Framework | Streamlit |
| Deployment | Streamlit Community Cloud |

The application loads a saved scikit-learn pipeline containing preprocessing and the trained classification model, allowing predictions without retraining.

**Prediction scope:** The model uses actual delivery information, so predictions apply to post-delivery customer satisfaction.

[View Application Source Code](streamlit_app/)

## Capstone Report

The capstone includes two reports in one document written for different audiences.

- **Technical Report** — Documents data preparation, feature engineering, model development, evaluation, and analytical results.
- **Non-Technical Report** — Summarizes business findings, practical implications, limitations, and recommendations for retail and logistics managers.

[View Full Capstone Report (PDF)](capstone_report/Final_Integrated_CapstoneProject.pdf)

The Technical Report begins on page 1 and the Non-Technical Report begins on page 30.

## Technology Stack

| Area | Technologies |
|---|---|
| Data Science | Python, pandas, NumPy, scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Cloud Storage | Azure Blob Storage |
| Data Engineering | Azure Data Factory, Parquet |
| SQL Analytics | Azure Synapse Serverless SQL |
| Business Intelligence | Power BI, DAX, Power Query |
| Deployment | Streamlit, joblib, Streamlit Community Cloud |
| Development | Jupyter Notebooks, Git, GitHub, VS Code |

## Datasets

The project examines four datasets representing different stages of the retail lifecycle.

| Dataset | Business Problem | Prediction Target |
|---|---|---|
| Amazon Reviews 2023 | Product popularity | Popular vs. less popular products |
| Instacart Market Basket Analysis | Repeat purchasing | Reordered vs. non-reordered products |
| US E-Commerce 2020 | Order profitability | Profitable vs. unprofitable transactions |
| Olist E-Commerce | Customer satisfaction | Positive vs. non-positive reviews |

## Machine Learning Results

Multiple supervised and unsupervised learning algorithms were evaluated across the four datasets.

### Selected Model Performance

| Dataset | Business Problem | Model | Performance |
|---|---|---|---|
| Amazon | Product Popularity | Random Forest | ROC-AUC: **0.694** |
| Amazon | Rating Count Regression | Gradient Boosting | R²: **0.227** |
| Instacart | Product Reordering | Random Forest | ROC-AUC: **0.631** |
| US E-Commerce | Profitability Classification | Logistic Regression | ROC-AUC: **0.943** |
| US E-Commerce | Profit Regression | Random Forest | R²: **0.730** |
| Olist | Customer Satisfaction | HistGradientBoosting | ROC-AUC: **0.706** |

### Modeling Methods

- Logistic Regression
- Linear Regression
- K-Nearest Neighbors
- Support Vector Machines
- Decision Trees
- Random Forests
- Gradient Boosting
- K-Means Clustering
- Hierarchical Agglomerative Clustering
- DBSCAN

### Amazon — Product Popularity

The Amazon analysis examined whether product characteristics could explain and predict popularity.

- Average product rating was the dominant Random Forest feature, accounting for approximately **88% of feature importance**.
- Gradient Boosting achieved **R² = 0.227** for rating-count regression, compared with **R² = 0.114** for Linear Regression.
- Clustering identified groups of products based on rating, price, and customer engagement characteristics.

The results suggest that customer ratings provide useful information for identifying popular products. Additional demand indicators could improve prediction.

### Instacart — Repeat Purchasing

The Instacart analysis examined whether product and order characteristics could predict reordering behavior.

- Random Forest achieved approximately **0.631 ROC-AUC**.
- Reorder rates increased among customers with more extensive purchase histories.
- Products added earlier in shopping carts were more frequently reordered.

Additional customer-level behavioral features could improve the model's ability to predict repeat purchases.

### US E-Commerce — Profitability

The US E-Commerce analysis examined order profitability and geographic purchasing patterns.

- Logistic Regression achieved approximately **0.943 ROC-AUC** for profitability classification.
- Approximately **81% of observations were profitable**, providing context for interpreting classification performance.
- Random Forest achieved approximately **R² = 0.730** for profit regression, compared with **R² = 0.220** for Linear Regression.
- Regional and category-level analysis revealed substantial differences in total profitability.

The regression results suggest that nonlinear relationships are useful for modeling profit.

### Olist — Customer Satisfaction

The Olist analysis examined whether order, delivery, payment, product, and geographic characteristics could predict positive customer reviews.

- HistGradientBoosting achieved approximately **0.706 ROC-AUC**.
- Delivery time and number of items were among the informative predictive features.
- On-time deliveries were strongly associated with positive customer reviews.
- Larger orders generally exhibited lower positive-review rates.

The trained model was deployed through the [live Streamlit application](https://olist-satisfaction-predictor.streamlit.app/).

## Project Architecture

### Azure Analytics Pipeline

**Retail Datasets → Azure Blob Storage → Azure Data Factory → Parquet → Synapse SQL → Power BI**

Azure Data Factory processes and standardizes source files for SQL analysis and Power BI reporting.

### Machine Learning Workflow

**Python → EDA → Feature Engineering → Model Training → Evaluation → Saved Pipeline → Streamlit**

The trained scikit-learn pipeline is deployed through Streamlit for interactive customer satisfaction predictions.
Power BI supports descriptive business analytics, while the Streamlit application provides interactive customer satisfaction predictions.

## Power BI Dashboards

Two interactive dashboard pages were developed using curated Azure Synapse SQL views.

### 1. Product Performance & Profitability

Analyzes US E-Commerce profitability and Amazon product performance.

![Product Performance Dashboard](powerbi/images/main_product_performance_dashboard.png)

**Key Insights**

- The **West** generated the highest US E-Commerce total profit at approximately **$43.8K**.
- **Technology** was the most profitable product category at approximately **$50.7K**.
- Higher Amazon product ratings were generally associated with greater product popularity.
- **Amazon Devices** had the highest average rating count among the leading product categories.

### 2. Customer Behavior & Retention

Analyzes Olist customer satisfaction and Instacart repeat purchasing behavior.

![Customer Behavior Dashboard](powerbi/images/customer_behavior_dashboard.png)

**Key Insights**

- On-time or early Olist deliveries had an **80.6% positive-review rate**, compared with **34.6% for late deliveries**.
- Positive-review rates generally declined as order size increased.
- Instacart reorder rates increased from approximately **31.6% for customer orders 1–5** to **78.9% for orders 21+**.
- Products added earlier in the shopping cart had higher reorder rates.
- Dairy & Eggs, Beverages, and Produce were among the departments with the highest reorder rates.

### Dashboard Features

- Interactive slicers for region, product category, and customer state
- KPI cards for profitability, ratings, satisfaction, and reordering
- DAX measures and calculated columns
- Cross-filtering and interactive visualizations
- Power BI Import mode using curated Azure Synapse SQL views

[View Power BI Documentation](powerbi/README.md)

## Azure Data Engineering

The cloud data engineering workflow ingests and standardizes retail data for downstream SQL analysis and business intelligence.

### Data Ingestion

- Preserved original source files in Azure Blob Storage.
- Used Azure Data Factory to orchestrate ingestion and conversion.
- Implemented parameterized datasets and ForEach activities for reusable multi-file processing.
- Converted Olist and Instacart CSV files into Parquet.
- Converted US E-Commerce CSV data into Parquet with standardized column names.
- Retained Amazon source files in their existing Parquet format.
- Used Managed Identity and role-based access control for Azure resource access.

### Pipeline Features

- Raw and processed storage layers
- Parameterized source and sink datasets
- Dynamic content and reusable pipeline activities
- CSV-to-Parquet conversion
- Schema standardization
- Managed Identity authentication
- Pipeline validation and debugging

[View Azure Pipeline Documentation](azure/README.md)

## Synapse SQL Analytics Layer

Azure Synapse Serverless SQL provides the analytical layer between cloud storage and Power BI.

### SQL Workflow

- Query external Parquet files using `OPENROWSET`.
- Standardize data types using `CAST` and `TRY_CAST`.
- Join relational datasets across Olist and Instacart.
- Aggregate records to the appropriate analytical level.
- Create reusable curated views.
- Execute business queries for profitability, popularity, satisfaction, and reordering.

### Curated Views

| View | Analytical Grain | Primary Purpose |
|---|---|---|
| `vw_curated_amazon` | Product | Product popularity and ratings |
| `vw_curated_instacart` | Product within an order | Repeat purchasing behavior |
| `vw_curated_olist` | Order | Customer satisfaction and delivery |
| `vw_curated_us_ecommerce` | Transaction record | Profitability and sales |

These views provide standardized data for Power BI reporting.

[View SQL Scripts](sql/)

## Key Business Findings

- **Product popularity** — Amazon product ratings were informative for identifying popular products.
- **Repeat purchasing** — Instacart reorder rates increased substantially with customer order history.
- **Profitability** — US E-Commerce profitability varied by product category and geographic region.
- **Customer satisfaction** — Olist orders delivered on time had substantially higher positive-review rates.

### Business Recommendations

- **Merchandising** — Prioritize highly rated products with demonstrated demand and test promotions before expanding inventory.
- **Inventory planning** — Maintain appropriate stock levels for frequently reordered products, particularly in departments with strong repeat purchasing.
- **Pricing** — Review the profitability of heavily discounted transactions and establish category-specific discount guidelines.
- **Fulfillment** — Monitor delivery performance and investigate sellers, carriers, or regions with frequent delays.

## Limitations & Future Improvements

- **Improve predictive performance** — Incorporate additional customer-level and historical behavioral features, particularly for Instacart and Olist.
- **Expand dataset coverage** — Use larger, more representative samples where feasible.
- **Evaluate model reliability** — Assess probability calibration, class imbalance, and performance across customer segments.
- **Automate data workflows** — Extend Azure pipelines with scheduled ingestion, data quality checks, and automated dashboard refreshes.
- **Monitor deployed models** — Add prediction logging, data drift monitoring, and periodic model evaluation.

## Run the Prediction App Locally

### 1. Clone the Repository

Clone this repository using its GitHub URL and open the project directory in your terminal.

### 2. Install Dependencies

From the repository root, run

```bash
python -m pip install -r streamlit_app/requirements.txt
```

### 3. Launch Streamlit

```bash
python -m streamlit run streamlit_app/app.py
```

The application should open in your browser.

The saved model pipeline is included in the application directory.

## Repository Structure

```text
retail-analytics-capstone/
├── amazon/
├── instacart/
├── us_ecommerce/
├── olist/
├── capstone_report/
│   ├── README.md
│   └── capstone_report.pdf
├── azure/
│   └── README.md
├── sql/
│   ├── 01_setup.sql
│   ├── 02_1_us_ecommerce_views.sql
│   ├── 02_2_us_ecommerce_business_queries.sql
│   ├── 03_1_olist_views_joins.sql
│   ├── 03_2_olist_feature_engineering.sql
│   ├── 03_3_olist_business_queries.sql
│   ├── 04_1_instacart_views_joins.sql
│   ├── 04_2_instacart_business_queries.sql
│   ├── 05_1_amazon_views_joins.sql
│   └── 05_2_amazon_business_queries.sql
├── powerbi/
│   ├── README.md
│   └── images/
│       ├── main_product_performance_dashboard.png
│       └── customer_behavior_dashboard.png
├── streamlit_app/
│   ├── app.py
│   ├── olist_satisfaction_model.joblib
│   ├── requirements.txt
│   └── images/
│       └── olist_prediction_app.png
├── .gitignore
└── README.md
```

## Author

**Eric Zhang, M.S., DPT, CSCS**

Master of Science in Data Science — Boston University  
Doctor of Physical Therapy — Boston University
