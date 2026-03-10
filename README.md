# YouTube Video View Prediction using Machine Learning

## Author

**Abin Krishna**

---

## 📌 Project Description

This project predicts the **view count of YouTube videos** using machine learning.
The model analyzes video-related features such as **video duration, like count, and favorite count** to estimate how many views a video might receive.

The goal of this project is to demonstrate how **machine learning can be applied to analyze and predict video popularity** using simple dataset features.

---

## 📊 Dataset

Dataset used in this project:

**Tom & Jerry YouTube Dataset**

It contains information about YouTube videos including:

* Title
* Channel Name
* Published At
* Description
* Video Duration
* Default Thumbnail URL
* Tags
* View Count
* Like Count
* Favorite Count

Dataset Source: Kaggle

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Kaggle Notebook

---

## 🧠 Machine Learning Model

Model Used:

**Random Forest Regressor**

Why Random Forest?

* Works well with structured datasets
* Handles nonlinear relationships
* Produces reliable predictions

---

## 🔄 Project Workflow

1. Import required libraries
2. Load dataset
3. Preprocess data
4. Convert video duration into seconds
5. Select features and target variable
6. Split dataset into training and testing data
7. Train Random Forest model
8. Predict view counts
9. Evaluate model performance using R² score

---

## 📈 Model Evaluation

The model performance is evaluated using **R² Score (Coefficient of Determination)**.

R² Score measures how well the predicted values match the actual values.

Example output:

Model Accuracy (R² Score): **0.80**

---

## 📂 Project Structure

```
youtube-view-prediction/
│
├── notebook.ipynb        # Kaggle / Jupyter notebook
├── README.md             # Project documentation
└── dataset/              # Dataset (if included)
```

---

## 🚀 How to Run the Project

1. Open the project in **Kaggle Notebook or Jupyter Notebook**
2. Install required libraries

```bash
pip install pandas numpy scikit-learn
```

3. Run the notebook cells step by step
4. Train the model and view prediction results

---

## 📌 Future Improvements

* Use NLP on **video titles and descriptions**
* Add **more features for better prediction**
* Compare different machine learning models
* Deploy the model as a **web application**

---

## 📜 License

This project is for educational and research purposes.
