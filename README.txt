# Bank Marketing Decision Tree – SkillCraft Internship Task 3

This repository contains **Task 3** of my **SkillCraft 1-Month Data Science Internship**, where I implemented a complete **Decision Tree Classification** model using the **UCI Bank Marketing Dataset**.

The goal is to predict whether a client will subscribe to a term deposit (`y` = yes/no) based on demographic and campaign-related features.

---

## 📌 Project Structure

bank-marketing-decision-tree/
│
├── data/
│ ├── bank-full.csv
│ ├── bank.csv
│ └── bank-names.txt
│
├── main.py
└── README.md

markdown
Copy code

---

## 📊 Dataset Information

**Source:** UCI Machine Learning Repository  
**Dataset:** Bank Marketing  
**Records:**  
- `bank-full.csv` → 45,211 rows  
- `bank.csv` → 4,521 rows (10% sample)

The dataset contains features related to:
- Client demographics  
- Contact details  
- Previous campaign interactions  
- Account balances  
- Last marketing contact duration  

**Target Variable:**  
- `y` → whether the client subscribed to a term deposit (`yes`/`no`)

---

## 🔧 Technologies Used

- Python  
- Pandas  
- Scikit-learn  
- NumPy  
- Git & GitHub

---

## 🚀 Project Workflow

### **1️⃣ Data Loading & Preprocessing**
- Loaded the dataset using Pandas  
- Encoded target variable (`yes` → 1, `no` → 0)  
- One-hot encoded categorical features  
- Removed no missing values (dataset is clean)

### **2️⃣ Train-Test Split**
Used stratified split:
```python
train_test_split(..., stratify=y)
This keeps class balance intact.

3️⃣ Model: Decision Tree Classifier
Used limited depth to avoid overfitting:

python
Copy code
DecisionTreeClassifier(max_depth=5, min_samples_split=50, min_samples_leaf=25)
4️⃣ Evaluation Metrics
Accuracy

Confusion matrix

Precision, Recall, F1-score

📈 Example Output (Typical)
vbnet
Copy code
Accuracy: 0.88

Precision/Recall Breakdown:
Class 0 (no) → High recall
Class 1 (yes) → Lower recall due to imbalance
This behavior is expected because only ~12% of customers subscribe.

📌 How to Run the Project
Clone the repo:

bash
Copy code
git clone https://github.com/seshupavani/bank-marketing-decision-tree
Navigate into the folder:

bash
Copy code
cd bank-marketing-decision-tree
Run the script:

bash
Copy code
python main.py
🧠 Key Learnings
Handling categorical variables using one-hot encoding

Understanding imbalanced datasets

Decision Tree behavior & depth control

Importance of evaluation metrics beyond accuracy

Structuring an end-to-end ML project

Git and GitHub version control workflow

📚 Dataset Citation
Moro et al., 2011
Using Data Mining for Bank Direct Marketing: An Application of the CRISP-DM Methodology
European Simulation and Modelling Conference

⭐ Acknowledgement
This project is part of my SkillCraft Data Science Internship (Task 3).

📬 Contact
Kotha Seshu Pavani
GitHub: seshupavani
Email: seshupavani.k@gmail.com

yaml
Copy code
Run: python main.py
