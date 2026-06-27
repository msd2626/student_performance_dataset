Data Science with Generative AI
Part 1 — Dataset Selection
PROMPT:
I am working on the Student Performance dataset (student-mat.csv) from the UCI Machine Learning Repository.

The target variable is G3 (final grade).

Analyze the dataset and provide:

1. Number of rows and columns
2. List of all columns and their data types
3. Identification of the target variable
4. Whether the dataset is suitable for regression or classification and why
5. A 3-paragraph explanation of why this dataset is a good choice for predictive analytics
6. Python code for:
   - df.shape
   - df.head()
   - df.info()
   - df.describe(include='all')
7. Explain the expected output in simple language suitable for a college assignment report.
OUTPUT:
Dataset Information
Dataset Name: Student Performance Dataset (student-mat.csv)
Source: UCI Machine Learning Repository – Student Performance Dataset
Target Variable: G3 (Final Grade)
Number of Rows and Columns
The Student Performance dataset contains:
•	Rows: 395
•	Columns: 33
This dataset satisfies the assignment requirement of having more than 300 rows and at least 8 columns.
________________________________________
 
 ________________________________________

Part 2 — ETL Pipeline
PROMPT:
# Part 2 - ETL Pipeline

## Prompt Used

I have a dataset called Student Performance with 33 columns.

Write a Python ETL pipeline that:
1. Loads the raw CSV from a raw folder
2. Drops duplicate rows
3. Handles missing values
4. Converts data types where needed
5. Saves the clean data to a gold folder as clean_data.csv








OUTPUT:
 
 




Part 3 — Database Schema 
PROMPT:
I am working with the Student Performance dataset (student-mat.csv) from the UCI Machine Learning Repository.
The dataset contains 395 rows and 33 columns. The target variable is G3 (final grade).
Act as a senior database architect and data engineer.
Design a fully normalized relational database schema (3NF) for this dataset.
Requirements:
1.	Analyze all columns and group them into logical entities.
2.	Create between 4 and 6 tables (do not put everything into one table).
3.	Write complete CREATE TABLE SQL statements.
4.	Define appropriate data types for each attribute.
5.	Add PRIMARY KEY constraints for every table.
6.	Add FOREIGN KEY relationships between tables.
7.	Add at least 3 CHECK constraints for data validation.
8.	Add NOT NULL constraints where appropriate.
9.	Explain why each table was created.
10.	Provide an ERD description showing how the tables are related.
11.	Write Python code using SQLite that:
o	Creates the database
o	Creates all tables
o	Loads clean_data.csv
o	Inserts records into the tables
Finally provide:
•	Database design justification
•	Normalization explanation
•	Benefits of the schema
•	Assumptions made during schema design
Generate assignment-ready code, explanations, and interpretations.





OUTPUT:
 











Part 4 — Exploratory Data Analysis
PART 4A – DESCRIPTIVE STATISTICS

PROMPT :
I am working with the Student Performance dataset (student-mat.csv) from the UCI Machine Learning Repository.

The dataset contains 395 rows and 33 columns.

Target Variable: G3 (Final Grade)

Act as a senior data analyst.

Generate Python code to perform complete descriptive statistical analysis on this dataset.

Requirements:

1. Load clean_data.csv from the gold folder.
2. Display:

   * Dataset shape
   * Data types
   * Numerical summary statistics
   * Categorical summary statistics
3. Calculate:

   * Mean
   * Median
   * Standard Deviation
   * Minimum
   * Maximum
   * Variance
   * Quartiles
4. Generate value counts for all categorical columns.
5. Calculate:

   * Missing value count
   * Missing value percentage
6. Format outputs clearly for a university assignment report.
7. Provide interpretation of the results in plain English.
8. Write a detailed paragraph (minimum 5–8 sentences) explaining the key findings.

Generate assignment-ready Python code and interpretations.







OUTPUT:

 





  
       
PART 4B – UNIVARIATE ANALYSIS
PROMPT :
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
Act as a senior data analyst.
Generate Python code to perform complete univariate analysis.
Requirements:
For Numerical Variables:
1.	Generate histograms for all numerical columns.
2.	Generate boxplots for all numerical columns.
3.	Identify outliers using boxplots.
4.	Calculate skewness and describe distributions.
For Categorical Variables:
1.	Generate bar charts for all categorical columns.
2.	Display category frequencies.
3.	Display category percentages.
Important:
1.	Create at least:
o	4 histograms
o	3 boxplots
o	3 bar charts
2.	Use matplotlib and seaborn.
3.	Add chart titles and axis labels.
4.	Explain what each chart reveals about the data.
5.	Identify any skewed distributions or outliers.
6.	Write assignment-ready observations for every chart.
Generate Python code, chart explanations, and conclusions.





















OUTPUT:
 
 

 
 
 
 
         

PART 4C – BIVARIATE AND MULTIVARIATE ANALYSIS
PROMPT :
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
Act as a senior data scientist.
Perform complete bivariate and multivariate analysis.
Requirements:
1.	Generate a correlation heatmap for all numerical variables.
2.	Calculate correlation values with G3.
3.	Identify the top 3 strongest predictors of G3.
4.	Create scatter plots for:
o	G1 vs G3
o	G2 vs G3
o	Absences vs G3
5.	Create boxplots for:
o	Studytime vs G3
o	Failures vs G3
o	Sex vs G3
6.	Create a combined dashboard using plt.subplots(3,2).
7.	Explain each chart.
8.	Explain the relationship between every important feature and G3.
9.	Provide a detailed interpretation paragraph.
10.	State the three strongest predictors and justify why they are important.
Generate assignment-ready code, visualizations, interpretations, and conclusions.














OUTPUT:
 
 
 
 
PART 4D – HYPOTHESIS TESTING
PROMPT USED
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
Act as a senior data scientist and statistician.
Generate 5 meaningful and testable hypotheses about factors affecting G3.
Requirements:
For each hypothesis provide:
1.	Hypothesis Statement
2.	Null Hypothesis (H0)
3.	Alternative Hypothesis (H1)
4.	Python code to test the hypothesis
5.	Statistical evidence from the dataset
6.	Result interpretation
7.	Conclusion (Confirmed or Rejected)
Generate hypotheses involving:
•	Study Time
•	Failures
•	Absences
•	Higher Education Aspirations
•	Parental Education
Format exactly as:
HYPOTHESIS 1
Statement
Test Code
Result
Interpretation
Conclusion
Generate assignment-ready code, outputs, interpretations, and conclusions.
OUTPUT:
 
Part 5 — Predictive Model Development 
PART 5A – MODEL ARCHITECTURE SELECTION
PROMPT :
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
The target variable is continuous, so this is a regression problem.
Act as a senior machine learning engineer.
Compare the following regression models:
1.	Linear Regression
2.	Random Forest Regressor
3.	Gradient Boosting Regressor
Requirements:
1.	Load clean_data.csv from the gold folder.
2.	Perform appropriate preprocessing for categorical variables.
3.	Split the data into training and testing sets.
4.	Train all three models.
5.	Evaluate using:
o	R² Score
o	MAE
o	RMSE
o	5-Fold Cross Validation
6.	Generate a comparison table.
7.	Identify the best-performing model.
8.	Recommend which model should be selected for further analysis.
9.	Explain advantages and disadvantages of each model.
Generate assignment-ready Python code, evaluation tables, interpretations, and conclusions.
OUTPUT:
 
PART 5B – FEATURE IMPORTANCE ASSESSMENT
PROMPT:
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
Assume a Random Forest Regressor has already been trained.
Act as a senior machine learning engineer.
Requirements:
1.	Calculate feature importance scores for all variables.
2.	Rank all features by importance.
3.	Generate a horizontal bar chart showing the top 10 most important features.
4.	Identify features whose importance score is below 0.01.
5.	Recommend which features could potentially be removed.
6.	Explain the top 3 most important features.
7.	Explain why these features influence G3.
8.	Provide assignment-ready interpretations and conclusions.
Generate Python code, charts, tables, explanations, and conclusions.


OUTPUT:
 
 
PART 5C – ENSEMBLE MODEL CREATION
PROMPT USED
I am working with the Student Performance dataset (student-mat.csv).
Target Variable: G3 (Final Grade)
Act as a senior machine learning engineer.
Create a stacking ensemble model using:
Base Models:
1.	Linear Regression
2.	Random Forest Regressor
3.	Gradient Boosting Regressor
Meta Model:
1.	Ridge Regression
Requirements:
1.	Train each individual model.
2.	Train the stacking ensemble.
3.	Evaluate all models using:
o	R² Score
o	MAE
o	RMSE
4.	Create a formatted comparison table.
5.	Compare ensemble performance against individual models.
6.	Explain whether the ensemble improved prediction accuracy.
7.	Explain the advantages and disadvantages of stacking.
Generate assignment-ready Python code, performance tables, interpretations, and conclusions.
OUTPUT:
 
PART 5D – MODEL INTERPRETABILITY

PROMPT:

I am working with the Student Performance dataset (student-mat.csv).

Target Variable: G3 (Final Grade)

A Random Forest Regressor has already been trained.

Act as a senior machine learning engineer.

Requirements:

1. Install and import SHAP.
2. Generate a SHAP summary (beeswarm) plot.
3. Generate a SHAP force plot for one selected student.
4. Identify:
   - Features that increased the prediction.
   - Features that decreased the prediction.
5. Explain the prediction in plain English.
6. Identify the largest positive and negative SHAP contributors.
7. Provide assignment-ready interpretations and conclusions.

Generate Python code and explanations.











OUTPUT:
 
 
PART 5E – IMPROVED GENERALISATION

PROMPT :

I am working with the Student Performance dataset (student-mat.csv).

Target Variable: G3 (Final Grade)

A Random Forest Regressor has already been trained.

Act as a senior machine learning engineer.

Requirements:

1. Calculate:
   - Training R² Score
   - Testing R² Score
2. Calculate the overfitting gap.
3. Perform 5-Fold Cross Validation.
4. Report:
   - Mean Cross Validation Score
   - Standard Deviation
5. Perform GridSearchCV using:
   - n_estimators
   - max_depth
   - min_samples_split
6. Train the optimized model.
7. Compare:
   - Before Tuning
   - After Tuning
8. Create a comparison table.
9. Identify which model configuration generalises best.
10. Provide assignment-ready interpretations and conclusions.

Generate Python code, evaluation tables, explanations, and conclusions.

	


OUTPUT:
 










Part 6 — Create Prediction from the Final model

PROMPT:

I am working with the Student Performance dataset (student-mat.csv).

Target Variable: G3 (Final Grade)

A final tuned Random Forest Regressor has already been selected.

Act as a senior machine learning engineer.

Requirements:

1. Generate predictions on the test dataset.
2. Create a dataframe showing:
   - Actual G3
   - Predicted G3
   - Prediction Error
3. Display the first 20 predictions.
4. Save the results as predictions.csv.
5. Calculate:
   - R² Score
   - MAE
   - RMSE
6. Explain prediction quality.
7. Provide a final project summary covering:
   - Dataset
   - ETL
   - EDA
   - Modeling
   - Feature Importance
   - Final Model Performance
8. Write a final project conclusion.

Generate assignment-ready Python code, tables, interpretations, and conclusions.

OUTPUT:
 
