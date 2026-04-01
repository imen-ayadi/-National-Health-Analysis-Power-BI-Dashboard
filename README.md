# 🏥 National Health Analysis — Power BI Dashboard

> **An end-to-end healthcare analytics project** analyzing 55,500 patient records across 10 top U.S. hospitals (2019–2024), built with Power BI and Excel.

---

## 📊 Project Overview

This project explores national healthcare data to uncover patterns in patient admissions, billing costs, medical conditions, and treatment outcomes — enabling data-driven decisions for hospital management and health policymakers.

**Dataset:** 55,500 patient records | **Period:** May 2019 – May 2024 | **Hospitals:** 10 major U.S. medical centers

---

## 🔍 Key Insights

| Metric | Value |
|---|---|
| 📋 Total Patient Records | 55,500 |
| 🏨 Hospitals Covered | 10 |
| 👨‍⚕️ Unique Doctors | 40,341 |
| 💰 Avg. Billing Amount | $25,539 |
| 📅 Date Range | 2019 – 2024 |
| 🩺 Medical Conditions | 6 (Hypertension, Cancer, Diabetes, Asthma, Obesity, Arthritis) |

---

## 🗂️ Dashboard Pages

### 1. 📍 Hospital Overview
- Geographic distribution of hospitals across the U.S.
- Patient volume by hospital
- Avg. billing cost per facility

### 2. 🧍 Patient Demographics
- Age distribution (range: 13–89, avg: 51.5 years)
- Gender breakdown (Female / Male / Non-binary)
- Blood type distribution

### 3. 🏥 Admissions Analysis
- Admission types: Elective | Urgent | Emergency
- Trends over time (2019–2024)
- Avg. length of stay per condition

### 4. 💊 Medical Conditions & Treatments
- Top 6 conditions by volume
- Medication usage: Ibuprofen, Lipitor, Penicillin, Paracetamol, Aspirin
- Test results breakdown: Normal / Abnormal / Inconclusive

### 5. 💳 Billing & Insurance
- Cost distribution by insurance provider (Medicare, UnitedHealthCare, Aetna, Cigna)
- Billing by admission type and condition
- High-cost outlier detection

---

## 🛠️ Tools & Technologies

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

- **Power BI Desktop** — data modeling, DAX measures, interactive visuals
- **Microsoft Excel** — raw dataset, data dictionary, preprocessing
- **Power Query** — data transformation and cleaning
- **DAX** — calculated columns and KPI measures

---

## 📁 Project Structure

```
National_Health_Analysis/
│
├── 📊 National_Health_Analysis.pbix   # Power BI dashboard file
├── 📋 Healthcare_Analysis_Dataset.xlsx # Source dataset (55,500 records)
└── 📖 README.md                        # Project documentation
```

---

## 📦 Dataset Fields

| Column | Description |
|---|---|
| Patient ID | Unique identifier |
| Age | Patient age (years) |
| Gender | Female / Male / Non-binary |
| Blood Type | A+, B-, O+, etc. |
| Medical Condition | Primary diagnosis |
| Date of Admission | Admission date |
| Doctor | Attending physician |
| Hospital | Facility name |
| Insurance Provider | Payer (Medicare, Aetna, etc.) |
| Billing Amount | Total billed ($) |
| Admission Type | Elective / Urgent / Emergency |
| Discharge Date | Date of discharge |
| Medication | Primary medication |
| Test Results | Normal / Abnormal / Inconclusive |
| Hospital Lat/Lon | Geographic coordinates |

---

## 🚀 Getting Started

1. **Clone the repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/national-health-analysis.git
   ```

2. **Open the dataset**  
   Open `Healthcare_Analysis_Dataset.xlsx` in Excel to explore the raw data.

3. **Open the dashboard**  
   Open `National_Health_Analysis.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).

4. **Refresh the data source**  
   In Power BI → `Home` → `Refresh` — point the source to the local Excel file if needed.

---

## 📸 Dashboard Preview

> *Screenshots of the Power BI report pages*

<!-- Add your screenshots here -->
| Page | Preview |
|---|---|
| Hospital Overview | *<img width="639" height="363" alt="Screenshot_133" src="https://github.com/user-attachments/assets/64f46812-0152-4048-885b-e1db9b81b389" />
* |
| Patient Demographics | *<img width="629" height="358" alt="Screenshot_2" src="https://github.com/user-attachments/assets/e4ce0835-49fd-4b61-b164-a93bf1195b70" />
* |
| Admissions Analysis | *<img width="516" height="288" alt="Screenshot_3" src="https://github.com/user-attachments/assets/786dc497-ae6c-4b8b-9f65-650d6ef91eb7" />
* |
| Medical Conditions | *<img width="639" height="363" alt="Screenshot_133" src="https://github.com/user-attachments/assets/59ad838c-8cbd-4168-abbb-5ccc4caa68d1" />
* |
| Billing & Insurance | *(screenshot)* |

---

## 🤝 Connect

If you found this project useful or have feedback, feel free to connect:

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_PROFILE)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YOUR_USERNAME)

---

*Built with ❤️ for data-driven healthcare insights*
