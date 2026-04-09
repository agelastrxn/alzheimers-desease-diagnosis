## 📌 Overview
This project focuses on predicting **Alzheimer’s disease** using demographic and MRI-based features. By applying machine learning techniques, the goal is to classify individuals as **demented** or **non-demented** based on their initial clinical visit data.

The dataset used in this project is publicly available on Kaggle:  
https://www.kaggle.com/datasets/jboysen/mri-and-alzheimers

---

## 📊 Dataset Description
The dataset contains longitudinal MRI and demographic data, including:

- Age  
- Gender  
- Education level  
- Socioeconomic status (SES)  
- Cognitive test scores  
- MRI-derived brain measurements  

### Preprocessing Steps:
- Only **first-visit records** were used to focus on early diagnosis  
- Missing values in SES were **removed**  
- Target variable (`Group`) converted into **binary classification**  
- Gender (`M/F`) was **one-hot encoded**  
- Irrelevant columns were removed:
  - `Subject ID`, `MRI ID`, `Hand`, `MR Delay`  

---

## ⚙️ Methodology

Two machine learning models were implemented:

### 1. Logistic Regression
- Used with L1 regularization  
- Provides good interpretability and strong performance  

### 2. Decision Tree Classifier
- Max depth: 3  
- Minimum samples split: 2  
- Easy to interpret decision-making process  

---

## 📈 Results

### Logistic Regression
- Accuracy: 91.67%  
- Precision: 100.00%  
- Recall: 86.96%  
- F1 Score: 93.02%  
- AUC: 0.93  

### Decision Tree
- Accuracy: 88.89%  
- Precision: 95.24%  
- Recall: 86.96%  
- F1 Score: 90.91%  
- AUC: 0.89  

---

## 💡 Insights

- Logistic Regression achieved the best overall performance, especially in **precision**, making it highly reliable for detecting dementia cases.  
- Both models show strong **recall**, meaning they successfully identify most patients with the condition.  
- The results demonstrate the potential of machine learning for **early-stage Alzheimer’s diagnosis**.  

---

## 🧪 Project Structure

```
├── data/
│   └── oasis_longitudinal.csv
├── notebooks/
│   └── alzheimers-disease-diagnosis.ipynb
├── report/
│   └── Alzheimer's Report.docx
├── README.md
```

---

## 🚀 How to Run

1. Clone the repository:
```
git clone https://github.com/your-username/alzheimers-diagnosis.git
cd alzheimers-diagnosis
```

2. Install dependencies:
```
pip install -r requirements.txt
```

3. Run the notebook:
```
jupyter notebook
```

---

## 🔮 Future Improvements

- Apply advanced models (Random Forest, XGBoost, Neural Networks)  
- Perform hyperparameter tuning  
- Use cross-validation for better evaluation  
- Incorporate additional data sources (e.g., genetics, lifestyle factors)  

---

## 🏥 Impact

Early detection of Alzheimer’s disease is critical. This project shows how machine learning can:

- Support early diagnosis  
- Assist healthcare professionals in decision-making  
- Enable timely treatment and intervention  

---
