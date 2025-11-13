# 🎓 Engineering Student Placement Analysis

This project explores **factors affecting student placement opportunities** using a recent **Engineering Student Placement Dataset** from [OpenDataBay](https://www.opendatabay.com/data/science-research/e5e8537b-6e77-40d4-b0fc-4d7de7fd9ab4).  
The goal is to identify which academic, technical, and soft skill attributes have the most influence on whether a student gets placed.

---

## 📊 Project Overview

This analysis focuses on understanding how engineering students’ attributes — such as **CGPA**, **internships**, **projects**, **aptitude scores**, and **soft skills** — impact their **placement status**.  
Using Python, Pandas, Matplotlib, and Seaborn, the project performs data cleaning, visualization, and exploratory data analysis (EDA).

---

## 🧠 Skills & Tools Used
- **Python** 🐍  
- **Pandas** – data cleaning and manipulation  
- **Matplotlib** – creating visualizations  
- **Seaborn** – statistical plotting and styling  
- **os** – for safe file saving using `save_plot_safely()`  

---

## 🧩 Dataset Details

**Source:** [OpenDataBay – Student Placement Prediction Dataset](https://www.opendatabay.com/data/science-research/e5e8537b-6e77-40d4-b0fc-4d7de7fd9ab4)

**File:** `engineering_placement_data.csv`

### 📋 Columns Included
| Column Name | Description |
|--------------|-------------|
| `StudentID` | Unique identifier for each student |
| `CGPA` | Cumulative Grade Point Average |
| `Internships` | Number of internships completed |
| `Projects` | Number of academic or final-year projects |
| `Workshops_Certifications` | Trainings or certifications completed |
| `AptitudeTestScore` | Score in placement aptitude test |
| `SoftSkillsRating` | Rating of communication & teamwork skills |
| `ExtraCurricularActivities` | Participation in extracurriculars (Yes/No) |
| `PlacementTraining` | Whether the student took formal placement training |
| `SSC_Marks` | 10th grade marks |
| `HSC_Marks` | 12th grade marks |
| `PlacementStatus` | Target variable — “Placed” or “NotPlaced” |

---

## ⚙️ Project Steps

1. **Data Loading & Exploration**
   - Inspect structure, datatypes, and missing values  
2. **Data Cleaning**
   - Handle null values and categorical encoding  
3. **Exploratory Data Analysis**
   - Visualize relationships using:
     - Count plots for categorical variables  
     - Box and bar plots for performance indicators  
     - Correlation heatmap  
4. **Insight Extraction**
   - Identify key academic and behavioral predictors of placement  

---

## 🎨 Visualization Highlights

- Placement distribution across different **CGPA** ranges  
- Effect of **internships** and **projects** on placement success  
- Comparison of **soft skills** vs **technical performance**  
- Correlation heatmap of numerical features  

Each plot is saved automatically using a custom helper:
```python
save_plot_safely("filename.png")
