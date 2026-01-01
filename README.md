# Data Version Control (DVC) — Reproducible Data & ML Pipelines
## Dataset Versioning, Experiment Reproducibility & MLOps Foundations

![DVC](https://img.shields.io/badge/DVC-Data%20Version%20Control-blue)
![MLOps](https://img.shields.io/badge/MLOps-Reproducibility%20%7C%20Pipelines-green)
![Git](https://img.shields.io/badge/Git-Data%20Tracking-orange)


---

**Author:** Tirumala Teja Yegineni  
 

---

## 📌 Overview

This repository demonstrates **Data Version Control (DVC)** for managing **datasets and reproducible machine learning workflows**.

Unlike Git, which tracks **code**, DVC is designed to:
- Track **large datasets**
- Version data independently from code
- Enable **reproducible experiments**
- Support **collaboration in ML projects**

This project shows how DVC integrates with Git to form the backbone of **modern MLOps pipelines**.

---

## 📂 Repository Structure

```
Data_Version_Control-main/
│
├── project.py               # Example ML / data workflow script
├── data/
│   ├── data.csv.dvc         # DVC-tracked dataset metadata
│   └── .gitignore           # Prevents raw data from being committed
├── .dvc/
│   ├── config               # DVC configuration
│   └── .gitignore
├── .dvcignore               # Ignore rules for DVC
```

---

# 🧪 Key Concepts Demonstrated 

---

## 1️⃣ Dataset Versioning

**File:** `data/data.csv.dvc`

### What It Does
- Tracks dataset metadata (hash, size, path)
- Keeps raw data **out of Git**
- Allows dataset rollback and comparison

### Why It Matters
- Enables reproducibility
- Avoids bloated Git repositories
- Supports large datasets

 
“How do you version datasets in ML projects?”

---

## 2️⃣ Separation of Code and Data

### Concepts Covered
- Code tracked with Git
- Data tracked with DVC
- Lightweight `.dvc` files committed to Git

### Benefit
- Clean version history
- Easier collaboration
- Scalable ML projects

---

## 3️⃣ Reproducible ML Workflows

**File:** `project.py`

### Objective
Demonstrate how code and versioned data work together.

### Concepts Demonstrated
- Deterministic data access
- Re-running experiments with exact same data version
- Reproducibility across environments

---

## 4️⃣ DVC Configuration & Ignore Rules

### Files
- `.dvc/config`
- `.dvcignore`

### Purpose
- Configure DVC behavior
- Exclude unnecessary files from tracking

---

## 🧠 How This Fits Into My Portfolio

This repository complements my work in:
- MLflow (experiment tracking)
- Machine Learning & Deep Learning projects
- FastAPI model serving
- CI/CD pipelines
- Cloud-based ML systems

Together, **DVC + MLflow** form the foundation of **production-grade MLOps**.

---

## ⚙️ How to Run Locally

### 1️⃣ Install DVC
```bash
pip install dvc
```

### 2️⃣ Pull dataset
```bash
dvc pull
```

### 3️⃣ Run project
```bash
python project.py
```

---

## 🧾 Points 

- Implemented **Data Version Control (DVC)** to track and version datasets independently from code, enabling reproducible machine learning workflows.  
- Integrated **DVC with Git** to manage large datasets without bloating repositories.  
- Used `.dvc` metadata files to ensure **data traceability and rollback** across experiments.  
- Built MLOps foundations supporting **collaboration, reproducibility, and scalable ML pipelines**.

---

## 🧠 I Points

- “Git tracks code, DVC tracks data.”
- “I can reproduce any experiment by checking out a Git commit and running `dvc pull`.”
- “DVC prevents data-related inconsistencies in ML projects.”

---

## 👤 Author

**Tirumala Teja Yegineni**  
GitHub: https://github.com/TIRUMALA9999
