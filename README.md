# 🍷 Wine Quality Analysis

# 🍷 Wine Quality Dashboard — Power BI

![Power BI](https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Records](https://img.shields.io/badge/Records-6%2C497-darkred?style=for-the-badge)

---

## 📌 Project Overview

This project presents an interactive **Wine Quality Dashboard** built using **Power BI Desktop**.  
It analyzes **6,497 wine records** (4,898 white wines + 1,599 red wines) across multiple chemical  
properties such as alcohol content, pH level, acidity, sulphates, residual sugar, and more.

The dashboard enables users to explore quality patterns, compare chemical properties, identify  
top-performing wines, and gain instant data-driven insights through dynamic slicers and visuals.

---

## 🎯 Project Objectives

- Analyze wine quality distribution across score categories (3–9)
- Identify the relationship between alcohol content and quality score
- Compare average chemical properties across quality levels
- Highlight the Top 10 wines by predicted quality score index
- Provide automated summary insights for quick decision making
- Enable dynamic filtering by Quality Category and Alcohol Range

---

## 📁 Project Structure

```
wine-quality-dashboard/
│
├── 📊 Wine_Quality_dashboard.pbix     → Power BI report file
├── 📄 winequality.xlsx                → Source dataset (6,497 records)
│   ├── winequality      → Raw data + calculated columns
│   ├── calculation      → Statistical summary (avg, median, std, min, max)
│   ├── pivot Table      → Quality % breakdown and chemical averages
│   ├── charts           → Chart data sources
│   └── 📝 README.md                       → Project documentation
```

---

## 📊 Dataset Overview

| Property | Details |
|---|---|
| **Source File** | winequality.xlsx |
| **Total Records** | 6,497 wines |
| **Red Wines** | 1,599 |
| **White Wines** | 4,898 |
| **Quality Score Range** | 3 to 9 |

### 📋 Dataset Columns

| Column | Type | Description |
|---|---|---|
| wine type | Text | Red or White |
| fixed acidity | Decimal | Fixed acidity level (avg: 7.21) |
| volatile acidity | Decimal | Volatile acidity level |
| citric acid | Decimal | Citric acid content |
| residual sugar | Decimal | Residual sugar level |
| chlorides | Decimal | Chloride content |
| free sulfur dioxide | Decimal | Free SO₂ level |
| total sulfur dioxide | Decimal | Total SO₂ level |
| density | Decimal | Wine density |
| pH | Decimal | pH level (avg: 3.22, range: 2.72–4.01) |
| sulphates | Decimal | Sulphate content |
| alcohol | Decimal | Alcohol % (avg: 10.49, range: 8.0–14.9) |
| quality | Integer | Quality score 3–9 (avg: 5.82) |
| quality category | Text | Low / Medium / High |
| high acidity risk | Text | Yes / No flag |
| quality score index | Decimal | Composite score = (alcohol×2)+(sulphates×1.5)−(volatile acidity×2) |
| rank wine | Integer | Rank by quality score index |
| Difference of total/free SO₂ | Decimal | total SO₂ − free SO₂ |
| Alcohol Range | Text | Low / Medium / High Alcohol |
| wine name | Text | Wine label (Wine 1, Wine 2 …) |

### 📊 Quality Distribution

| Quality Score | Count | % of Total |
|---|---|---|
| 3 | 30 | 0.5% |
| 4 | 216 | 3.3% |
| 5 | 2,138 | 32.9% |
| 6 | 2,836 | 43.7% |
| 7 | 1,079 | 16.6% |
| 8 | 193 | 3.0% |
| 9 | 5 | 0.1% |

### 📊 Quality Category Split

| Category | Count | % |
|---|---|---|
| Medium (score 5–6) | 4,974 | 76.6% |
| High (score 7–9) | 1,277 | 19.7% |
| Low (score 3–4) | 246 | 3.8% |

---

## 🔢 Statistical Summary (from Calculation Sheet)

| Metric | Fixed Acidity | Alcohol | pH | Quality |
|---|---|---|---|---|
| Average | 7.22 | 10.49 | 3.22 | 5.82 |
| Median | 7.00 | 10.30 | 3.21 | 6.00 |
| Std Dev | 1.30 | 1.19 | 0.16 | 0.87 |
| Minimum | 3.80 | 8.00 | 2.72 | 3.00 |
| Maximum | 15.90 | **14.90** | 4.01 | 9.00 |

---

## 📈 Dashboard Features

### 🔢 KPI Cards
| KPI | Value | Measure |
|---|---|---|
| Total Wines | 6,497 | COUNTROWS |
| Average Alcohol | 10.49% | AVERAGE |
| Average pH | 3.22 | AVERAGE |
| Average Quality Score | 5.82 | AVERAGE |

### 📊 Charts
| Visual | Type | Fields Used |
|---|---|---|
| Quality Distribution | Bar Chart | quality score vs count % |
| Alcohol vs Quality | Scatter Chart | alcohol vs quality score index |
| Avg Chemical Properties by Quality | Grouped Column | pH, citric acid, sulphates, residual sugar by quality |

### 🎛️ Slicers (Dynamic Filters)
| Slicer | Field | Options |
|---|---|---|
| Quality Category | quality category | Low / Medium / High |
| Alcohol Range | Alcohol Range | Low / Medium / High Alcohol |

### 🏆 Top 10 Wines Section
- Table filtered by **Top N → quality score index**
- Shows: Rank, Wine Name, Predicted Score
- Updates dynamically with slicer selection

### 💡 Summary Insights Box
| Insight | Value |
|---|---|
| Highest Alcohol | 14.9% |
| Lowest pH | 2.72 |
| Most Common Quality Category | Medium |

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard creation & publishing |
| Power Query | Data type transformation |
| DAX | Measures and KPI calculations |
| Microsoft Excel | Source data + pivot analysis |
| Chiclet Slicer (AppSource) | Custom tile-style slicers |

---

## 📐 DAX Measures

```dax
Total Wines = COUNTROWS(winequality)

Average Alcohol = FORMAT(AVERAGE(winequality[alcohol]), "0.0") & "%"

Average pH = AVERAGE(winequality[pH])

Average Quality Score = AVERAGE(winequality[quality])

Highest Alcohol = MAX(winequality[alcohol])

Lowest pH = MIN(winequality[pH])

Most Common Quality Category =
MAXX(
    TOPN(1,
        SUMMARIZE(
            winequality,
            winequality[quality category],
            "cnt", COUNT(winequality[quality category])
        ),
        [cnt], DESC
    ),
    winequality[quality category]
)
```

### Excel Calculated Columns (in winequality.xlsx)

```excel
-- Quality Category
=IFS(quality<=4, "Low", quality>=7, "High", quality<=6, "Medium")

-- High Acidity Risk
=IF(AND(fixed acidity < AVERAGE(fixed acidity), pH < AVERAGE(pH)), "Yes", "No")

-- Quality Score Index
=(alcohol × 2) + (sulphates × 1.5) − (volatile acidity × 2)

-- Alcohol Range
=IF(alcohol < 10.3, "Low Alcohol", IF(alcohol < 12.3, "Medium Alcohol", "High Alcohol"))

-- Difference of Total/Free SO₂
= total sulfur dioxide − free sulfur dioxide
```

## 🚀 How to Use

1. Clone or download this repository
2. Open `Wine_Quality_dashboard.pbix` in **Power BI Desktop**
3. If data doesn't load → go to **Home → Transform Data**  
   update the file path to your local `winequality.xlsx`
4. Click **Close & Apply**
5. Use the **Quality Category** and **Alcohol Range** slicers to filter all visuals dynamically

---

## 🔍 Key Insights

- **Medium quality** wines are the most common — **76.6%** of all records
- Higher **alcohol content** positively correlates with better quality scores
- The **highest alcohol** recorded is **14.9%** (Rank 1 wine)
- **White wines** outnumber red wines 3:1 in this dataset
- Wines scoring **quality 6** are the most frequent — **43.7%** of total
- Low quality wines (score 3–4) represent only **3.8%** of the dataset

---

## 👤 Author

**Your Name**
- GitHub: [@MrBhanuV](https://github.com/MrBhanuV)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/bhanu-verma)

---
