# 🚢 Titanic Data Cleaning & Feature Engineering

### 🤖 SafeX Solutions — AI/ML Internship | Week 1

> **Turning raw data into clean, meaningful, machine-learning-ready information.**

---

## ✨ Project Overview

This project was completed as part of my **AI/ML Internship — Week 1**.

The goal was to take a public dataset, identify and resolve data-quality issues, engineer meaningful features, and prepare the dataset for potential downstream machine learning tasks.

For this exercise, I worked with the **Titanic Dataset (Kaggle)** using Python, Pandas, NumPy, and Jupyter Notebook.

---

## 🎯 Objective

The complete workflow follows:

**Raw Dataset**  
⬇️  
**Data Exploration**  
⬇️  
**Data Cleaning**  
⬇️  
**Feature Engineering**  
⬇️  
**Validation**  
⬇️  
**ML-Ready Dataset**

---

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| 🐍 Python | Data processing |
| 🐼 Pandas | Data manipulation & cleaning |
| 🔢 NumPy | Numerical operations |
| 📓 Jupyter Notebook | Analysis & documentation |

---

## 🧹 Data Cleaning

The dataset was analyzed for common data-quality problems.

### Missing Values

| Column | Treatment | Reason |
|---|---|---|
| `Age` | Median imputation | Preserve useful age information |
| `Embarked` | Mode imputation | Only a small number of values were missing |
| `Cabin` | Removed | Excessive missing values |

### Additional Validation

✅ Dataset structure checked  
✅ Missing values identified and handled  
✅ Duplicate records checked  
✅ Categorical formatting checked for consistency  

---

# ⚙️ Feature Engineering

I created **5 meaningful features** from the existing dataset.

### 01 — 👨‍👩‍👧 FamilySize

**Formula:**

`SibSp + Parch + 1`

Represents the total number of family members traveling together.

---

### 02 — 👤 IsAlone

Derived from `FamilySize`.

Identifies whether a passenger was traveling alone.

---

### 03 — 🎂 AgeGroup

Passengers were categorized into:

`Child • Teen • Adult • Senior`

Makes age information easier to analyze.

---

### 04 — 💰 FareCategory

Ticket fares were grouped into categories.

Makes fare information easier to analyze and compare.

---

### 05 — 🎩 Title

Passenger names were processed to extract titles such as:

`Mr • Mrs • Miss • Master`

This converts useful information hidden inside the `Name` column into a structured feature.

---

# 🔄 Data Processing Pipeline

```text
              🚢 RAW TITANIC DATA
                       │
                       ▼
               🔍 DATA EXPLORATION
                       │
                       ▼
                🧹 DATA CLEANING
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
       Age →       Embarked →    Cabin →
      Median          Mode        Removed
          └────────────┼────────────┘
                       ▼
             🔎 VALIDATION CHECKS
                       │
                       ▼
            ⚙️ FEATURE ENGINEERING
                       │
        ┌──────┬──────┼──────┬──────────┐
        ▼      ▼      ▼      ▼          ▼
    FamilySize IsAlone AgeGroup FareCategory Title
        └──────┴──────┼──────┴──────────┘
                       ▼
                ✅ FINAL VALIDATION
                       │
                       ▼
                📊 CLEANED DATASET
                       │
                       ▼
              🤖 READY FOR FUTURE ML