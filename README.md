# 🩺 Diabetes Data Analysis - HOB Training Project

> Statistical analysis of health factors associated with diabetes  
> **HOB Training School 2025** | University of Tirana

---

## 📋 About

This project analyzes demographic and health factors to identify significant differences between diabetic and non-diabetic individuals. It's part of the **Hands-on Biostatistics (HOB) Training School 2025** at the University of Tirana.

**Author:** Hersi Kopani  
**Date:** December 2025  
**Training:** December 10-13, 2025

---

## 🎯 Research Questions

1. **Which factors (age, gender, education level, income level, employment status) are significantly different between people with diabetes and people without diabetes?**
   - Rank factors from most to least significant

2. **Is there a relationship between BMI and blood sugar levels across different age groups?**

---

## 📁 Project Structure
```
hob-project/
│
├── Diabetes_Analysis.Rmd      # R Markdown analysis file
├── diabet_dataset.csv          # Diabetes dataset
└── README.md                   # This file
```

---

## 🛠️ Requirements

### Software
- **R** (version 4.0 or higher)
- **RStudio** (recommended)

### R Packages
```r
tidyverse
ggplot2
knitr
gridExtra
```

---

## 📥 Installation

### 1. Install R Packages

Open RStudio Console and run:
```r
install.packages(c("tidyverse", "ggplot2", "knitr", "gridExtra"))
```

### 2. Download Dataset

- Dataset: [Kaggle - Health & Lifestyle Data for Diabetes Prediction](https://www.kaggle.com/datasets/alamshihab075/health-and-lifestyle-data-for-diabetes-prediction)
- Place `diabet_dataset.csv` in the `hob-project` folder

---

## 🚀 How to Run

1. Open `Diabetes_Analysis.Rmd` in RStudio
2. Update the file path in the data loading section (if needed):
```r
   diabetes_data <- read_csv("diabet_dataset.csv")
```
3. Click the **"Knit"** button (or press `Ctrl+Shift+K`)
4. View the generated HTML report

---

## 📊 Analysis Overview

### Methods Used

**Statistical Tests:**
- Mann-Whitney U Test (for continuous variables like age)
- Chi-Square Test (for categorical variables like gender, education)
- Effect size calculations (Cohen's d)

**Visualizations:**
- Boxplots for age distribution
- Bar charts for categorical comparisons
- Percentage plots for group differences

### Variables Analyzed

| Variable | Type | Description |
|----------|------|-------------|
| Age | Continuous | Age in years |
| Gender | Categorical | Male/Female/Other |
| Education Level | Categorical | Educational attainment |
| Income Level | Categorical | Income bracket |
| Employment Status | Categorical | Employment status |
| BMI | Continuous | Body Mass Index |
| HbA1c | Continuous | Blood sugar measure |
| Diagnosed Diabetes | Binary | Outcome variable (0/1) |

---

## 📈 Output - TO ADD OTHER RESULTS

The analysis generates:

✅ Summary statistics by diabetes status  


---

## 👤 Authors

**Hersi Kopani**  
Software Engineer, Faculty of Economy University of Tirana  
📧 hersi.kopani@gmail.com 
**Mentor:** Dr. Alise Ponsero
++++ others

---

## 🙏 Acknowledgments

- **HOB Training School 2025** - Biostatistics & Computational Biology Lab
- **University of Tirana** - Faculty of Natural Sciences
- **Dataset:** Kaggle Community

---

## 📞 Contact

Questions or feedback?  
📧 hersi.kopani@gmail.com
🌐 [HOB Training Program](https://sites.google.com/fshn.edu.al/hob/)

---

<div align="center">

**HOB Training School 2025** | December 10-13, 2025

</div>
