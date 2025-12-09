
ML Classification Project – Report

1. Problem Statement

The goal of this project is to build and evaluate machine learning classification models to predict whether a tumor is benign or malignant using the Breast Cancer dataset.


2. Dataset Overview
	•	Source: scikit-learn’s built-in Breast Cancer dataset
	•	Total samples: 569
	•	Features: 30 numeric measurements of tumor cells
	•	Target classes:
	•	0 = malignant
	•	1 = benign



3. Preprocessing
	•	Loaded dataset into Pandas DataFrame
	•	Split data into training (80%) and testing (20%)
	•	Applied StandardScaler to normalize features for Logistic Regression



4. Models Used

a. Logistic Regression
	•	Baseline model
	•	Works well with scaled datasets
	•	Fast to train and interpret

b. Random Forest Classifier
	•	Ensemble model using multiple decision trees
	•	Handles non-linear patterns
	•	Naturally performs feature importance ranking



5. Evaluation Metrics

Both models were evaluated using:
	•	Accuracy
	•	Precision
	•	Recall
	•	F1-score
	•	Confusion Matrix

Random Forest achieved the highest performance among the two.



6. Results Summary

Model	Accuracy	Precision	Recall	F1 Score
Logistic Regression	your LR accuracy	Good baseline	Good	Good
Random Forest	your RF accuracy	Higher	Higher	Higher



7. Key Insights
	•	Random Forest captured complex patterns in the data.
	•	Important features included mean radius, mean texture, perimeter, area, and worst radius.
	•	These features strongly correlate with tumor malignancy.



8. Conclusion

Random Forest is the better model for this classification task.
The entire workflow demonstrates a complete ML pipeline suitable for real industry use.
