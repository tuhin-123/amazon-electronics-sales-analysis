📊 Analyzing Amazon Electronics Sales Data with Python
This project performs an in-depth analysis of Amazon electronics sales data to uncover patterns in customer behavior, product performance, and sales trends. Built using Python, it showcases a complete data science workflow from data acquisition and preprocessing to visualization and business recommendations.

🚀 Objectives

📥 Import and clean the dataset
📊 Perform exploratory data analysis (EDA)
📌 Identify top products, peak seasons, and customer trends
📈 Create compelling visualizations
📋 Provide data-driven business insights


📁 Dataset

Source: electronics.csv (included in data/)
Contents: Transaction data including product details, prices, ratings, reviews, and customer info


🛠️ Tools & Technologies

Python 3.x
Pandas, NumPy
Matplotlib, Seaborn
Jupyter Notebooks


📘 Methodology
1️⃣ Import Libraries & Load Data

Read dataset into Pandas DataFrame

2️⃣ Clean & Preprocess Data

Handle missing values
Fix data types
Feature engineering (e.g., sales = price × quantity)

3️⃣ Exploratory Data Analysis (EDA)

Sales by category, time, and product
Customer behavior
Ratings & reviews analysis

4️⃣ Data Visualization

Bar charts, line plots, histograms, heatmaps

5️⃣ Insights & Recommendations

Key trends and findings
Business suggestions


📌 Key Insights

Top Products: Identified best-selling electronics and revenue drivers.
Customer Behavior: Found peak sales periods and trending preferences.
Product Performance: Highlighted high-rated, frequently reviewed products.


📢 Business Recommendations

📦 Optimize inventory around peak sales months
💬 Promote high-rated products with positive reviews
🎯 Target marketing by product category and customer type


📜 How to Run
*** Dawnload electronic.csv file from
https://www.kaggle.com/datasets/edusanketdk/electronics
1️⃣ Clone the repository
bashgit clone https://github.com/tuhin-123/amazon-electronics-sales-analysis.git
cd amazon-electronics-sales-analysis
2️⃣ Install dependencies
bashpip install -r requirements.txt
3️⃣ Open Jupyter Notebook
bash jupyter notebook
4️⃣ Run the notebooks in order:

01_data_cleaning.ipynb
02_eda_visualizations.ipynb
03_insights_summary.ipynb


📂 Project Structure
amazon-electronics-sales-analysis/
│
├── data/
│   └── electronics.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_eda_visualizations.ipynb
│   └── 03_insights_summary.ipynb
├── requirements.txt
└── README.md

✍️ Author
Tuhin Mondal — Data Analyst / Python Developer
