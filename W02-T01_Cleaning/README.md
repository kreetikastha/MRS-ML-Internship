# W02-T01: Data Cleaning

## Objective

In this task, I worked with the Titanic dataset to clean the data and make it ready for further analysis and machine learning.

I checked for missing values, duplicate records, and outliers. I also converted categorical values into numbers and removed columns that were not needed.

## 1. Missing Values Analysis

After checking the dataset, I found missing values in three columns: Age, Cabin, and Embarked.

- **Age:** Some passengers did not have their age recorded.
- **Cabin:** Most of the cabin details were missing.
- **Embarked:** Only two passengers had missing boarding information.

I decided to fill the missing Age values using the median because it is less affected by extreme values. I removed the Cabin column because most of its values were missing. For Embarked, I used the mode because only two values were missing.

## 2. Duplicate Records

I checked the dataset to see if any rows were repeated. Duplicate records can affect data analysis, so I removed them if they were present.

The number of duplicate rows found and removed is shown in the notebook output.

## 3. Outlier Detection

I used box plots and the IQR method to check for unusual values in the Age and Fare columns.

Some passengers had higher ticket fares or ages that were far from the usual range.

I decided to keep these values because they could be genuine passenger details. For example, a high fare might belong to a first-class passenger. Removing these values could result in losing useful information.

## 4. Encoding Categorical Values

The Sex and Embarked columns contained text values, so I converted them into numbers.

**Sex:**
- Male = 0
- Female = 1

**Embarked:**
- Cherbourg (C) = 0
- Queenstown (Q) = 1
- Southampton (S) = 2

This makes the data easier for machine learning algorithms to process.

## 5. Removing Unnecessary Columns

I removed PassengerId, Name, and Ticket because they were not needed for this basic version of the dataset.

I had already removed Cabin because it contained too many missing values.

I kept the Survived column because it will be useful as the target variable for future machine learning tasks.

## 6. Before and After Comparison

I checked the dataset information before and after cleaning using `df.info()`.

This helped me compare the number of rows, columns, and data types and see how the cleaning process changed the dataset.

## 7. Final Output

After completing the cleaning process, I saved the cleaned dataset as `titanic_clean.csv`.

## Conclusion

After completing this task, the dataset became more organized and easier to work with.

I handled the missing values, checked for duplicate rows, detected outliers, converted text values into numbers, and removed unnecessary columns.

This task helped me understand that data cleaning is an important step before building a machine learning model because the quality of the data can affect the results.