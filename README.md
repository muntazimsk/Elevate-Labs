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
