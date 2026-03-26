# Fire-Prediction-Model
This model works to predict the occurence of forest fires in California which are a roaring menace during summer times.

🔥** Wildfire Prediction Model**
📌 Overview

This project focuses on building a machine learning model to predict the likelihood of wildfire events using environmental data. The aim is to support early detection and enable data driven decision making in environmental management.

🎯** Objectives**
Perform exploratory data analysis to understand wildfire patterns
Clean and preprocess the dataset for modeling
Address class imbalance in the target variable
Train a robust machine learning model
Evaluate model performance using appropriate metrics
Generate predictions for unseen data

**🧠 Approach**
1. Data Exploration
Inspected dataset structure and summary statistics
Visualized feature distributions and relationships
Analyzed class imbalance in wildfire occurrence
2. Data Preprocessing
Handled missing values
Dropped irrelevant features such as identifiers
Ensured consistency between training and test datasets
3. Handling Class Imbalance

Wildfire events are relatively rare. To address this, class weighting was applied to improve model sensitivity to minority cases.

**🤖 Model**
Algorithm Used
XGBoost Classifier
Why XGBoost?
Handles structured data effectively
Captures complex patterns
Performs well with imbalanced datasets

**🔁 Model Evaluation**
Used Stratified K Fold Cross Validation (5 folds)
Evaluation metric: ROC AUC Score
Ensured balanced performance across classes
**📊 Results**
The model demonstrated strong predictive performance
Effectively captured patterns associated with wildfire occurrence
Produced reliable probability based predictions

**📂 Project Structure**
├── wids_fire_model.ipynb   # Main notebook with analysis and model
├── data/                   # Dataset (if included)
├── submission.csv          # Final predictions
└── README.md               # Project documentation

**⚙️ Installation & Setu**p
Clone the repository:
git clone https://github.com/your-username/wildfire-prediction.git
Navigate into the project folder:
cd wildfire-prediction
Install dependencies:
pip install -r requirements.txt
Run the notebook:
jupyter notebook

**🚀 Usage**
Open the notebook wids_fire_model.ipynb
Run all cells to:
Perform analysis
Train the model
Generate predictions

**💡 Key Insights**
Class imbalance significantly impacts model performance
Feature relationships provide useful signals for prediction
Gradient boosting models perform well for this task
Proper preprocessing is critical for accurate results

**🔮 Future Improvements**
Hyperparameter tuning for improved performance
Feature engineering for temporal and environmental factors
Integration of external datasets such as weather data
Testing alternative models like LightGBM

**🤝 Acknowledgements**

This project was completed as part of a data science short course project at Moringa School.
