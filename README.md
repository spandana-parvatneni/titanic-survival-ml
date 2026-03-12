# Titanic Survival Prediction (Machine Learning)

This project builds machine learning models to predict whether a passenger survived the Titanic disaster based on passenger information such as age, gender, class, and ticket fare.

The goal of the project was mainly to understand the **basic machine learning workflow** — loading data, cleaning it, creating useful features, training models, and comparing their performance.

---

## Dataset

Dataset used: Titanic Dataset from Kaggle.

The dataset contains passenger information including:

* `Pclass` – passenger class
* `Age` – passenger age
* `Fare` – ticket price
* `Sex` – gender
* `SibSp` – number of siblings/spouses aboard
* `Parch` – number of parents/children aboard
* `Survived` – target variable (0 = did not survive, 1 = survived)

---

## Workflow

The following steps were performed in the notebook:

1. **Data loading** using pandas
2. **Exploring the dataset** (shape, info, summary statistics)
3. **Handling missing values** in the Age column
4. **Dropping the Cabin column** due to excessive missing values
5. **Feature engineering**

   * encoding the `Sex` column
   * creating a `Family_Size` feature
6. **Training classification models**
7. **Comparing model accuracy**

---

## Models Used

Two models from scikit-learn were trained:

* Decision Tree Classifier
* Random Forest Classifier

Both models were trained using an **80/20 train-test split**.

---

## Results

Accuracy comparison:

Decision Tree Accuracy: **79.88%**
Random Forest Accuracy: **80.44%**

Random Forest performed slightly better than the Decision Tree on the test dataset.

---

## Tools Used

* Python
* pandas
* scikit-learn
* matplotlib

---

## What I Learned

This project helped me understand:

* basic data preprocessing
* feature engineering
* training classification models
* comparing model performance
* visualizing decision trees

---

## Project Structure

titanic-survival-ml
│
├── titanic.ipynb   → notebook containing the analysis and models
├── train.csv       → dataset used for training
└── README.md       → project overview

---

## How to Run

1. Clone the repository
2. Open the notebook `titanic.ipynb`
3. Make sure `train.csv` is in the same folder
4. Run the cells in order

The notebook will load the dataset, preprocess the data, train the models, compare them and display the results.
