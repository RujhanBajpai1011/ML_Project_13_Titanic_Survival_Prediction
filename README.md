# 🚢 Titanic Survival Prediction

This project focuses on predicting the survival of passengers on the Titanic using a Logistic Regression model. It involves comprehensive data loading, cleaning, exploratory data analysis, and machine learning to determine the likelihood of survival based on various passenger attributes.

## **📊 Dataset**

The dataset used is train.csv, which contains information about passengers aboard the Titanic. Each row represents a passenger, and columns include:

* **PassengerId**: Unique ID for each passenger.
* **Survived**: Survival status (0 = No, 1 = Yes) - This is our target variable.
* **Pclass**: Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd).
* **Name**: Passenger's name.
* **Sex**: Passenger's gender (male/female).
* **Age**: Passenger's age.
* **SibSp**: Number of siblings/spouses aboard the Titanic.
* **Parch**: Number of parents/children aboard the Titanic.
* **Ticket**: Ticket number.
* **Fare**: Passenger fare.
* **Cabin**: Cabin number.
* **Embarked**: Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton).

## **✨ Features**

* **Data Loading and Initial Exploration**: Loads the train.csv dataset into a pandas DataFrame, displaying the first few rows, checking its shape, and getting a summary of data types and non-null counts.

* **Missing Value Handling**:
  * **Cabin Column**: Dropped due to a large number of missing values.
  * **Age Column**: Missing values are imputed with the mean age of the column.
  * **Embarked Column**: Missing values are imputed with the mode (most frequent value) of the column.

* **Statistical Summary**: Provides descriptive statistics for numerical features, offering insights into their distribution.

* **Exploratory Data Analysis (EDA)**:
  * **Survival Count**: Displays the total number of survivors and non-survivors using value_counts() and a count plot.
  * **Gender Distribution**: Visualizes the distribution of male and female passengers.
  * **Survival by Gender**: Analyzes how survival rates differ between male and female passengers using a count plot.
  * **Survival by Passenger Class (Pclass)**: Investigates the relationship between passenger class and survival rate.

* **Categorical to Numerical Conversion**: Converts categorical features (Sex, Embarked) into numerical representations suitable for machine learning models using one-hot encoding.

* **Feature and Target Separation**: Splits the preprocessed dataset into features (X, excluding PassengerId, Name, Ticket) and the target variable (Y, Survived).

* **Data Splitting**: Divides the data into training and testing sets (80% training, 20% testing) to ensure robust model evaluation.

* **Logistic Regression Model Training**: Trains a Logistic Regression classifier on the processed training data.

* **Model Evaluation**: Calculates and prints the accuracy score of the trained model on both the training and unseen test datasets.

## **🛠️ Technologies Used**

* **Python**

* **pandas**: For efficient data loading, cleaning, and manipulation.

* **numpy**: For numerical operations, especially with arrays.

* **matplotlib.pyplot**: For creating static visualizations.

* **seaborn**: For producing attractive and informative statistical graphics (e.g., count plots).

* **scikit-learn**: For core machine learning functionalities, including:
  * train_test_split: To divide the dataset.
  * LogisticRegression: The core classification algorithm used.
  * accuracy_score: For evaluating model performance.

## **📦 Requirements**

To run this project, you will need the following Python libraries:

* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

## **🚀 Getting Started**

Follow these steps to get a copy of this project up and running on your local machine:

### **Installation**

1. **Clone the repository (if applicable):**

```
git clone <repository_url>
cd <repository_name>
```

2. **Install the required Python packages:**

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

### **Usage**

1. **Place the dataset**: Ensure the train.csv file (the Titanic dataset) is located in the same directory as the Jupyter notebook (Titanic_Survival_Prediction.ipynb).

2. **Run the Jupyter Notebook**: Open and execute all the cells in the Titanic_Survival_Prediction.ipynb notebook using a Jupyter environment (e.g., Jupyter Lab, Jupyter Notebook, Google Colab).

The notebook will:

* Load and clean the Titanic data.
* Perform exploratory data analysis with visualizations.
* Train the Logistic Regression model.
* Output the model's accuracy on training and test data.

## **📈 Results**

The notebook outputs the accuracy scores for the Logistic Regression model on both the training and test datasets. These scores indicate how well the model predicts passenger survival.

* **Accuracy on Training Data**: Approximately 0.8075 (80.75%)
* **Accuracy on Test Data**: Approximately 0.7877 (78.77%)

These results suggest that the Logistic Regression model performs reasonably well in predicting Titanic passenger survival and generalizes adequately to unseen data.

## **🧑‍💻 Contributing**

Contributions, issues, and feature requests are welcome! Feel free to fork the repository and submit pull requests.

1. Fork the repository.
2. Create your feature branch (git checkout -b feature/your-feature-name).
3. Make your changes.
4. Commit your changes (git commit -m 'Add new feature').
5. Push to the branch (git push origin feature/your-feature-name).
6. Open a Pull Request.

## **📄 License**

This project is open-source and available under the MIT License.
