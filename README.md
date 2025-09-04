# Data-Driven Market Entry Strategy for EdTech in Tier-2/3 Cities

📊 **Objective**: Evaluate dropout drivers among JEE aspirants and design a scalable expansion strategy for EdTech in semi-urban India (Tier-2/3).

---

## 🔹 Project Overview
This project analyzes a dataset of **5,000 JEE aspirants** to identify dropout risk factors and recommend product & market strategies tailored to underserved Tier-2/3 cities.

Key steps:
- Exploratory Data Analysis (EDA) on demographics, income, coaching, study hours, peer pressure, and mental health.
- Supervised ML models (Logistic Regression, Random Forest) to predict dropout risk.
- Unsupervised segmentation (KMeans) to identify distinct learner archetypes.
- Market sizing (TAM–SAM–SOM funnel).
- Risk-aware recommendation system + Go-to-Market (GTM) strategy.

---

## 📂 Dataset
- **Size:** 5,000 records  
- **Features:**  
  - Location (Urban, Semi-Urban, Rural → Tier-1/2/3)  
  - Dropout flag (0/1)  
  - Family income (Low/Mid/High)  
  - Parent education  
  - Peer pressure level (Low/Medium/High)  
  - Mental health issues (Yes/No)  
  - Coaching access  
  - Daily study hours  

---

## 🛠️ Methodology

### Techniques Used
- **EDA:** Tier-wise dropout rates, heatmaps (peer pressure × tier, mental health × tier).  
- **Supervised ML:**  
  - Logistic Regression (Accuracy 80%, AUC 0.86)  
  - Random Forest (Accuracy 82%, AUC 0.90)  
- **Unsupervised ML:**  
  - KMeans clustering ($k=3$) → 3 learner archetypes  
- **Market Sizing:** TAM–SAM–SOM funnel for Tier-2/3 opportunity.  

---

## 📊 Results & Insights

### Key Findings
- Dropout highest in **Tier-1 (22%) vs Tier-2 (20%) and Tier-3 (19%)**.  
- Students with **high peer pressure or mental health issues had 7–10pp higher dropout risk**.  
- More daily study hours reduced risk by **~5pp**.  
- Coaching access showed only a modest effect in Tier-2/3.  

### ML Model Performance
| Model                | Accuracy | ROC-AUC |
|----------------------|----------|---------|
| Logistic Regression  | 0.801    | 0.857   |
| Random Forest (400)  | 0.822    | 0.898   |

### Segmentation (KMeans, k=3)
1. **Cluster A:** Coaching-heavy, low MH → needs advanced practice.  
2. **Cluster B:** Coaching-heavy, high MH → needs stress support, mentor check-ins.  
3. **Cluster C:** No coaching → affordability & access focus.  

---

## 🚀 Recommendations

- **Hybrid GTM Strategy:**  
  - ₹200–500 micro-bundles (topic packs, weekend doubt clinics).  
  - Offline **micro-centers** at district hubs.  
  - **Lite vernacular app** with offline-first features + parent dashboards.  
  - Peer-pressure and mental wellness support modules.  

- **Recommendation System:**  
  - Uses RF dropout score for risk alerts.  
  - Maps risk → targeted nudges, personalized content, dynamic pricing.  
  - Auto-assigns mentors for high-risk cohorts.  

- **Market Potential:**  
  - Projected **10M+ learner base** in Tier-2/3 cities.  

---

## 📸 Visuals

![Dropout by Tier](fig_dropout_by_tier.png)  
![Heatmap: Mental Health × Tier](fig_heatmap_mental_tier.png)  
![Heatmap: Peer Pressure × Tier](fig_heatmap_peer_tier.png)  
![ROC Curves](fig_roc_curves.png)  
