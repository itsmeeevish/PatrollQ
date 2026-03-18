# PatrolIQ - Smart Safety Analytics Platform

## Overview
PatrolIQ is a machine learning-based urban safety intelligence platform designed to analyze large-scale crime data from Chicago and generate actionable insights for law enforcement and city administrators.

The project uses **unsupervised learning techniques** such as **K-Means**, **DBSCAN**, **Hierarchical Clustering**, **PCA**, and **t-SNE/UMAP** to identify crime hotspots, uncover temporal crime patterns, and simplify high-dimensional crime data for visualization.

This platform helps answer important questions such as:
- Where should police patrol tonight?
- Which neighborhoods need more resources?
- At what time do crimes occur most frequently?
- What geographic areas show high-risk crime concentration?

---

## Problem Statement
Urban areas generate massive crime datasets, but deriving immediate and actionable insights from them is challenging. This project focuses on analyzing Chicago crime records to:
- Detect geographic crime hotspots
- Understand time-based crime behavior
- Improve police patrol planning
- Support evidence-based public safety decisions

---

## Domain
**Public Safety and Urban Analytics**

---

## Skills & Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn, Plotly
- Scikit-learn
- Unsupervised Learning
- K-Means Clustering
- DBSCAN
- Hierarchical Clustering
- PCA
- t-SNE / UMAP
- Geographic Data Analysis
- Streamlit
- MLflow
- Git & GitHub

---

## Business Use Cases

### Police Departments
- Optimize patrol allocation
- Identify high-risk areas
- Support proactive crime prevention
- Improve emergency response planning

### City Administration
- Support urban safety planning
- Improve surveillance and infrastructure placement
- Justify safety budget allocation
- Monitor district-level crime trends

### Emergency Response Systems
- Prioritize emergency calls based on risk areas
- Improve deployment of ambulance/fire/police services
- Enhance situational awareness

---

## Dataset
**Dataset Name:** Chicago Crime Dataset  
**Source:** Chicago Data Portal - Crimes 2001 to Present  
**Scale:**
- Full dataset: 7.8 million+ records
- Sample used: 500,000 records
- Crime categories: 33 types
- Features: 22 input variables + engineered features

### Important Features
- Primary Type
- Description
- Location Description
- Date
- Latitude, Longitude
- District, Ward, Community Area
- Arrest
- Domestic

### Engineered Features
- Hour
- Day_of_Week
- Month
- Season
- Is_Weekend
- Crime_Severity_Score

---

## Project Objectives
- Perform large-scale crime data preprocessing
- Conduct exploratory data analysis
- Build geographic hotspot clustering models
- Build temporal crime pattern clustering
- Apply dimensionality reduction for visualization
- Track experiments using MLflow
- Build and deploy an interactive Streamlit app

---

## Project Workflow

1. **Data Acquisition**
   - Download crime dataset
   - Sample recent records
   - Validate and clean data

2. **Data Preprocessing**
   - Handle missing values
   - Parse datetime columns
   - Extract temporal features
   - Prepare geographic coordinates

3. **Exploratory Data Analysis**
   - Crime frequency analysis
   - Geographic distribution analysis
   - Temporal trend analysis
   - Arrest and domestic incident analysis

4. **Feature Engineering**
   - Temporal features
   - Geographic bins/clusters
   - Crime severity score
   - Encoding of categorical columns

5. **Clustering Analysis**
   - K-Means
   - DBSCAN
   - Hierarchical Clustering

6. **Dimensionality Reduction**
   - PCA
   - t-SNE / UMAP

7. **Experiment Tracking**
   - MLflow logging
   - Parameter tracking
   - Model comparison

8. **Application Development**
   - Streamlit dashboard
   - Interactive maps and visualizations

9. **Deployment**
   - Streamlit Cloud deployment
   - GitHub integration

---

## Machine Learning Techniques Used

### Clustering Algorithms
- **K-Means Clustering**
  - Used to identify distinct crime hotspot zones

- **DBSCAN**
  - Used to detect dense crime clusters and remove outliers

- **Hierarchical Clustering**
  - Used for nested area-level hotspot analysis

### Dimensionality Reduction
- **PCA**
  - Reduces feature dimensionality
  - Explains major variance-driving features

- **t-SNE / UMAP**
  - Creates low-dimensional visual representations of crime patterns

---

## Evaluation Metrics
The clustering models are evaluated using:
- Silhouette Score
- Davies-Bouldin Index
- Elbow Method

Dimensionality reduction is evaluated using:
- Explained Variance Ratio
- Visual separability of clusters

---

## Expected Outcomes
- Identification of 5–10 major crime hotspot zones
- Discovery of time-based crime behavior clusters
- Visualization of crime concentration areas on maps
- Lower-dimensional representation of complex crime patterns
- Interactive dashboard for crime intelligence

---

## Project Structure
```bash
PatrolIQ/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_clustering.ipynb
│   └── 05_dimensionality_reduction.ipynb
│
├── src/
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── clustering.py
│   ├── dimensionality_reduction.py
│   └── utils.py
│
├── app/
│   └── streamlit_app.py
│
├── mlruns/
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation

### Clone the Repository
```bash
git clone https://github.com/your-username/PatrolIQ.git
cd PatrolIQ
```

### Create Virtual Environment
```bash
python -m venv venv
```

### Activate Environment
**Windows**
```bash
venv\Scripts\activate
```

**Mac/Linux**
```bash
source venv/bin/activate
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

---

## Run the Project

### Run Jupyter Notebooks
```bash
jupyter notebook
```

### Run Streamlit App
```bash
streamlit run app/streamlit_app.py
```

### Run MLflow UI
```bash
mlflow ui
```

---

## Sample Visualizations
- Crime type distribution charts
- Geographic hotspot maps
- Hourly and monthly crime trend plots
- PCA scatter plots
- t-SNE cluster visualizations
- Cluster-wise crime analysis dashboards

---

## Deployment
The project can be deployed using:
- **Streamlit Cloud**
- GitHub integration for CI/CD

---

## Deliverables
- Cleaned and processed crime dataset sample
- EDA notebook
- Clustering models
- Dimensionality reduction results
- MLflow experiment logs
- Streamlit dashboard
- Deployment link

---

## Future Improvements
- Add real-time crime data ingestion
- Integrate predictive crime forecasting models
- Add district-wise recommendation engine
- Enhance map-based analytics with Folium/Kepler.gl
- Add user authentication for police/admin dashboards

---

## Conclusion
PatrolIQ transforms raw crime records into meaningful intelligence using machine learning and data visualization. It helps law enforcement agencies make smarter, faster, and evidence-based decisions for safer cities.

---

## Author
**Your Name**

If you like this project, give it a ⭐ on GitHub.
