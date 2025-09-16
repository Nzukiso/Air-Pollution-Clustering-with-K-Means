# Air-Pollution-Clustering-with-K-Means


This project applies **k-means clustering** to an air pollution dataset containing concentrations of SO₂, NO₂, O₃, PM2.5, and PM10.  
The goal is to uncover patterns in pollutant levels and identify regimes of “cleaner” vs “polluted” air quality days.  

---

## 📊 Project Overview
- **Dataset:** Daily air pollutant concentrations (µg/m³).  
- **Methods:**  
  - Descriptive statistics and visualisation  
  - Correlation heatmap  
  - Distribution plots of pollutants  
  - Cluster determination (elbow & silhouette)  
  - K-means clustering (k = 2)  
  - PCA visualisation of clusters  
- **Outputs:** Tables of cluster centroids, plots, and an academic-style report.  

---

## 📂 Repository Structure
- `data/` – input dataset  
- `notebooks/` – Jupyter notebook with full code  
- `results/` – figures, processed results, Excel output  
- `report/` – final written report (PDF)  
- `README.md` – this project overview  
- `requirements.txt` – Python dependencies  

---

## 🚀 How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/airpollution-kmeans-clustering.git
   cd airpollution-kmeans-clustering
