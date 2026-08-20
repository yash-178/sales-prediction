# Sales Prediction & Forecasting 📈

A machine learning project that analyzes retail sales data and predicts future sales using Linear Regression.

## 🎯 Objective

Analyze historical retail sales, identify sales trends and patterns, and build a baseline model to forecast future sales.

## 📁 Project Structure

sales-prediction/
├── data/
│   └── superstore.csv
├── notebooks/
│   └── Sales_Prediction_Project.ipynb
├── report/
│   └── Sales_Prediction_Report.docx
└── README.md

📊 Dataset

The project uses the Sample Superstore retail sales dataset containing information about orders, customers, products, sales, discounts, and profits.

After cleaning, 9,994 records were used for analysis.

🔄 Workflow
Data loading and inspection
Data cleaning
Exploratory Data Analysis
Monthly sales aggregation
Feature engineering
Time-based train-test split
Linear Regression modeling
Model evaluation
Future sales forecasting
🤖 Machine Learning Model

Linear Regression was used as the baseline prediction model.

The model uses time-related features including:

Time Index
Month
Year

A chronological 80/20 train-test split was used to ensure that future data was not used to train the model.

📈 Model Results
MAE: $11,599.75
RMSE: $17,017.19
Forecast

The model generated a 3-month sales forecast:

Month	Predicted Sales
January 2019	$33,378.79
February 2019	$38,234.97
March 2019	$43,091.15
🔍 Key Insights
November 2018 recorded the highest monthly sales: $118,447.82
February 2015 recorded the lowest monthly sales: $4,519.89
The analysis shows an overall upward sales trend with monthly variation.
🛠️ Technologies

Python • Pandas • NumPy • Matplotlib • Seaborn • Scikit-learn • Jupyter Notebook

📚 Concepts Practiced
Data cleaning
Exploratory Data Analysis
Time-series aggregation
Feature engineering
Linear Regression
Time-based train-test splitting
Model evaluation
Sales forecasting
Data visualization
👨‍💻 Author

Yash Chaturvedi
MCA Graduate | Aspiring Data Analyst / Data Scientist
