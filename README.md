# 🧪 Lab Analytics Dashboard | Power BI

An interactive **5-page Power BI dashboard** that analyzes a medical laboratory's operations: revenue, branches, turnaround time (TAT), SLA performance, and what all of that does to patient satisfaction.

---

## 📌 Project Overview

The project turns **3,000 lab orders from Jun to Nov 2026** into one clear story: where the money comes from, where the queue breaks, and what the delay actually costs in satisfaction.

The analysis covers:

- 💰 Net revenue per month, category and branch
- 🏥 Branch performance across 4 sites in 3 cities
- 🧪 Turnaround time per test, actual vs expected
- ⏱️ SLA: on-time delivery and delayed orders
- ⭐ Satisfaction distribution and the cost of a delay
- 🎯 Critical results, home visits and discounting

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI**
- **DAX** (measures that generate the HTML/CSS visuals)
- **HTML + CSS inside Power BI** (every page is a coded visual, no native charts)
- **Data Modeling** (orders fact table + branch, test and date dimensions)
- **Data Visualization** (dark medical theme, custom tooltips, navigation sidebar)

---

## 🧱 Data Model

| Item | Detail |
|---|---|
| Orders | 3,000 lab orders, Jun - Nov 2026 |
| Branches | 4 sites: El Sheikh Zayed and El Sultan Hussein (Ismailia), El Gomhouria (Port Said), El Arbaeen (Suez) |
| Tests | 10 tests grouped into 6 categories |
| Revenue | Net revenue in EGP, after discount (average discount 13.9%) |
| TAT | Expected TAT and actual TAT per order, in hours |
| SLA rule | An order is late when actual TAT exceeds expected TAT by more than 15% |
| Satisfaction | Order-level rating from 2 to 5 stars |
| Flags | Critical result, home visit, visit type |

---

## 📊 Dashboard Structure

```text
Lab Analytics
│
├── 0. Landing
│   ├── Full-bleed animated intro
│   ├── 3 KPI cards (Revenue, Orders, On-Time Delivery)
│   └── Hexagonal START button
├── 1. Overview
│   ├── 5 KPIs with month-over-month arrows
│   ├── Net Revenue by Month
│   ├── Orders by Test Category
│   ├── On-Time Delivery by Branch
│   └── Service Snapshot
├── 2. Branches
│   ├── 4 branch cards
│   ├── Net Revenue by Branch
│   ├── On-Time Delivery by Branch
│   └── Branch Detail table
├── 3. Tests & TAT
│   ├── 5 KPIs
│   ├── Turnaround: Actual vs Expected
│   ├── On-Time Delivery by Test
│   └── TAT by Test Category table
├── 4. Quality
│   ├── 5 KPIs
│   ├── Satisfaction Distribution
│   ├── The Cost of a Delay
│   └── Quality by Branch table
└── 5. Insights
    ├── Headline finding
    ├── 4 supporting cards
    └── What to do next
```

Every page carries the same sidebar navigation and the same four native slicers: **Month, Branch, Test Category, Visit Type**.

---

## 🖼️ Dashboard Preview

### 🏠 Landing
![Landing](01-landing.jpg)

### 📈 Overview
![Overview](02-overview.jpg)

### 🏥 Branches
![Branches](03-branches.jpg)

### 🧪 Tests & TAT
![Tests and TAT](04-tests-tat.jpg)

### ⭐ Quality
![Quality](05-quality.jpg)

### 🎯 Insights
![Insights](06-insights.jpg)

---

## 💡 Key Insights

Organized along the **Data Storytelling Arc**:

1. **Setting:** 3,000 orders, 1,480 patients, **757,127 EGP** net revenue, 4 branches and 10 tests over 6 months.
2. **Rising points:**
   - Only **65.3%** of orders hit the SLA, so **1,040 orders (34.7%)** were late.
   - Average TAT is **7.7h against 7.3h expected**, a gap of +0.4h per order.
   - On-time orders score **4.76** stars; delayed orders score **2.87**, a gap of **1.89 stars**.
   - **Biochemistry** alone brings **362,627 EGP, 48% of revenue**.
   - **Clinical Pathology** is the weakest queue: **49.1% late** even though its expected TAT is only 2h.
   - Revenue is steady at **116K - 132K EGP per month**, peaking in October.
3. **Aha moment:** the delay is a **satisfaction problem, not just an operations one**, and it is **not one bad branch**. All four sites sit between **33.3% and 36.8% late** and score **4.09 - 4.12** stars, so the cause is the shared process, not a single team.
4. **Next steps:**
   - **Recover the late orders.** A follow-up on the 1,040 delayed orders is the cheapest quality win available: each one costs almost two stars.
   - **Fix Clinical Pathology first.** It misses most often with the shortest expected TAT, so the delay sits in the queue, not in the test.
   - **Treat the SLA as one process.** One network-wide fix lifts all four branches instead of one site.
   - **Watch the long tests.** Vitamin D (24.5h) and hormones (12.4h) set the ceiling on total TAT.

---

## ⚠️ Limitations

- The extract covers **Jun - Nov 2026 only** (6 months, 3,000 orders), so seasonality is not captured.
- The SLA depends on the **15% tolerance rule** over expected TAT. Changing that rule changes every on-time number in the report.
- Satisfaction is **order-level**: there is no patient-level view across multiple visits.
- Branch satisfaction differs by only **0.03 stars**, so branches cannot be ranked on satisfaction; the difference is not meaningful.
- Pages are **HTML/CSS visuals driven by DAX**. JavaScript does not run inside the Power BI HTML visual, so animations are CSS-only and charts are CSS bars with CSS tooltips.

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `Lab_Analytics.pbix` | Power BI report (the dashboard file) |
| `Lab_Intro_HTML_DAX.txt` | DAX measure for the landing page |
| `Lab_Overview_HTML_DAX.txt` | DAX measure for the Overview page |
| `Lab_Branches_HTML_DAX.txt` | DAX measure for the Branches page |
| `Lab_Tests_HTML_DAX.txt` | DAX measure for the Tests & TAT page |
| `Lab_Quality_HTML_DAX.txt` | DAX measure for the Quality page |
| `Lab_Insights_HTML_DAX.txt` | DAX measure for the Insights page |
| `01-landing.jpg` ... `06-insights.jpg` | Dashboard images (repo root) |

---

## 🎓 Skills Demonstrated

- Data modeling for an operations dataset
- DAX measures and KPI design
- Building full dashboard pages in HTML/CSS inside Power BI
- Interactive navigation and slicer-driven filtering
- SLA design and turnaround-time analysis
- Data storytelling and business recommendations

---

## 👨‍💻 Author

**Mohamed Salem**

Data Analyst | Power BI | SQL | Excel

This project is part of my practical **Data Analytics** work, focused on data preparation, analysis, visualization, and business intelligence.

---

⭐ **If you find this project useful, feel free to star the repository.**
