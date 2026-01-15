
# RoboTaxi Prediction Subsystem – Disengagement Analytics

This repository demonstrates an end-to-end analysis workflow for RoboTaxi disengagement data, focusing on the **Prediction subsystem**. The project includes data analysis, anomaly detection, visualization, and automated root-cause analysis.

---

## **Project Overview**

Autonomous vehicles generate massive telemetry data. Prediction subsystem failures can lead to disengagements. This project aimed to:

- Identify prediction confidence drops and trajectory inconsistencies.
- Analyze scenario-level failure patterns.
- Build dashboards for monitoring and operational insights.
- Automate investigation reports using Generative AI / LLMs.

---

## **Repository Structure**

- `data/` – Sample telemetry and disengagement datasets.
- `notebooks/` – Jupyter notebooks for EDA, ML analysis, and dashboards.
- `scripts/` – Python scripts for data pipelines, anomaly detection, clustering, and automated reporting.
- `dashboards/` – Power BI & Looker dashboards.
- `docs/` – Project documentation, RCA templates.
- `requirements.txt` – Python dependencies.

---

## **Key Steps in the Project**

### **1. Data Collection & Preprocessing**
- Collected multi-modal telemetry and disengagement data (camera, lidar, radar, system logs).
- Cleaned and structured data for SQL-based analysis.
- Created scenario features for ML analysis.

### **2. Exploratory Data Analysis**
- Analyzed disengagement frequency by scenario, location, and time.
- Investigated prediction confidence drops and trajectory deviations.
- Used Python (Pandas, NumPy, Matplotlib, Seaborn) for visualization.

### **3. Machine Learning & Pattern Detection**
- Applied anomaly detection to identify unusual prediction patterns.
- Clustered recurring failure modes to identify common root causes.
- Leveraged ML outputs to prioritize high-risk scenarios.

### **4. Dashboarding & Monitoring**
- Built interactive **Power BI** dashboards to monitor prediction disengagement metrics.
- Developed **Looker** dashboards for operational KPIs.
- Visualized trends, anomalies, and scenario-level failure patterns.

### **5. Automation with Generative AI / LLMs**
- Generated automated investigation summaries.
- Grouped similar prediction failures using LLM-based text analysis.
- Reduced RCA turnaround time by ~30%.

### **6. RCA Workflows**
- Developed SQL-driven analytics pipelines for historical trend analysis.
- Standardized **JIRA-linked RCA templates** for tracking investigations.

---

## **Usage**

1. Clone the repository:
```bash
git clone https://github.com/yourusername/RoboTaxi-Prediction-Analytics.git

