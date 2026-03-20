# AIG Actuarial Analyst Job Simulation

![Actuarial](https://img.shields.io/badge/Actuarial-Marine%20Liability-1F4E79?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Forage-FF6B35?style=for-the-badge)
![Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge)
![Date](https://img.shields.io/badge/February-2026-blueviolet?style=for-the-badge)

**Author:** Souvik Mitra  
**Programme:** AIG Specialty Lines Actuarial Team - Job Simulation via Forage  
**Line of Business:** Marine Third-Party Liability Insurance  
**Client (Simulated):** Oceanic Shipping Co.

---

## Overview

This repository contains all deliverables from the **AIG Actuarial Analyst Job Simulation** completed on the Forage platform. The simulation involved working as an actuarial analyst on AIG's Specialty Lines team, analysing Marine Liability insurance claims and developing a pricing model for a simulated client.

The project covers the full actuarial pricing workflow - from raw claims data through exploratory analysis, pure premium calculation, and final pricing assessment - applied to a dataset of 100 Marine Liability insurance claims spanning 2018 to 2023.

---

## What Was Done

### Task 1 - Research and Report Writing
Produced a structured technical report covering:
- Core responsibilities of an actuarial analyst in general insurance (risk assessment, ratemaking, reserving, financial reporting, regulatory compliance)
- Fundamentals of Marine Insurance and Marine Third-Party Liability (TPL) coverage types and perils
- Step-by-step outline of an experience-based pricing methodology for Marine Liability business

### Task 2 - Claims Data Analysis and Pricing Model
Built a complete pricing model in Excel using 100 Marine Liability claims across five claim types:

| Claim Type | Description |
|------------|-------------|
| Environmental Pollution | Oil spills and marine pollution events |
| Damage to Other Vessels | Collisions and vessel damage |
| Cargo Liability | Loss or damage to third-party cargo |
| Collision Liability | Legal liability from vessel collisions |
| Injury to Third Parties | Bodily injury and death claims |

---

## Pricing Methodology

The model follows an **experience-based rating** approach with the following steps:

**1. Data Preparation**
- Computed gross claim amounts (claim incurred + deductible)
- Applied inflation indices by year (2018: 1.2053, 2019: 1.1479, 2020: 1.1038, 2021: 1.0716, 2022: 1.0506, 2023: 1.03)
- Calculated net inflation-adjusted claims net of deductibles
- Capped claims at policy limits
- Flagged attritional claims (under $1M) separately from large losses

**2. Exploratory Data Analysis**
- Identified trends in claim frequency and severity by year, claim type, cause of loss, and location
- Flagged anomalies and outliers, including large individual losses that could distort averages

**3. Pure Premium Calculation**
- Calculated claim frequency per unit of gross tonnage by year
- Calculated average claim severity by year
- Combined frequency and severity to derive a pure premium estimate
- Applied a loading factor for expenses and profit margin

**4. Pricing Assessment Report**
- Produced a final pricing recommendation for Oceanic Shipping Co. for the 2024 policy period
- Documented all assumptions, methodology, and areas of uncertainty

---

## Repository Structure

```
aig-actuarial-job-simulation/
│
├── Actuarial_final_task_AIG.xlsx               # Main pricing model - claims data, EDA,
│                                               # pure premium workings, final report
├── Actuarial_final_task_AIG__2_.xlsx           # Final submitted version of the model
├── AIG_Actuarial_Analyst_Task1_Report.docx     # Task 1 written report
├── AIG_Actuarial_Analyst_Job_Simulation_       # Forage completion summary and
│   on_Forage.odt                              # interview talking points
├── .gitignore
└── README.md
```

---

## Excel Workbook Structure

The main workbook (`Actuarial_final_task_AIG.xlsx`) contains four sheets:

| Sheet | Contents |
|-------|----------|
| **Claims Data** | 100 raw claims with all computed columns (gross amounts, inflation adjustments, caps, flags) |
| **Exploratory Template** | Exploratory data analysis - frequency and severity breakdowns by year and claim type |
| **Pure Premium Work** | Step-by-step pure premium calculation using claim frequency per gross tonnage |
| **AIG Pricing Assessment Report** | Final pricing recommendation for Oceanic Shipping Co. - 2024 policy period |

---

## Key Actuarial Concepts Applied

- **Experience-based rating** - using the client's own claims history to derive the premium
- **Inflation trending** - adjusting historical losses to current cost levels before pricing
- **Loss development** - accounting for claims that are still open or in litigation
- **Attritional vs. large loss separation** - treating claims under $1M differently from shock losses
- **Pure premium** - expected loss cost per unit of exposure (gross tonnage), before expenses
- **Policy limits and deductibles** - capping and netting claims to reflect actual net insurer exposure
- **IBNR/RBNS reserving** - conceptual treatment of claims not yet reported or not yet settled

---

## Skills Demonstrated

- Actuarial data analysis and statistical interpretation
- Insurance pricing methodology (experience rating)
- Excel modelling with structured formula design
- Risk assessment and loss trend analysis
- Technical report writing with assumptions and uncertainty commentary
- Marine Liability insurance domain knowledge

---

## Forage Completion

This simulation was completed as part of the **AIG Specialty Lines Actuarial Team Job Simulation** on [Forage](https://www.theforage.com). It is intended to demonstrate practical actuarial skills in a real-world insurance pricing context.

---

## Disclaimer

This project uses simulated data generated for educational purposes as part of the Forage job simulation programme. It does not contain any real client, claims, or proprietary AIG data.
