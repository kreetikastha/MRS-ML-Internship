# W01-T01. Set Up Your ML Workspace

## What I Wanted To Do

Get a machine learning space ready. Then take a look at the Titanic training data with Python and Pandas.

## What I Did

- Pulled the training CSV into a Pandas DataFrame.

- Looked at the size of the data with `shape`.

- Showed the five rows with `head()`.

- Used `info()` to see column names, -null counts, types and memory use.

- Ran `describe()` to get number summaries.

- Answered the three questions: how passengers, which columns have missing values and the average age and fare.

## What I Found

| Item | Result |
|---|---|
| Passenger records | 891 |
| Number of columns | 12 |
| Missing-value columns | `Age`, `Cabin`, `Embarked` |
| Mean age | 29.70 years |
| Mean fare | 32.20 dataset currency units |

## Three Things I Picked Up

1. How to bring a CSV file into a Pandas DataFrame with `pd.read_csv()`.

2. How to check a datasets size, first rows, types and gaps.

3. How to read number summaries like mean, deviation, quartiles, minimum and maximum.

## Where The Data Came From

[DataScienceDojo Titanic Training Dataset](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)

## How To Run It

1. W01-t01_setup.ipynb` in Google Colab, Kaggle Notebooks or Jupyter.

2. Run the cells from top to bottom.

3. The notebook grabs the CSV from the source, so you need internet when you run the loading cell.

## A Notes

This task is just a first look at the data. I found the missing values. I did not change them on purpose. Cleaning the data and training a model are not part of this job.