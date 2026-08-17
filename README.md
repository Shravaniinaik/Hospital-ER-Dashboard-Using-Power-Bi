# 🏥 Hospital ER Dashboard (Power BI)

An interactive, data-driven Business Intelligence (BI) dashboard analyzing hospital Emergency Room (ER) operations from **2021 to 2023**. This project provides actionable insights into patient demographics, admission flows, wait times, and satisfaction scores to help healthcare administrators optimize ER efficiency and patient care.

---

## 📊 Dashboard Overview & KPIs

The Power BI dashboard analyzes approximately **2,000 patient records** and tracks critical Emergency Room performance metrics:

*   **Average Wait Time:** Track and analyze patient wait times in minutes to identify bottlenecks.
*   **Patient Satisfaction:** Average satisfaction rating (on a scale of 1–10) across different demographics.
*   **Admission Rate:** Monitoring the ratio of patients admitted vs. those referred or discharged.
*   **Referral Departments:** Patient flow breakdown across departments like Cardiology, Orthopedics, Gastroenterology, Physiotherapy, and General Practice.

---

## 📂 Project Structure

The repository contains the following files:

*   **`HealthCare Power BI.pbix`** - The primary Power BI template containing the data model, measures, and interactive visualizations.
*   **`Hospital_ER_Dashboard_2021_2023.csv`** - The main patient dataset containing detailed records of ER visits.
*   **`Hospital_ER_Dashboard_2021_2023_Final.xlsx`** - Cleaned and formatted Excel workbook of the dataset.
*   **`DateTable.csv`** - Calendar/date table mapping visits to fiscal/calendar periods for time intelligence calculations.
*   **`Age Sort.csv`** - Custom sorting index for grouping age bands in visualizations.
*   **`Images/`** - UI assets and medical icons used in the dashboard layout.

---

## 🔬 Data Model & Columns

The dataset contains the following attributes:

| Column Name | Type | Description |
| :--- | :--- | :--- |
| `Patient ID` | Text | Unique identifier for each patient |
| `Patient Name` | Text | Anonymized patient names |
| `Visit Date` | DateTime | Timestamp of the ER visit |
| `Age` / `Age Band` | Numeric / Text | Patient age and categorized bands (e.g., `19 & Below`, `20-29`, etc.) |
| `Gender` | Text | Patient gender (`M` / `F`) |
| `Race` | Text | Patient racial demographics |
| `Wait Time (minutes)`| Decimal | Duration spent waiting in the ER |
| `Satisfaction` | Decimal | Patient satisfaction score (1–10 scale) |
| `Department Referral`| Text | Department referred to (e.g., Cardiology, General Practice) |
| `Admission` | Text | Status of the patient (e.g., `Admitted`, `Not Admitted`) |
| `Admin-Flagged Cases`| Text | Flagged cases requiring administrative action |

---

## ⚙️ How to View & Use the Dashboard

1.  **Prerequisites:** Ensure you have [Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/Shravaniinaik/Hospital-ER-Dashboard-Using-Power-Bi.git
    ```
3.  **Open the Dashboard:** Open `HealthCare Power BI.pbix` in Power BI Desktop.
4.  **Refresh Data Sources (Optional):** If the file prompts for data path updates, point the data sources to the local `Hospital_ER_Dashboard_2021_2023.csv` and supporting CSVs in this folder.
