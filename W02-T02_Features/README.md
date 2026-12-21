# W02-T02 — Feature Engineering and Baseline Model

## Objective

The main goal of this task was to make the Titanic dataset more useful for machine learning by creating new features and training a simple prediction model.

## Work Completed

I continued working with the cleaned Titanic dataset from my previous task.

I created four additional features to get more useful information from the existing data:

- **family_size:** Calculates how many family members were travelling together.
- **is_alone:** Checks whether a passenger was travelling alone or with family.
- **fare_per_person:** Calculates how much fare each family member paid.
- **age_group:** Divides passengers into different age groups.

After creating these features, I split the dataset into 80% training data and 20% testing data.

I used StandardScaler to scale the numerical values and made sure it was fitted only on the training data.

Next, I trained two Logistic Regression models: one using the original features and another using the newly created features.

## Model Comparison

| Model | Accuracy |
|---|---:|
| Without New Features | Add your result |
| With New Features | Add your result |

## Observation

I compared the accuracy of both models to see whether adding new features made any difference.

This helped me understand that creating new features can provide extra information to a model, but it does not always guarantee better accuracy.

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Conclusion

In this task, I got practical experience with feature engineering and building my first baseline machine learning model.

I learned how to create new features, split and scale data, train a Logistic Regression model, and compare its performance.

Overall, this task helped me understand how the quality of features can affect machine learning predictions.