# 🌾 Crop-Wise: Machine Learning Crop Recommendation System

**Crop-Wise** is a machine learning-based agricultural decision-support project that recommends the most suitable crop to cultivate based on soil nutrient levels and local weather conditions.

---

## 📊 Dataset Overview
The dataset (`Crop_recommendation (3).csv`) contains soil and climate parameters across multiple crop varieties:
- **Soil Nutrients:** Nitrogen (`N`), Phosphorus (`P`), Potassium (`K`), and Soil `pH`
- **Weather Conditions:** `temperature` (°C), `humidity` (%), and `rainfall` (mm)
- **Target Variable:** `label` (Recommended crop name)

---

## 🤖 Machine Learning Models Evaluated
Five classification algorithms were trained using an 80/20 stratified train-test split and evaluated with 5-Fold Cross-Validation:
1. **Random Forest Classifier** (Best Performing Model)
2. **Gaussian Naive Bayes**
3. **K-Nearest Neighbors (KNN)**
4. **Decision Tree Classifier**
5. **Logistic Regression**

### Evaluation Metrics
- Test Accuracy & 5-Fold Cross-Validation Mean Score
- Precision, Recall, and F1-Score (Classification Report)
- Confusion Matrix Heatmap
- Macro ROC-AUC Score

---

## 🚀 How to Run the Project

### Option 1: Google Colab
1. Open `Crop_Wise_fixed.ipynb` in Google Colab.
2. Run all cells. When prompted in the second cell, upload `Crop_recommendation (3).csv`.

### Option 2: Local Environment (Jupyter Notebook / VS Code)
1. Clone this repository:
   ```bash
   git clone [https://github.com/Prince47BD/Crop-Wise.git](https://github.com/Prince47BD/Crop-Wise.git)
   cd Crop-Wise
