# Credit Risk Prediction Project 

---

## 1️⃣ Project Overview

**Project goal:**  
Predict whether a bank customer is **high-risk or low-risk** based on their financial profile.  

**Why I chose this project:**  
- Banking risk assessment is **practical and impactful**.  
- It allowed me to practice **data preprocessing, feature engineering, visualization, and machine learning**.  
- It helped me understand how to **prioritize minority classes** in real-world data.

**Dataset used:**  
- **German Credit Dataset** (1000 customers, 20 features)  
- Features include: Age, Sex, Job, Housing, Savings accounts, Checking account, Credit amount, Duration, Purpose.  
- Target variable: **Risk** (good / bad)

---

## 2️⃣ Steps Taken

### Step 1: Data Preprocessing
- Removed unnecessary column (`Unnamed: 0`).  
- Handled missing values:
  - `Saving accounts` and `Checking account` → replaced `NaN` with `"unknown"`.  
- Encoded the target variable: `Risk` → 0 = good, 1 = bad.  
- Checked data types, basic statistics, and missing values.  

**Thinking:**  
- Missing financial data could indicate **risk itself**, so replacing with `"unknown"` preserves this information.  

---

### Step 2: Feature Engineering
- **Monthly_Payment** → `Credit amount ÷ Duration` (shows repayment burden).  
- **Age_group** → Categorized age into 18-30, 31-45, 46-60, 60+ (captures life-stage risk).  
- **Financial_Stability** → Combines Housing + Saving accounts to summarize customer’s financial situation.  

**Thinking:**  
- These transformations highlight patterns **not obvious in raw data**, improving model performance.  

---

### Step 3: Data Visualization
- Count plot of **Risk** → shows class imbalance (more good customers).  
- Boxplot of **Monthly Payment vs Risk** → higher payments often indicate higher risk.  
- Correlation heatmap → identifies numeric features that correlate with Risk.  

**Thinking:**  
- Visualization helps **understand patterns and relationships** before modeling.  

---

### Step 4: Model Selection
- Task: Classification → predicting Risk (0 = good, 1 = bad)  
- **Models used:**  
  - Logistic Regression → simple, interpretable  
  - Random Forest → handles non-linear relationships, better for complex patterns  

**Thinking:**  
- Logistic Regression for **explainability**  
- Random Forest for **accuracy and ability to capture feature interactions**  

---

### Step 5: Model Evaluation
- Train/test split: 80/20  
- Scaled numeric features for Logistic Regression  
- Metrics: Accuracy, Precision, Recall, F1-score, Confusion Matrix  

**Initial Results:**  
- Logistic Regression Accuracy: 0.75  
- Random Forest Accuracy: 0.765  
- Random Forest slightly better at identifying risky customers (class 1).  

**Challenges:**  
1. Class imbalance → fewer risky customers than good customers  
2. Missing financial info → NaNs  
3. Selecting meaningful features  

**Solutions:**  
- Used `class_weight='balanced'` to prioritize minority class.  
- Applied feature engineering (Monthly_Payment, Age_group, Financial_Stability).  
- Hyperparameter tuning using GridSearchCV.

---

### Step 6: Improved Model
- **Improved Random Forest Accuracy:** 0.755  
- **Recall for risky customers (class 1): 78%** → much better than before  

**Confusion Matrix:**
[[105 36]
[ 13 46]]


**Interpretation:**  
- Model now **catches most risky customers**, critical in banking.  
- Slight drop in overall accuracy is acceptable because **priority is minimizing missed risky clients**.

---

## 3️⃣ Challenges and Solutions
| Challenge | Solution |
|-----------|---------|
| Missing values in financial features | Replace NaNs with `"unknown"` to retain predictive info |
| Imbalanced classes | Use `class_weight='balanced'` and hyperparameter tuning |
| Choosing effective features | Created derived features (Monthly_Payment, Age_group, Financial_Stability) |

---

## 4️⃣ Conclusion
- Random Forest with class weighting and feature engineering gives **best results** for predicting risky customers.  
- Feature engineering and handling missing data were **key to model performance**.  
- Future improvements: additional features, further hyperparameter tuning, or SMOTE oversampling.  

**Key takeaway:**  
> *For banking risk, identifying risky customers accurately is more important than overall accuracy. Thoughtful feature engineering and class balancing are essential for this task.*

---

## 5️⃣ Submission Notes
- All code is included in the notebook.  
- Includes preprocessing, feature engineering, visualization, model training, and evaluation.  
- Code is **well-documented** for reproducibility.
