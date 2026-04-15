# Hospital Emergency Room Dashboard 🏥

![Dashboard Preview](WhatsApp%20Image%202026-04-08%20at%2012.31.16%20PM.jpeg)

## 📌 Project Overview
This Power BI project provides a comprehensive analysis of emergency room (ER) operations in a hospital. The dashboard enables stakeholders to monitor key metrics, identify trends, and make data-driven decisions to improve patient flow, reduce wait times, and enhance overall service quality.

The solution consists of **four interactive dashboards**:
1. **Monthly View** – Month-by-month monitoring of ER performance.
2. **Consolidated View** – Aggregated metrics over a custom date range.
3. **Patient Details** – Granular patient-level data for in-depth analysis.
4. **Key Takeaways** – Summarised insights and actionable recommendations.

## 🎯 Business Requirements
- **Number of Patients**: Daily patient count with sparkline trends.
- **Average Wait Time**: Daily average wait time with trend analysis.
- **Patient Satisfaction Score**: Daily satisfaction score trends.
- **Number of Patients Referred**: Referral counts to departments.

KPIs are designed to highlight operational efficiency and areas for improvement.

## 📊 Dashboard Features

### Dashboard 1: Monthly View
- Patient admission status (admitted vs. not admitted)
- Patient age distribution (10‑year intervals)
- Department referrals breakdown
- Timeliness (% seen within 30 minutes)
- Gender and racial demographics
- Hourly and daily patient volume

### Dashboard 2: Consolidated View
- Same metrics as Monthly View but aggregated over a user‑selected date range.
- Ideal for quarterly or custom period reviews.

### Dashboard 3: Patient Details
- Detailed grid with: Patient ID, Full Name, Gender, Age, Admission Date, Race, Wait Time, Department Referral, Admission Status.

### Dashboard 4: Key Takeaways
- Descriptive analysis of each metric and visualisation.
- Patterns, anomalies, and operational recommendations.

## 📁 Data Source
The dashboard is powered by **`Hospital ER_Data.csv`**, which contains over 9,000 patient records.  
Key columns include:
- Patient ID, Admission Date, Patient Demographics (Age, Gender, Race)
- Department Referral, Admission Flag, Satisfaction Score, Wait Time

*Note: The data is synthetically generated for demonstration purposes.*

## 🛠️ How to Use the Dashboard
1. **Download and install** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Clone or download this repository.
3. Open the `.pbix` file (e.g., `Hospital_ER_Dashboard.pbix`) with Power BI Desktop.
4. Interact with the visuals – use slicers, date filters, and cross‑highlighting.
5. Publish to Power BI Service (optional) for sharing online.

## 📂 Repository Structure
