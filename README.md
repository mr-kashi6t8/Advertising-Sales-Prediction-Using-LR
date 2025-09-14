# 📊 Advertising Sales Prediction  

## 📌 Overview  
This project demonstrates **Advertising Sales Prediction** using **Linear Regression** and **Polynomial Regression**.  
We perform **Exploratory Data Analysis (EDA)**, **feature scaling**, **visualizations**, and **model evaluation** to predict sales based on advertising budgets for **TV, Radio, and Newspaper**.  

---

## 📂 Dataset  
- **Source**: Advertising dataset (`Advertising.csv`)  
- **Columns**:  
  - `TV` → TV advertising spend  
  - `Radio` → Radio advertising spend  
  - `Newspaper` → Newspaper advertising spend  
  - `Sales` → Target variable (product sales)  

---

## 🔍 Exploratory Data Analysis (EDA)  
- Summary statistics (`.describe()`, `skim()`)  
- Missing values & duplicates check  
- **Boxplots** & **distribution plots** to detect outliers  
- **Correlation heatmap** & **pairplots**  
- **Scatterplots** to analyze feature impact on sales  

---

## ⚙️ Models Implemented  
1. **Linear Regression** with Min-Max Scaling  
2. **Polynomial Regression (degree=2)** to capture non-linear relationships  

---

## 📈 Results  
- **Linear Regression**: Achieved good baseline performance  
- **Polynomial Regression**:  
  - Train R² = **0.99**  
  - Test R² = **0.99**  
  ✅ Captured non-linear patterns without overfitting  

---

## 🖼️ Visualizations  
- Actual vs Predicted Sales trend  
- Correlation Heatmap  
- Pairplots for feature relationships  

---

## 🚀 Tech Stack  
- **Python** 🐍  
- Libraries: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `skimpy`  

---

## 📌 Key Learning  
- How advertising budgets impact product sales  
- Effect of **feature scaling** & **polynomial features**  
- Importance of **cross-validation** in model evaluation  

---

## 📜 License  
This project is for educational purposes. Feel free to use and modify it.  

