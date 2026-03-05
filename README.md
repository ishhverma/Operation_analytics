
# Operation Analytics & Investigating Metric Spike 📊

# 📋 Project Overview
This project focuses on **Operational Analytics**, where business data is analyzed to identify inefficiencies, performance trends, and improvement opportunities.
In this analysis, I investigated **unexpected spikes and changes in key operational metrics** using job review data and user engagement datasets. The objective was to derive **actionable insights that could help improve operational efficiency, user engagement, and product performance**.

# 🎯 Project Objectives
The main goals of this project were:
* Analyze **job review trends and throughput metrics**
* Examine **language distribution across job reviews**
* Detect **data quality issues such as duplicate records**
* Evaluate **user engagement and platform growth trends**
* Study **user retention behavior**
* Analyze **device-based engagement patterns**
* Measure **email campaign performance and effectiveness**

# 🛠️ Tech Stack

| Component        | Technology           | Purpose                           |
| ---------------- | -------------------- | --------------------------------- |
| Database         | MySQL (8.0+)         | Data storage and querying         |
| Development Tool | MySQL Workbench      | Writing and executing SQL queries |
| Platform         | Windows / Linux      | Data analysis environment         |
| Reporting        | Microsoft PowerPoint | Visualization and presentation    |

# 📁 Database Schema

## Case Study 1: Job Data Table

```sql
CREATE TABLE job_data (
    ds DATE,
    job_id INT,
    actor_id INT,
    event VARCHAR(50),
    language VARCHAR(50),
    time_spent INT,
    org VARCHAR(50)
);
```

---

## Case Study 2: User Engagement Tables

### Users Table

```sql
CREATE TABLE users (
    user_id INT,
    created_at DATETIME,
    company_id INT,
    language VARCHAR(50),
    activated_at DATETIME,
    state VARCHAR(50)
);
```

### Events Table

```sql
CREATE TABLE events (
    user_id INT,
    occurred_at DATETIME,
    event_type VARCHAR(100),
    event_name VARCHAR(100),
    location VARCHAR(50),
    device VARCHAR(100),
    user_type INT
);
```

### Email Events Table

```sql
CREATE TABLE email_events (
    user_id INT,
    occurred_at DATETIME,
    action VARCHAR(100),
    user_type INT
);
```

# 📊 Case Study 1: Job Data Analysis
## 1️⃣ Jobs Reviewed Over Time
**Objective:**
Calculate the number of jobs reviewed per hour for each day during **November 2020**.
**Key Insight:**
* Average review rate: **0.04 jobs per hour**
* Data shows limited activity across a short time period.
**Recommendation:**
More data should be collected to improve analysis accuracy.

## 2️⃣ Throughput Analysis
**Objective:**
Calculate the **7-day rolling average throughput** measured in events per second.
**Findings:**
* Throughput range: **0.008 – 0.052 events/sec**
* Rolling average stabilized between **0.028 – 0.035 events/sec**
**Insight:**
System processing capacity appears **stable and consistent**.

## 3️⃣ Language Distribution Analysis

| Language | Percentage |
| -------- | ---------- |
| Persian  | 37.5%      |
| Italian  | 12.5%      |
| Hindi    | 12.5%      |
| French   | 12.5%      |
| English  | 12.5%      |
| Arabic   | 12.5%      |

**Key Insight:**
Persian dominates job review activity, indicating a potential **regional market opportunity**.

## 4️⃣ Duplicate Row Detection
**Finding:**
No duplicate records were identified in the dataset.
**Insight:**
The dataset demonstrates **strong data integrity and quality controls**.

# 📈 Case Study 2: Investigating Metric Spike
## 1️⃣ Weekly User Engagement
**Growth Trend:**
* Week 17: **701 users**
* Week 30: **1,443 users**
**Total Growth:**
**106% increase in weekly engagement**
**Observation:**
Strong growth followed by gradual stabilization.

## 2️⃣ User Growth Analysis

| Metric        | Value                  |
| ------------- | ---------------------- |
| Initial Users | 26 (Week 0 – 2013)     |
| Final Users   | 9,381 (Week 34 – 2014) |
| Growth        | ~36,000%               |

**Insight:**
User acquisition increased significantly, especially during **2014 where growth accelerated 3×**.

## 3️⃣ Weekly Retention Analysis ⚠️
**Critical Finding:**
Users show **zero retention after Week 0 across all cohorts.**
**Implication:**
* Users try the platform once but **do not return**
* Indicates a major **product experience or value issue**
**Priority:**
This problem requires **immediate investigation and resolution**.

## 4️⃣ Device-Based Engagement
**Top Devices (Peak Week – 2014 Week 30)**

| Rank | Device          | Users |
| ---- | --------------- | ----- |
| 1    | MacBook Pro     | 317   |
| 2    | Lenovo ThinkPad | 208   |
| 3    | MacBook Air     | 156   |
| 4    | iPhone 5        | 151   |
| 5    | Dell Inspiron   | 125   |

**Insight:**
Mac users represent the **most active segment**, suggesting focus on **macOS experience optimization**.

## 5️⃣ Email Engagement Analysis

| Metric             | Week 34 | Growth (Week 17-34) |
| ------------------ | ------- | ------------------- |
| Weekly Digest Sent | 4,111   | +353%               |
| Email Opens        | 1,533   | +362%               |
| Clickthroughs      | 493     | +164%               |

**Performance Metrics**
* **Open Rate:** 37.3%
* **Click-Through Rate:** 32.2%
**Insight:**
Email campaigns show strong engagement, but CTR trends should be **closely monitored**.

# 🔑 Key Insights Summary

| Area        | Key Insight                         | Business Impact                    |
| ----------- | ----------------------------------- | ---------------------------------- |
| Throughput  | Stable processing rate              | System capacity is sufficient      |
| Languages   | Persian dominates reviews           | Opportunity for regional targeting |
| User Growth | 9,381 users with strong 2014 growth | Effective acquisition strategy     |
| Retention   | 0% after week 0                     | Critical product engagement issue  |
| Devices     | Mac devices dominate                | Optimize macOS experience          |
| Email       | 37% open rate                       | Strong campaign performance        |

# 💡 Business Recommendations
## Immediate Actions (Next 30 Days)
1. Investigate **low retention** through user feedback and session analysis.
2. Improve **user onboarding flow** to clearly demonstrate product value.
3. Launch **re-engagement campaigns** targeting inactive users.
4. Conduct **A/B testing on email campaigns** to improve CTR.

## Short-Term Strategy (90 Days)
* Build a **structured retention framework**
* Improve **mobile and device-specific user experience**
* Create **localized content for high-engagement regions**
* Personalize emails using **user behavior insights**

## Long-Term Strategy
* Develop a **real-time retention monitoring dashboard**
* Implement **predictive churn models**
* Create **device-specific product roadmaps**
* Scale successful engagement strategies across user segments

# 🎯 Conclusion
The product demonstrates **strong user acquisition** but suffers from **severe retention issues**, creating a classic **"leaky bucket" problem**.
Solving the retention challenge will significantly improve overall product performance. Insights from **device usage patterns and email engagement data** provide clear opportunities for optimization once the retention problem is addressed.

# 👤 Author
**Ishu Verma**
Data Analytics Trainee
Project completed as part of the **Trainity Data Analytics Training Program**
