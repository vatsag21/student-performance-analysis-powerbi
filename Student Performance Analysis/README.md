# 📊 Student Performance Analysis Dashboard (Power BI)

## 📌 Project Overview

This project is an end-to-end Power BI analytical solution designed to evaluate student academic performance, attendance trends, engagement levels, and comparative class benchmarks.

A sanitized portfolio version is shared to maintain data confidentiality.

---

## 🏗 Data Model Architecture

The solution follows a star-schema inspired multi-fact model.

### Fact Tables
- Marks
- Attendance
- Awards
- Certificates
- Posts (Engagement tracking)

### Dimension Tables
- Users
- DateTable
- Academic Quarter
- Assessment Quarter Map
- Clubs
- Communities

Relationships were built using:
- Email (Student Key)
- Date
- Quarter Mapping logic

---

## 📈 Key KPIs & Metrics (DAX Driven)

- Attendance %
- Attendance Delta %
- Avg Marks %
- Class Avg Marks %
- Marks Gap
- Student Percentile
- Student Avg Rank
- Performance Insight
- Engagement Score
- Best Subject %
- Lowest Subject %
- Awards Delta %
- Certificates Delta %
- Monthly Engagement

Advanced DAX functions used:
- CALCULATE
- FILTER
- RANKX
- DIVIDE
- ALL
- Context transition techniques

---

## 📊 Dashboard Pages

### 1️⃣ Summary Dashboard
- Performance gap analysis
- Quarterly trends
- Awards & certificates distribution

### 2️⃣ Student Analysis
- Individual performance tracking
- Subject-wise comparison
- Attendance breakdown
- Engagement analytics

### 3️⃣ Comparison Chart
- Student vs Class benchmarking
- Delta percentage tracking
- Academic evaluation by subject

---

## 🛠 Technical Stack

- Power BI Desktop
- DAX (Advanced Measures)
- Power Query (M transformations)
- Star Schema Modeling
- Comparative Analytics
- Data Cleaning & Transformation

---

## 🔐 Note on Data Privacy

This repository contains a sanitized version of the project with dummy data and anonymized entities to preserve confidentiality of the original production implementation.

---

## 🚀 How to Use

1. Download the `.pbix` file
2. Open in Power BI Desktop
3. Refresh dataset if needed
4. Explore interactive dashboards