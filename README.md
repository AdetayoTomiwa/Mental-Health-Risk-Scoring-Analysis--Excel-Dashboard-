
---

# 🧠 **MHRS – Mental Health Risk Scoring & Analytics Dashboard (Excel)**

### Population-Scale Mental Health Risk Modeling using Excel, Power Query & BI Engineering
![Dashboard](/Project%20GIFS/GIF_MHRS.gif)
---

## 📌 Project Overview

This project presents a **population-level mental health risk scoring system (MHRS)** built using a large real-world mental health survey dataset. The goal is to simulate how public-health agencies, healthcare startups, and insurers identify **high-risk individuals**, **prioritize screening**, and **allocate mental-health resources** using data-driven risk stratification.

The solution transforms raw survey responses into a **normalized, machine-learning-ready risk score** and exposes insights through a fully interactive Excel BI dashboard.

This project mirrors how mental-health surveillance, digital health platforms, and population-health teams detect and manage risk in real-world healthcare systems.

---

## 📊 Dataset

The dataset contains over **~292,000 individual mental-health records** collected from global respondents, covering:

* Demographics (Gender, Country, Occupation)
* Mental health history
* Mood stability
* Family history
* Coping ability
* Screening behavior
* Care-seeking behavior
* Social habits

The dataset contains **mixed variable types**:

* Binary (Yes/No)
* Ordinal (Low / Medium / High)
* Categorical
* Behavioral indicators

This made it ideal for building a **true risk scoring system**, rather than simple descriptive charts.

---

## 🧠 Mental Health Risk Score (MHRS)

A composite **Mental Health Risk Score (MHRS)** was engineered by converting mental-health indicators into numeric risk weights and combining them into a single normalized score.

### How MHRS was built

Each individual was scored using:

| Variable Type | Example Columns                            | Encoding                      |
| ------------- | ------------------------------------------ | ----------------------------- |
| Binary        | `family_history`, `coping_struggles`       | 1 = Yes, 0 = No               |
| Ordinal       | `mood_swings`, stress level, anxiety level | Low = 0, Medium = 1, High = 2 |
| Behavioral    | social habits, care-seeking                | risk-weighted values          |

All risk contributors were summed, then normalized on a **0–1 scale** using:

```
MHRS_Normalized = Raw Score ÷ Maximum Possible Score (18)
```

This ensures every individual’s risk is comparable across the entire population.

---

## 🧬 Risk Stratification

Using MHRS, individuals were segmented into **risk cohorts**:

| Risk Level | MHRS Range  |
| ---------- | ----------- |
| Low        | 0.00 – 0.33 |
| Medium     | 0.34 – 0.66 |
| High       | 0.67 – 1.00 |

This replicates how healthcare systems classify patients into **monitoring, intervention, and urgent-care groups**.

---

## 📈 Dashboard Capabilities
![Dashboard](/Project%20GIFS/PIC_MHRS.png)
The interactive Excel dashboard allows users to:

* Track **Total Population & High-Risk Individuals**
* Measure **High-Risk Prevalence (%)**
* Monitor **Average MHRS**
* Identify **which countries carry the highest mental-health burden**
* Discover **which occupations are most vulnerable**
* Compare **risk patterns by gender**
* Detect **whether high-risk individuals are receiving mental-health screening**

All visuals respond in real-time to slicers:

* Gender
* Occupation
* Risk Level

This enables scenario analysis such as:

> “Show only high-risk students”

> “Compare male vs female mental-health risk”

> “Which country needs urgent intervention?”

---

## 🛠 Tools Used

* **Microsoft Excel**
* **Power Query**
* **Power Pivot**
* **PivotTables & PivotCharts**
* **Risk Normalization**
* **Dashboard Engineering**

No external BI tools were used — everything was built using **enterprise-grade Excel modeling techniques**.

---

## 🎯 Key Insights Generated

* Medium-risk individuals dominate the population, but **high-risk prevalence is over 13%**
* Certain occupations (especially **students**) show significantly higher risk
* Several countries consistently show elevated mental-health risk
* A large proportion of **high-risk individuals are not being screened**, highlighting care gaps

---

## 🚀 Why This Project Matters

This project demonstrates the ability to:

* Engineer **risk scoring models**
* Normalize complex health data
* Design **population-health analytics**
* Build **interactive BI systems**
* Translate raw data into **public-health decisions**

This analysis is useful for:

* Digital health platforms.
* Insurance underwriting.
* Mental-health surveillance.
* NGO and government health planning.

