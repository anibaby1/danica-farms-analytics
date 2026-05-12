# danica-farms-analytics
Sales performance analytics for Danica Farms — Exploratory &amp; Inferential Analytics capstone using R | Lagos Business School DA2 2026
# 🥚 Danica Farms — Sales Performance Analytics

**Course:** Data Analytics II · Lagos Business School · April 2026  
**Author:** Anita Amadi | Chief Growth Officer, Danica Farms  
**Supervisor:** Prof Bongo Adi  
**Case Study:** CS1 — Exploratory & Inferential Analytics  

---

## 📌 Project Overview

This project applies five analytical techniques to 490 real sales transactions 
from Danica Farms — a poultry and egg distribution business in Rivers State, 
Nigeria — recorded between January and May 2026.

The central research question is:

> *What factors drive sales revenue at Danica Farms, and do product category, 
> payment method, and customer gender significantly influence transaction 
> volume and value?*

---

## 📊 Key Findings

| Finding | Result |
|---|---|
| Total revenue (Jan–May 2026) | ₦82.1 million |
| Dominant product | Egg(Big) — 69% of revenue |
| Customer concentration risk | Top 3 buyers = 48% of revenue |
| Strongest revenue predictor | Quantity ordered (Spearman ρ > 0.95) |
| Price sensitivity | Minimal — price increases did not suppress demand |

---

## 🔬 Five Analytical Techniques Applied

| # | Technique | Purpose |
|---|---|---|
| 1 | Exploratory Data Analysis (EDA) | Understand data structure, distributions, and quality issues |
| 2 | Data Visualisation | 5-plot dashboard communicating key revenue patterns |
| 3 | Hypothesis Testing | Kruskal-Wallis, Mann-Whitney U, Chi-squared tests |
| 4 | Correlation Analysis | Spearman correlation + partial correlation matrix |
| 5 | Linear Regression | log(Amount) ~ Qty + Price + Category + Gender + Payment + Week |

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `danica_farms_CS1_final.qmd` | Full Quarto document — all analysis, code, and narrative |
| `danica_farms_clean.csv` | Cleaned dataset (490 rows × 12 variables) |
| `README.md` | This file |

---

## 🛠️ Tools & Packages

**Language:** R 4.5.2  
**Document format:** Quarto (.qmd) → HTML published on RPubs

**R Packages used:**

```r
tidyverse · lubridate · scales · corrplot · car · 
knitr · kableExtra · patchwork · broom · moments · 
ppcor · dunn.test · readxl
```

---

## 🌐 Live Published Document

👉 **[View the full analysis on RPubs](https://rpubs.com/AnitaA_/1431928)**

---

## 📂 Data Source

Amadi, A. (2026). *Danica Farms sales transaction record, January–May 2026* 
[Dataset]. Internal sales ledger, Danica Farms, Rivers State, Nigeria. 
Data available on request from the author.

---

## 📚 Key Reference

Adi, B. (2026). *AI-powered business analytics: A practical textbook for 
data-driven decision making.* Lagos Business School. 
https://markanalytics.online

---

## ⚠️ Academic Integrity

This is an individual submission for the Data Analytics II capstone assessment 
at Lagos Business School. All data was collected from Danica Farms' own internal 
records. All analytical decisions were made independently by the author.

---

*Data Analytics II · Lagos Business School · Prof Bongo Adi · badi@lbs.edu.ng*
