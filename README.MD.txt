# 📊 Student Performance Analysis — Statistical Thinking

---

## 🧠 Overview
This project analyzes student performance using **statistical thinking**, focusing on:
- Mean vs median
- Distribution analysis
- Evaluating relationships under uncertainty

Goal: move beyond patterns → **measure how reliable they are**

---

## 🎯 Objectives
- Does study-related behavior affect scores?
- Are there performance differences across groups (gender, race, etc.)?
- How strong are these differences?

---

## 🛠 Tools
- Python, Pandas  
- Matplotlib, Seaborn  

---

## 📊 Method
- **Groupby aggregation** → mean, median  
- **Boxplots & histograms** → distribution & overlap  
- **Comparative analysis** across key variables  

---

## 🔑 Key Insights

**Gender**
- Females score higher in reading/writing; males slightly higher in math  
- Heavy overlap → weak overall effect  

**Race/Ethnicity**
- Groups D & E perform better on average  
- High variability within groups  

**Parental Education**
- Higher education → better scores  
- Effect present but not dominant  

**Lunch (Strongest Factor)**
- Standard lunch → consistently higher scores  
- Likely reflects socio-economic impact  

**Test Preparation**
- No clear positive effect observed  
- Likely influenced by selection bias  

---

## 🧠 Key Takeaways
- Averages alone are misleading  
- Distribution overlap determines strength  
- Correlation ≠ causation  
- Always account for uncertainty  

---

## 📌 Conclusion
This project demonstrates a shift from basic EDA to **evidence-based reasoning**, where conclusions are made with awareness of variability and limitations.

## 📁 Project Structure
Students_Performance_analysis/
│
├── data/
│   └── StudentsPerformance.csv
│
├── notebook/
│   └── Student_performace_analysis.ipynb
│
├── images/  
│
└── README.md

## 🚀 How to Run
1. Clone the repo
2. Open notebook
3. Run all cells