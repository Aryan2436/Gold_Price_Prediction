# ✨ Gold Price Prediction & Forecasting

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Linear%20Regression-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Library-Scikit--Learn-green?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

<p align="center">
  <b>A Machine Learning project to analyze historical gold prices and predict gold price trends using Simple Linear Regression.</b>
</p>

---

## 📌 About The Project

Gold Price Prediction is a Machine Learning project developed using Python. The main objective of this project is to analyze historical gold price data from **2010 to 2026** and build a predictive model using Simple Linear Regression.

The project explores historical price trends, performs data cleaning and visualization, trains a regression model, and evaluates its performance using different regression metrics.

This project demonstrates how Machine Learning can be applied to historical financial data for trend analysis and basic forecasting.

## 🎯 Project Objectives

- Analyze historical gold price data.
- Understand yearly gold price trends.
- Perform data cleaning and preprocessing.
- Visualize gold price movements.
- Build a Simple Linear Regression model.
- Predict gold prices based on the year.
- Evaluate model performance using regression metrics.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine Learning model and evaluation |
| Jupyter Notebook / Google Colab | Development environment |
| Excel | Dataset storage |

## 📂 Project Structure

```text
Gold_Price_Prediction/
│
├── Gold_Price.ipynb
│   └── Complete Machine Learning implementation
│
├── Gold_Price_Data_2010_2026.xlsx
│   └── Historical gold price dataset
│
└── README.md
    └── Project documentation
```

## 📊 Dataset Information

The project uses an Excel dataset containing historical yearly gold prices.

**Dataset Details:**

- Time Period: 2010–2026
- Total Records: 17
- File Format: `.xlsx`

**Dataset Columns:**

| Column | Description |
|---|---|
| Year | Historical year |
| Gold Price | Gold price for the corresponding year |

## ⚙️ Project Workflow

The project follows these steps:

1. **Import Libraries** – Import the required Python libraries.
2. **Load Dataset** – Read the Excel dataset using Pandas.
3. **Data Exploration** – Understand the dataset using statistical summaries.
4. **Data Cleaning** – Check missing values and duplicate records.
5. **Data Preprocessing** – Clean column names and arrange records chronologically.
6. **Data Visualization** – Explore historical gold price trends.
7. **Feature Selection** – Use Year as the independent variable and Gold Price as the target.
8. **Train-Test Split** – Use historical data from 2010–2022 for training and 2023–2026 for testing.
9. **Model Training** – Train a Simple Linear Regression model.
10. **Model Evaluation** – Evaluate predictions using MAE, RMSE and R².
11. **Prediction Visualization** – Compare actual prices and predicted trends.

## 🤖 Machine Learning Algorithm

### Simple Linear Regression

This project uses Simple Linear Regression to identify the relationship between the year and gold price.

The mathematical equation is:

```text
Y = mX + C
```

Where:

- Y = Predicted Gold Price
- X = Year
- m = Slope (Coefficient)
- C = Intercept

The model learns the relationship from historical data and uses it to estimate gold prices.

## 📈 Model Evaluation

The model performance is evaluated using the following metrics:

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

These metrics help measure the difference between actual and predicted gold prices.

## 🚀 Getting Started

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/Aryan2436/Gold_Price_Prediction.git
```

### 2. Navigate to the Project Folder

```bash
cd Gold_Price_Prediction
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn openpyxl jupyter
```

### 4. Run the Notebook

```bash
jupyter notebook Gold_Price.ipynb
```

Alternatively, open the notebook directly using Google Colab.

## ▶️ Open in Google Colab

<p align="center">
  <a href="https://colab.research.google.com/github/Aryan2436/Gold_Price_Prediction/blob/main/Gold_Price.ipynb">
    <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open In Google Colab"/>
  </a>
</p>

## ⚠️ Limitations

- The dataset contains only 17 yearly observations.
- The model uses only the year as its input feature.
- Simple Linear Regression cannot capture all complex gold market movements.
- Gold prices are influenced by several factors, including inflation, currency exchange rates, interest rates and global economic conditions.
- Predictions should be treated as experimental estimates, not guaranteed future prices.

## 🔮 Future Improvements

- Use a larger and more detailed dataset.
- Include additional economic indicators.
- Experiment with Random Forest and other regression algorithms.
- Explore time-series forecasting techniques.
- Develop an interactive web application for predictions.
- Improve model accuracy through feature engineering and validation.

## 👨‍💻 Author

**Aryan Chandrakar**

- GitHub: [@Aryan2436](https://github.com/Aryan2436)
- Project: [Gold Price Prediction](https://github.com/Aryan2436/Gold_Price_Prediction)

## ⭐ Support

If you find this project useful, consider giving the repository a star ⭐ on GitHub.

---

<p align="center">
  <b>Developed with ❤️ using Python and Machine Learning.</b>
</p>
