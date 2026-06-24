# embodied-carbon-ml
Machine Learning-Based Prediction of Building Embodied Carbon Emissions | Cradle-to-Site LCA

# Machine Learning-Based Prediction of Building Embodied Carbon
## Cradle-to-Site Life Cycle Assessment

This project applies machine learning to predict embodied carbon emissions 
of buildings based on architectural and structural parameters.

---

## Problem Statement
Embodied carbon in buildings accounts for a significant share of 
construction-related emissions. Early-stage prediction tools can help 
designers make informed low-carbon decisions before construction begins.

---

## Dataset
- 90 buildings with varied occupancy types
- Location: Tehran, Iran
- Scope: Cradle-to-Site (A1-A4)
- Target variable: kg CO2_Eq/m²
- **Dataset manually compiled by the author**


- **Features:**
| Parameter | Type |
|-----------|------|
| Occupancy | Categorical |
| Situation | Categorical |
| Enclosure | Categorical |
| Underground | Categorical |
| Structure Type | Categorical |
| Geometry Type | Categorical |
| Built-up Area (m²) | Numerical |
| Number of Floors | Numerical |
| Length (m) | Numerical |
| Width (m) | Numerical |
| WWR (%) | Numerical |

> Raw data is not publicly available due to privacy constraints.

---

## Methodology
- Exploratory Data Analysis (EDA)
- Feature importance analysis
- ML models: Random Forest, ...
- Evaluation: RMSE, R²

---

## Limitations
- Data limited to Tehran climate zone
- Cradle-to-Site scope only (excludes operational carbon)
- Sample size: 90 buildings

---

## Tools & Libraries
- Python, Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

---

## Author
[Your Name] — Computational Design & AI for Construction
