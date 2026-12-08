# EXNO2DS
# AIM:
      To perform Exploratory Data Analysis on the given data set.
      
# EXPLANATION:
  The primary aim with exploratory analysis is to examine the data for distribution, outliers and anomalies to direct specific testing of your hypothesis.
  
# ALGORITHM:
STEP 1: Import the required packages to perform Data Cleansing,Removing Outliers and Exploratory Data Analysis.

STEP 2: Replace the null value using any one of the method from mode,median and mean based on the dataset available.

STEP 3: Use boxplot method to analyze the outliers of the given dataset.

STEP 4: Remove the outliers using Inter Quantile Range method.

STEP 5: Use Countplot method to analyze in a graphical method for categorical data.

STEP 6: Use displot method to represent the univariate distribution of data.

STEP 7: Use cross tabulation method to quantitatively analyze the relationship between multiple variables.

STEP 8: Use heatmap method of representation to show relationships between two variables, one plotted on each axis.

## CODING AND OUTPUT
```
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt

data = pd.read_csv(r"C:\Users\acer\Downloads\titanic_dataset.csv")

print(data.head())
print(data.info())
print(data.isnull().sum())

data['Age'] = data['Age'].fillna(data['Age'].median())
data['Embarked'] = data['Embarked'].fillna(data['Embarked'].mode()[0])
data['Cabin'] = data['Cabin'].fillna('Unknown')

print("Missing values handled.")

sns.boxplot(x=data['Fare'])
plt.title("Boxplot - Fare")
plt.xlabel("Fare")
plt.show()

def remove_outliers_iqr(df, column):
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR
    return df[(df[column] >= lower) & (df[column] <= upper)]

data = remove_outliers_iqr(data, 'Fare')
print("Outliers removed using IQR method.")

sns.countplot(x='Sex', data=data)
plt.title("Countplot - Gender Distribution")
plt.show()

sns.displot(data['Age'], kde=True)
plt.title("Displot - Age Distribution")
plt.xlabel("Age")
plt.ylabel("Frequency")
plt.show()

crosstab_result = pd.crosstab(data['Sex'], data['Survived'])
print("\nCross Tabulation Result:")
print(crosstab_result)

correlation_matrix = data.select_dtypes(include=np.number).drop(
    columns=['PassengerId'], errors='ignore'
).corr()

sns.heatmap(correlation_matrix, annot=True, cmap='coolwarm')
plt.title("Correlation Heatmap")
plt.show()
```
# OUTPUT
<img width="602" height="442" alt="image" src="https://github.com/user-attachments/assets/9507729a-5af3-4311-bd91-f7d845a0b696" />

<img width="495" height="370" alt="image" src="https://github.com/user-attachments/assets/daf832f1-f83e-41f5-9b49-2647a2fb242d" />

<img width="656" height="453" alt="image" src="https://github.com/user-attachments/assets/f00cac5b-92e9-4761-b8c7-1bc69dc27887" />

<img width="518" height="413" alt="image" src="https://github.com/user-attachments/assets/914f30eb-aab5-4b77-a679-cdd3e7225d76" />

# RESULT
This project analyzes the Titanic dataset using Python, Pandas, NumPy, Seaborn, and Matplotlib.
It performs data cleaning, handles missing values, identifies outliers, and visualizes survival patterns.
