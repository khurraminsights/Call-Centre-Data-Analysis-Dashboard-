#  Excel Project: Call Center Data Analysis Dashboard - Portfolio Project

![call centre data analysis excel project](https://github.com/user-attachments/assets/f642e03e-1ceb-4ebd-bd9c-0f183eaf7cb4)


#  Call Centre Data Analysis Dashboard

> **Role:** Data Analyst | **Tools:** Excel · SQL · Power BI | **Domain:** Telecom · Call Centre Analytics · Revenue Optimization

---

##  Project Overview

Analyzed **532 call centre interactions** generating **₹96,623 in daily revenue** to uncover gender-based ticket size gaps, agent performance differences, and time-of-day revenue patterns. The analysis identifies a **₹18K daily revenue opportunity** through targeted upsell flow redesign — without a single extra rupee in ad spend.

> *"Every call is a revenue moment. By closing the female-caller value gap and scaling F05's script, we turn 532 daily calls into ₹110K revenue — without hitting the ad budget."*

---

##  Business Problem

The call centre had no structured analytics to answer:

- Why do **male callers generate 3× higher ticket size** than female callers?
- Which **agents are consistently outperforming** and what can be replicated?
- Which **time slots generate peak revenue** and where should upsell effort be concentrated?
- How can **female caller conversion** be improved without increasing call volume?
- What is the **CSAT gap vs target** and how does it correlate with revenue per call?

---

## 📊 Data Foundation

| Metric | Value |
|---|---|
| Total Calls Analyzed | 532 |
| Male Callers | 326 (61%) |
| Female Callers | 206 (39%) |
| Unique Agents | 5 (F01–F05) |
| Unique CSRs | 3 (C001–C003) |
| Total Revenue | ₹96,623 |
| Avg Call Ticket | ₹181.6 |
| Current CSAT | 4.0 / 5.0 |

---

##  North-Star Targets

| Metric | Current | 30-Day Target |
|---|---|---|
| Total Revenue | ₹96,623 | ₹110,000 |
| Avg Call Ticket | ₹181.6 | ₹200 |
| Female Caller Share | 38% | ≥ 45% |
| CSAT Score | 4.0 / 5.0 | 4.3 / 5.0 |

---

## 🔍 Key Findings

### ACT 1 — Caller Demographics

| Gender | Calls | Avg Ticket (₹) | CSAT | Revenue |
|---|---|---|---|---|
| Male | 326 | ₹297 | 4.1 | ₹96,623 |
| Female | 206 | ₹89 | 3.8 | ₹18,334 |

- **Female callers are volume-heavy but value-light** — avg ticket is 3.3× lower than male callers
- Female CSAT is also 0.3 points lower — dissatisfaction and low conversion are linked
- **Root cause:** Female callers skew toward OTT and Mobile Recharge — lower-value categories with no bundle upsell currently offered

### ACT 2 — Agent Performance

| Agent | Calls | Revenue | Avg Ticket (₹) | CSAT |
|---|---|---|---|---|
| F01 | 130 | ₹8,985 | ₹69 | 3.9 |
| F02 | 120 | ₹6,890 | ₹57 | 4.0 |
| F03 | 110 | ₹7,490 | ₹68 | 4.2 |
| F04 | 100 | ₹5,242 | ₹52 | 3.8 |
| **F05** | **72** | **₹7,747** | **₹108** | **4.1** |

- **F05 converts 2× higher ticket with fewer calls** — their script and approach must be replicated
- F04 has the lowest ticket AND CSAT — highest priority for coaching intervention
- F03 has the best CSAT (4.2) but moderate ticket — opportunity to combine F03 satisfaction approach with F05 upsell technique

### ACT 3 — CSR vs Revenue Correlation

| CSR | Calls | Revenue | CSAT | Revenue/Call |
|---|---|---|---|---|
| C001 | 180 | ₹23,007 | 4.2 | ₹128 |
| C002 | 200 | ₹26,623 | 4.0 | ₹133 |
| C003 | 152 | ₹21,327 | 3.9 | ₹140 |

- **C003 generates the highest revenue per call (₹140)** despite lowest call volume
- Revenue per call is a better performance metric than total calls handled

### Time-of-Day Revenue Heat Map

| Time Slot | Calls | Revenue | Avg Ticket |
|---|---|---|---|
| 09:00–12:00 | 150 | ₹28,000 | ₹187 |
| **12:00–16:00** | **180** | **₹35,000** | **₹194** |
| 16:00–20:00 | 202 | ₹33,000 | ₹163 |

- **12:00–16:00 is the peak revenue window** — highest avg ticket AND highest volume
- Upsell scripts should be at maximum strength during this slot
- Evening slot (16–20) has most calls but lowest avg ticket — conversion efficiency drops

### Product Category Split

| Category | Revenue Share | Female % |
|---|---|---|
| Broadband | 45% | 28% |
| OTT Bundle | 30% | 52% |
| Mobile Recharge | 15% | 60% |

- **Female callers dominate OTT and Mobile Recharge** — bundle upsell opportunity is clear
- Broadband (highest revenue share) has only 28% female callers — significant conversion gap

---

##  Recommendations — 30-Day OKRs

| # | Action | Owner | Metric | Target |
|---|---|---|---|---|
| 1 | Female caller upsell flow — OTT + Broadband bundle | Sales Trainer | Female Avg Ticket | ₹89 → ₹140 |
| 2 | Shadow F05 script across F01–F04 | QA Lead | Team Avg Ticket | ₹181 → ₹200 |
| 3 | Live CSAT pop-up post-call | Tech Team | CSAT Score | 4.0 → 4.3 |
| 4 | Incentive tweak: +₹20 per ₹200+ ticket | HR | Revenue per Agent | +12% |
| 5 | A/B test callback for dropped female calls | Ops | Conversion Rate | +5 pp |

**Projected 30-day revenue impact: ₹96,623 → ₹110,000 per day**

---

##  SQL Cheat-Sheet

### 1. Gender-Wise Revenue Analysis
```sql
SELECT
    Gender,
    COUNT(*)              AS Total_Calls,
    SUM(Revenue)          AS Total_Revenue,
    ROUND(AVG(Revenue),0) AS Avg_Ticket
FROM CallCentre
GROUP BY Gender;
```

### 2. Agent Performance Ranking
```sql
SELECT
    AgentID,
    COUNT(*)              AS Calls_Handled,
    SUM(Revenue)          AS Total_Revenue,
    ROUND(AVG(Revenue),0) AS Avg_Ticket,
    ROUND(AVG(CSAT),2)    AS Avg_CSAT
FROM CallCentre
GROUP BY AgentID
ORDER BY Avg_Ticket DESC;
```

### 3. Time-of-Day Revenue Breakdown
```sql
SELECT
    CASE
        WHEN DATEPART(HOUR, CallTime) BETWEEN 9  AND 11 THEN '09-12'
        WHEN DATEPART(HOUR, CallTime) BETWEEN 12 AND 15 THEN '12-16'
        WHEN DATEPART(HOUR, CallTime) BETWEEN 16 AND 19 THEN '16-20'
    END AS Time_Slot,
    COUNT(*)              AS Total_Calls,
    SUM(Revenue)          AS Total_Revenue,
    ROUND(AVG(Revenue),0) AS Avg_Ticket
FROM CallCentre
GROUP BY
    CASE
        WHEN DATEPART(HOUR, CallTime) BETWEEN 9  AND 11 THEN '09-12'
        WHEN DATEPART(HOUR, CallTime) BETWEEN 12 AND 15 THEN '12-16'
        WHEN DATEPART(HOUR, CallTime) BETWEEN 16 AND 19 THEN '16-20'
    END;
```

---

##  Technical Approach

### Excel
- **Pivot Tables** for gender, agent, and time-slot aggregation
- **Dynamic charts** for revenue distribution and CSAT comparison
- **Conditional formatting** for quick agent performance flagging
- **Slicers** for interactive filtering by gender, agent, and time slot

### SQL
- **Aggregations** — SUM, AVG, COUNT for revenue, ticket, and CSAT by segment
- **GROUP BY** — multi-dimensional analysis across gender, agent, CSR, and time
- **CASE WHEN** — time slot bucketing and category classification

---

## Repository Structure
```
📂 Call-Centre-Data-Analysis-Dashboard
├── 📊 CallCentre_Dashboard.xlsx        — Interactive Excel dashboard
├── 📄 CallCentre_Analysis.sql          — SQL query scripts
├── 🖼️  Call Centre Data Analysis Excel Project.jpg — Dashboard preview
└── 📄 README.md                        — Project documentation
```

---


---

##  About

**Khurram Naveed** — Data Analyst specializing in SQL, Power BI, Excel, and business intelligence.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/khurramnaveed3233)
[![GitHub](https://img.shields.io/badge/GitHub-Portfolio-black?logo=github)](https://github.com/Khurramnaveed3233)
[![Email](https://img.shields.io/badge/Email-Contact-red?logo=gmail)](mailto:khurramnaveed4545@gmail.com)

---

>  *This project proves that revenue growth doesn't always require more budget — sometimes it just requires better data. By analyzing 532 calls and identifying a script replication opportunity, this analysis unlocks ₹18K in daily incremental revenue without a single extra marketing rupee.*
