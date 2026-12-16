# Elevate-Labs
# AI & ML Internship - Elevate Labs

## Task 1: Data Cleaning & Preprocessing
**Dataset:** Titanic Dataset
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, scikit-learn

### Steps performed
1. Explored the dataset (shape, data types, null values)
2. Handled missing values (median for Age, mode for Embarked, dropped Cabin)
3. Encoded categorical features (label encoding for Sex, one-hot for Embarked)
4. Visualized outliers with boxplots and removed them using the IQR method
5. Standardized numerical features with StandardScaler

### Files
- `Task1_Data_Cleaning.ipynb` - main notebook
- `titanic_cleaned.csv` - cleaned dataset

## Task 2: Exploratory Data Analysis (EDA)
**Dataset:** Titanic Dataset
**Tools:** Pandas, Matplotlib, Seaborn, Plotly

### Steps performed
1. Generated summary statistics (mean, median, std, skewness)
2. Created histograms and boxplots for numeric features
3. Plotted a correlation matrix and pairplot to study feature relationships
4. Analysed survival patterns by sex, class, age and embarkation port
5. Drew feature-level inferences from the visuals

### Key findings
- Women had a much higher survival rate than men
- Survival dropped from 1st to 3rd class
- Fare is heavily right-skewed with high-value outliers
- (add your own findings from your plots)

### Files
- `Task2/Elevate-task 2.ipynb` - main notebook
## Task 3: Linear Regression
**Dataset:** House Price Prediction (Housing.csv)
**Tools:** Python, Pandas, Matplotlib, Scikit-learn

### Objective
Implement and understand simple and multiple linear regression to predict house prices.

### Steps performed
1. Loaded the dataset and checked data types, nulls and duplicates
2. Encoded categorical features (yes/no columns mapped to 1/0, one-hot encoding for `furnishingstatus`)
3. Split the data into 80% training and 20% test sets
4. Fitted a **simple** linear regression (`area` → `price`) and a **multiple** linear regression (all features → `price`) using `sklearn.linear_model.LinearRegression`
5. Evaluated both models with MAE, MSE, RMSE and R²
6. Plotted the regression line and actual vs predicted prices, and interpreted the coefficients

### Results
| Model | MAE | RMSE | R² |
|---|---|---|---|
| Simple (area) | [value] | [value] | [value] |
| Multiple (all features) | [value] | [value] | [value] |

### Key findings
- The multiple regression model explains more of the variation in price (R² = [value]) than the simple model (R² = [value]), so extra features improve predictions.
- Each extra unit of `area` increases the predicted price by about [coefficient], holding other features constant.
- [Feature with the largest positive coefficient, e.g. airconditioning] adds about [value] to the price compared to not having it.
- [Any feature with a negative or surprising coefficient, and a short reason why]

### Files
- `Task3/Task3_Linear_Regression.ipynb` - notebook with code, plots and interpretation
- `Task3/Housing.csv` - dataset

---

## Task 4: Classification with Logistic Regression
**Dataset:** Breast Cancer Wisconsin (Diagnostic)
**Tools:** Python, Pandas, Matplotlib, Scikit-learn

### Objective
Build a binary classifier that predicts whether a tumour is malignant or benign.

### Steps performed
1. Loaded the dataset, dropped the `id` column and encoded the target (Malignant = 1, Benign = 0)
2. Split the data into 80% training and 20% test sets (stratified) and standardized the features with `StandardScaler`, fitting on the training data only to avoid data leakage
3.
