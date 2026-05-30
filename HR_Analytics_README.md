# 👥 HR Insights & Trends Dashboard — Power BI

> An interactive Power BI dashboard analyzing employee attrition patterns across demographics, job roles, salary bands, and tenure — helping HR teams identify retention risks and make data-driven workforce decisions.

![Dashboard Preview](dashboard_preview.png)

---

## 📌 Project Overview

Employee attrition is one of the costliest challenges for any organization. This project builds a comprehensive **HR Analytics Dashboard** that surfaces the *who*, *when*, and *why* behind employee exits — enabling HR leaders and management to act before talent walks out the door.

The dashboard answers critical workforce questions:
- Which age groups and job roles are leaving the most?
- Does salary influence attrition?
- At what point in an employee's tenure is attrition highest?
- How does attrition differ across education backgrounds and gender?

---

## 🎯 Business Problem

HR teams often track attrition reactively — only noticing trends after significant talent loss has already occurred. This dashboard shifts that approach by delivering **proactive, visual insight** into attrition drivers, enabling targeted retention strategies before problems escalate.

---

## 📊 Dashboard Highlights

### 🔢 Key Performance Indicators (KPIs)

| Metric | Value |
|--------|-------|
| Total Employees | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.1% |
| Average Age | 37 years |
| Average Monthly Income | $6.5K |
| Average Years in Company | 7.01 years |

---

### 🎓 Attrition by Education

| Education Field | Attrition Share |
|----------------|----------------|
| Life Sciences | 38% |
| Medical | 27% |
| Marketing | 15% |
| Technical Degree | 14% |
| Other | 5% |

> 💡 Life Sciences and Medical together account for **65% of all attrition** — a key signal for targeted retention programs.

---

### 👶 Attrition by Age Group

| Age Group | Attrition Count |
|-----------|----------------|
| 26–35 | 116 (highest) |
| 18–25 | 44 |
| 36–45 | 43 |
| 46–55 | 26 |
| 55+ | 8 |

> 💡 The **26–35 age group** accounts for nearly half of all attrition — this is the prime career-growth window where employees are most likely to switch for better opportunities.

---

### 💼 Attrition by Job Role

| Job Role | Attrition Count |
|----------|----------------|
| Laboratory Technician | 62 |
| Sales Executive | 57 |
| Research Scientist | 47 |
| Sales Representative | 33 |
| Human Resources | 12 |
| Manager | 5 |
| Research Director | 2 |

---

### 💰 Attrition by Salary Slab

| Salary Range | Attrition Count |
|-------------|----------------|
| Up to $5K | 163 |
| $5K – $10K | 49 |
| $10K – $15K | 20 |
| $15K+ | 5 |

> 💡 **69% of attrition** happens among employees earning under $5K/month — a strong indicator that compensation is a primary driver of employee exits.

---

### 📅 Employee Attrition Trend Over Years of Service

Attrition peaks sharply at **Year 1 (59 employees)**, drops mid-tenure, then shows a secondary spike around **Year 5**. Employees are most vulnerable in their first year — pointing to onboarding and early engagement gaps.

---

### 👨‍👩 Attrition by Gender

| Gender | Attrition Count |
|--------|----------------|
| Male | 140 |
| Female | 79 |

---

### 🏢 Department Filter

Dashboard supports analysis across three departments:
- **Human Resources**
- **Research & Development**
- **Sales**

---

## 🛠️ Tools & Technologies

| Tool | Usage |
|------|-------|
| **Power BI Desktop** | Dashboard design & data visualization |
| **DAX** | KPI calculations, attrition rate measures |
| **Power Query (M)** | Data transformation and cleaning |
| **Excel / CSV** | Source HR dataset preparation |

---

## 💡 Key DAX Measures Used

```dax
-- Attrition Rate
Attrition Rate = DIVIDE([Attrition Count], [Total Employees])

-- Average Monthly Income
Avg Monthly Income = AVERAGE(HR_Data[MonthlyIncome])

-- Average Years in Company
Avg Tenure = AVERAGE(HR_Data[YearsAtCompany])

-- Attrition Count
Attrition Count = CALCULATE(COUNT(HR_Data[Attrition]), HR_Data[Attrition] = "Yes")
```

---

## 📁 Project Structure

```
hr-analytics-dashboard/
│
├── 📂 data/
│   └── hr_employee_data.csv            # Raw HR dataset
│
├── 📂 reports/
│   └── HR_Analytics_Dashboard.pbix     # Power BI report file
│
├── 📂 assets/
│   └── dashboard_preview.png           # Dashboard screenshot
│
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (latest version recommended)

### Steps to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/hr-analytics-dashboard.git
   cd hr-analytics-dashboard
   ```

2. **Open the report**
   - Launch Power BI Desktop
   - Open `reports/HR_Analytics_Dashboard.pbix`

3. **Connect your data** *(if using your own dataset)*
   - Go to **Home → Transform Data**
   - Update the data source path to your local CSV file

4. **Explore the Dashboard**
   - Use the **Department filter** (HR / R&D / Sales) to slice attrition data
   - Hover over charts for detailed tooltips
   - Cross-filter visuals by clicking any chart element

---

## 📈 Business Insights Summary

- 🚨 **16.1% attrition rate** — above the healthy industry benchmark of 10–12%
- 👶 **26–35 age group** drives 49% of all attrition — career growth dissatisfaction is likely
- 💸 **69% of leavers earn under $5K/month** — compensation strategy needs urgent review
- 🔬 **Laboratory Technicians** have the highest role-based attrition (62 employees)
- 📅 **Year 1 is the most critical** — 59 employees left in their first year alone
- 🎓 **Life Sciences graduates** are leaving at the highest rate (38%)

---

## 💼 Skills Demonstrated

`Power BI` `DAX` `Power Query` `HR Analytics` `Attrition Analysis` `Data Modeling` `KPI Dashboard Design` `Workforce Analytics` `People Analytics` `Data Visualization`

---

## 🤝 Contributing

Contributions and feedback are welcome!

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/new-insight`)
3. Commit your changes (`git commit -m 'Add department-level drill-through'`)
4. Push and open a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 📬 Contact

**Chaitanya Ghate**
📧 chaitanyaghate95@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/chaitanyaghate/)

---

> ⭐ If this project helped or inspired you, please give it a star — it helps others find it too!
