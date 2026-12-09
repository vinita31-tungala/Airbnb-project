# 🏠 NYC Airbnb Market Analytics & Intelligent Price Prediction System

An end-to-end Data Analytics and Machine Learning project that explores the New York City Airbnb rental market and predicts estimated nightly rental prices using property characteristics.

## 📌 Project Overview

Airbnb rental prices vary depending on several factors, including location, neighbourhood, room type, minimum nights and property availability.

The objective of this project is to analyze historical Airbnb listing data, identify important pricing patterns and develop a machine learning model that estimates the nightly rental price of a property.

This project was developed as part of the **AI/ML Talent Test conducted by Codegnan**.

## 🎯 Project Objectives

- Analyze Airbnb market trends across New York City.
- Explore price variations across boroughs and neighbourhoods.
- Understand the relationship between property characteristics and rental prices.
- Perform data cleaning and preprocessing.
- Apply feature engineering techniques.
- Build and compare machine learning regression models.
- Predict estimated nightly rental prices.
- Visualize analytical findings and model performance.

## 📊 Dataset

**Dataset:** New York City Airbnb Open Data (2019)

**Source:** [Kaggle – New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)

| Dataset Information | Details |
|---|---|
| Original records | 48,895 |
| Number of columns | 16 |
| Format | CSV |
| Target variable | Price |
| Location | New York City, USA |
| Data period | 2019 |

### Important Features

| Feature | Description |
|---|---|
| neighbourhood_group | NYC borough |
| neighbourhood | Property neighbourhood |
| room_type | Type of accommodation |
| latitude | Property latitude |
| longitude | Property longitude |
| price | Nightly rental price in USD |
| minimum_nights | Minimum booking duration |
| number_of_reviews | Total number of reviews |
| availability_365 | Availability throughout the year |
| calculated_host_listings_count | Number of listings managed by the host |

## 🛠️ Technologies & Libraries

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| Pandas | Data manipulation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |
| Scikit-learn | Machine learning and preprocessing |
| Joblib | Model serialization |

## 🔄 Project Workflow

### 1. Data Collection and Understanding
- Loaded the Airbnb dataset using Pandas.
- Examined dataset dimensions and structure.
- Checked data types and statistical summaries.
- Identified missing values, duplicate records and unique values.

### 2. Exploratory Data Analysis (EDA)

Performed detailed analysis to understand Airbnb market patterns.

Key analyses included:

- Price distribution analysis.
- Borough-wise listing distribution.
- Room-type comparison.
- Neighbourhood-wise price analysis.
- Minimum-night distribution.
- Property availability analysis.
- Review activity analysis.
- Host behaviour analysis.
- Price comparison across host categories.
- Correlation analysis using Pearson and Spearman methods.
- Geographical distribution of listings using Plotly.

### 3. Data Cleaning

Applied the following cleaning operations:

- Removed duplicate records.
- Removed records with missing target prices.
- Eliminated zero and negative prices.
- Filtered invalid geographical coordinates.
- Removed records missing essential categorical features.

### 4. Feature Engineering

Created additional features to improve the information available to the machine learning models.

**Distance to Times Square**

Calculated the geographical distance between each Airbnb property and Times Square using the Haversine formula.

**Log Minimum Nights**

Applied `np.log1p()` to the minimum-night variable to reduce skewness.

### 5. Feature Selection

Selected 10 input features:

- Neighbourhood group
- Neighbourhood
- Room type
- Latitude
- Longitude
- Minimum nights
- Log minimum nights
- Calculated host listings count
- Availability 365
- Distance to Times Square

The target variable was `price`.

### 6. Data Preprocessing

Used Scikit-learn preprocessing techniques:

- Median imputation for numerical features.
- Most-frequent imputation for categorical features.
- OneHotEncoder for categorical variables.
- ColumnTransformer to combine preprocessing operations.
- Pipeline to integrate preprocessing and model training.

### 7. Train-Test Splitting

Used `GroupShuffleSplit` with an approximately 80:20 train-test split.

The grouping was based on `host_id` to prevent listings belonging to the same host from appearing in both training and testing datasets.

This helps reduce host-level data leakage.

### 8. Machine Learning Model Development

Developed and compared two regression algorithms.

**Random Forest Regressor**
- Builds multiple decision trees.
- Combines predictions from individual trees.
- Captures nonlinear relationships.

**Extra Trees Regressor**
- Builds multiple randomized decision trees.
- Introduces additional randomness during tree construction.
- Combines predictions to produce the final estimate.

Applied logarithmic transformation to the target price during model training and converted predictions back to the original price scale.

### 9. Model Evaluation

Evaluated the models using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

### 10. Price Prediction

Developed a reusable function named `predict_airbnb_price()`.

The function accepts:

- Borough
- Neighbourhood
- Room type
- Latitude and longitude
- Minimum nights
- Host listing count
- Availability

It calculates the required engineered features and uses the trained model to estimate the nightly rental price.

### 11. Model Saving

Saved the trained model using Joblib and exported the analytical results into CSV, TXT and PNG files.

## 📈 Model Performance

The following are the evaluation results obtained from the completed experiments.

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Random Forest | 60.24 | 207.23 | 0.128 |
| Extra Trees | 59.93 | 207.23 | 0.128 |

**Selected Model:** Extra Trees Regressor

Extra Trees achieved a slightly lower MAE than Random Forest and was selected as the final model.

**Note:** The R² score indicates limited predictive performance. Further feature engineering, model tuning and additional data are needed to improve prediction quality.


## ⚙️ How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/NYC-Airbnb-Market-Analytics.git
```

### Step 2: Navigate to the project directory

```bash
cd NYC-Airbnb-Market-Analytics
```

### Step 3: Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn joblib
```

### Step 4: Open the notebook

Upload or open `Airbnb.ipynb` in Google Colab or Jupyter Notebook.

### Step 5: Upload the dataset

Download the NYC Airbnb dataset from Kaggle and upload `AB_NYC_2019.csv` to your notebook environment.

### Step 6: Execute the notebook

Run the notebook cells sequentially to perform data analysis, preprocessing, model training, evaluation and price prediction.

## 🔮 Future Enhancements

- Experiment with CatBoost, XGBoost and LightGBM.
- Perform hyperparameter optimization.
- Implement cross-validation for more robust model evaluation.
- Improve prediction performance through additional feature engineering.
- Integrate SHAP for model explainability.
- Incorporate more recent Airbnb listing data.
- Develop an interactive price prediction interface.
- Expand geographical and market trend analysis.

## ⚠️ Limitations

- The dataset represents historical Airbnb listings from 2019.
- Predictions do not represent current market prices.
- Listing availability does not indicate actual occupancy.
- The dataset does not contain actual booking transactions or rental revenue.
- Current model performance is limited, as reflected by the R² score.

## 📚 Key Learnings

Through this project, I gained practical experience in:

- End-to-end data science workflows.
- Exploratory Data Analysis.
- Data cleaning and preprocessing.
- Feature engineering.
- Regression algorithms.
- Model evaluation and comparison.
- Interactive data visualization.
- Machine learning model serialization.
- Building reusable prediction functions.

## 🙌 Acknowledgement

I would like to thank **Codegnan** for conducting the AI/ML Talent Test and providing an opportunity to work on a practical machine learning challenge.

This experience helped me apply my Python, Data Analytics and Machine Learning knowledge to a real-world dataset and understand the complete machine learning development process.

## 👩‍💻 Author

**Vinita Tungala**

- LinkedIn: [Vinita Tungala](https://www.linkedin.com/in/vinita-tungala-80bbb726a/)
- GitHub: [vinita31-tungala](https://github.com/vinita31-tungala)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback.

**#Python #DataAnalytics #MachineLearning #Airbnb #DataScience #ScikitLearn #Codegnan**
