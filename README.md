# HAVI Supply Chain Data Visualization Competition  
**Third OMIS Department Data Visualization Competition – Sponsored by HAVI**  
Northern Illinois University  

🏆 First Place Winner  

---

## Project Overview

This project was developed for the Third OMIS Department Data Visualization Competition sponsored by HAVI’s Global Planning & Analytics team.

The objective was to analyze and visualize a multi-echelon Quick Service Restaurant (QSR) supply chain to identify inefficiencies, demand fluctuations, and optimization opportunities across:

- Suppliers  
- Distribution Centers (DCs)  
- Restaurants  

The final deliverable was an interactive dashboard and a 5-minute executive presentation outlining insights and strategic recommendations.

---

## Business Problem

Quick Service Restaurant supply chains must carefully balance:

- Inventory levels  
- Supplier production  
- Distribution efficiency  
- Restaurant-level demand  
- Waste reduction  

Even small mismatches between supply and demand can create:

- Excess inventory
- Waste
- Increased transportation costs
- Forecast misalignment

This project focused on three key business areas:

1. Inventory Optimization  
2. Supplier Performance  
3. Waste Management  

---

## Data Sources

The competition provided five datasets representing different supply chain stages:

- Daily Supplier Production & Shipments  
- Daily Distribution Center Shipments & Receipts  
- Daily Restaurant Received Orders  
- Daily Restaurant Sales  
- Menu Item Recipe Data  

These datasets were cleaned, integrated, and engineered into a unified analytical model.

---

## Tools & Technologies

### Data Engineering & Metric Creation
- Python (Pandas, NumPy)
- Custom KPI calculations
- Feature engineering for expected usage and overage detection

### Visualization & Storytelling
- Power BI
- Interactive slicers
- Drill-through analysis
- Executive-focused dashboard design

---

## Analytical Approach

### 1️⃣ Inventory Optimization

I calculated expected ingredient usage based on:

- Menu item sales
- Recipe percentage requirements

Then compared expected usage to actual restaurant receipts.

**Key Findings**
- Understocking rate: 0%
- Consistent over-delivery across restaurants

This suggests strong stockout prevention but opportunity for tighter forecast alignment and reduced excess delivery.

---

### 2️⃣ Supplier Performance Analysis

Compared:
- Supplier-reported shipments
- Distribution Center recorded receipts

**Key Findings**
- Several suppliers showed negative shipment gaps  
  (DCs recorded receiving more than reported shipped)

Possible causes:
- Reporting discrepancies  
- Early deliveries  
- Overproduction misalignment  

This analysis identified potential bottlenecks and reconciliation gaps.

---

### 3️⃣ Waste & Overage Analysis

Identified consistent over-delivery by:
- Restaurant
- Product category

Created:
- Overage matrix (restaurant × product)
- Ranked bar chart of most overstocked categories
- KPI card showing total excess volume

**Insight**
While stockouts are avoided, excess inventory accumulation presents waste reduction opportunities.

---

## Dashboard Features

- Dynamic filtering by:
  - Restaurant
  - Supplier
  - Product Category
  - Time
- Interactive drill-down capability
- Clean executive layout aligned with HAVI branding
- KPI summary cards for decision-makers

---

## Business Impact

This project demonstrates the ability to:

- Translate raw operational data into executive insights
- Quantify supply-demand mismatches
- Identify optimization opportunities
- Build decision-support dashboards
- Think across multi-echelon supply chain systems

The dashboard provides HAVI with a framework for:

- Reducing overages
- Improving supplier reconciliation
- Enhancing forecast precision
- Supporting data-driven planning decisions

---

## Competition Details

- Sponsored by HAVI Global Planning & Analytics  
- Judged by HAVI professionals and OMIS faculty  
- Focused on real-world QSR supply chain data  
- Evaluated on:
  - Informativeness & Usability
  - Actionable Insights
  - Creativity & Design  

🏆 Awarded First Place

---

## Repository Structure
