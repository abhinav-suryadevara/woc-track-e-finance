# WOC Track E Finance Consulting Project  
## Investment Performance and Financial Decision Support System

**Course:** IS 3060  
**Project Track:** Track E - Finance  
**Team Members:** Dylan, Aidan, Abhinav, Lars, Trevor  

---

## Executive Summary

WOC needs a more consistent way to evaluate investments across its locations and asset types. Our team analyzed WOC investment data and found that overall performance varies significantly across categories and locations. Without a centralized financial information system, WOC managers may continue investing in assets with weak returns while overlooking stronger opportunities.

Our recommendation is for WOC to implement a centralized financial decision-support system that combines investment cost, revenue, maintenance cost, net profit, and return on investment (ROI) into one shared dashboard. The system is supported by a mobile ROI calculator, database-query skills, cybersecurity controls, and responsible AI governance.

---

## Business Problem

WOC currently needs a clearer process for comparing the performance of investments such as e-bikes, guided-tour vans, high-end skis, and store remodels. Financial information can be difficult to compare across locations, making it harder for managers to identify investments that are profitable, require review, or should not receive additional funding.

The lack of centralized reporting creates three main risks:

1. Managers may invest more money in low-performing assets.
2. High maintenance costs may not be identified quickly enough.
3. Strong-performing asset-location combinations may not receive sufficient attention or investment.

---

## Data Evidence

The project uses a dataset of **400 WOC investments** across Downtown Salt Lake City, Park City, and Sandy.

| Measure | Finding |
|---|---:|
| Total initial investment cost | $10,995,024.51 |
| Total revenue generated | $11,705,746.71 |
| Total maintenance cost | $1,403,408.93 |
| Overall net profit | **-$692,686.74** |
| Worst asset category | Guided Tour Vans: **-$634,110.77** |
| Second-worst asset category | Store Remodels: **-$404,915.02** |
| Best asset category | High-End Skis: **+$399,834.40** |
| Weakest location | Sandy: **-$492,724.49** |

These findings show that WOC should not evaluate all investments in the same way. Performance depends on both the asset type and location.

---

## Recommendation

> **WOC should implement a centralized financial information system with dashboard reporting, an ROI calculator, and automated alerts so managers can reduce avoidable losses and prioritize stronger investment opportunities.**

The proposed system includes:

- A shared database for investment, revenue, maintenance-cost, profit, and ROI data.
- A Tableau dashboard for comparing financial performance by asset type and location.
- A mobile ROI calculator for quickly evaluating proposed investments.
- Automated alerts for negative ROI, low net profit, or unusually high maintenance costs.
- Manager review before any investment decision is finalized.

---

## Expected Business Impact

The proposed system will help WOC:

- Make investment decisions using consistent financial evidence.
- Identify underperforming assets earlier.
- Reduce avoidable spending on low-return investments.
- Prioritize profitable asset-location combinations.
- Improve communication between managers across WOC locations.

---

## Repository Navigation

| Folder | Course Artifact | Contribution to the WOC Recommendation |
|---|---|---|
| [`data`](data) | WOC Track E Finance dataset | Provides the source data for the analysis. |
| [`lab-2-tableau-bi-data-visualization`](lab-2-tableau-bi-data-visualization) | Tableau dashboard | Visualizes ROI, net profit, revenue, maintenance cost, asset type, and location findings. |
| [`lab-3-mobile-app-thunkable`](lab-3-mobile-app-thunkable) | WOC ROI Calculator | Demonstrates a mobile tool for evaluating a potential investment. |
| [`lab-4-ai-assisted-database-investigation`](lab-4-ai-assisted-database-investigation) | SQL investigation | Demonstrates SQL querying, filtering, and table-join skills relevant to financial reporting. |
| [`lab-7-building-a-web-page-with-chatgpt`](lab-7-building-a-web-page-with-chatgpt) | ChatGPT web-page prototype | Demonstrates how AI can support a business-facing interface and process improvement. |
| [`lab-9-cybersecurity-crisis-investigation`](lab-9-cybersecurity-crisis-investigation) | Cybersecurity investigation | Supports the security and governance requirements of the proposed system. |
| [`lab-10-ai-strategy-outsourcing-decision`](lab-10-ai-strategy-outsourcing-decision) | AI strategy and outsourcing analysis | Supports responsible AI use, implementation planning, and manager oversight. |

---

## Cybersecurity and AI Governance

Because the proposed system uses sensitive financial information, WOC should apply the following controls:

- Role-based access so only authorized users can view or change financial data.
- Strong authentication and secure password practices.
- Regular backups and recovery procedures.
- Audit logs showing data changes and user activity.
- Data-quality checks before dashboard reporting or automated alerts are used.
- Human review of automated recommendations before financial decisions are made.

AI-generated insights should support managers, not replace their judgment.

---

## Team Deliverable

This repository serves as the project-management record for the WOC Track E Finance consulting project. It contains the evidence, prototypes, analyses, and governance artifacts used to build the final executive recommendation.
