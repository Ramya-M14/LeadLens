# LeadLens – Lead-to-Revenue Intelligence Platform

## Project Overview

LeadLens is a Salesforce-based Lead-to-Revenue Intelligence Platform designed to help sales teams manage leads, identify high-potential customers, automate sales processes, and monitor sales performance.

The project integrates Salesforce CRM, Salesforce Flow, Apex, Python, Excel, and Microsoft Power BI to demonstrate practical skills in Salesforce administration, automation, development, data analysis, and business intelligence.

## Problem Statement

Sales teams often face challenges in identifying high-quality leads, managing follow-ups, maintaining accurate customer data, and tracking opportunities throughout the sales pipeline.

Without proper lead prioritization, automation, and performance monitoring, sales teams may miss valuable conversion opportunities.

## Solution

LeadLens provides a centralized approach to lead management and sales performance monitoring.

It uses Salesforce automation and lead scoring to support lead prioritization, Apex to demonstrate custom business logic, Salesforce reports and dashboards to monitor performance, and Power BI to generate business insights.

## Tech Stack

| Technology | Purpose |
|---|---|
| Salesforce Sales Cloud | CRM and lead management |
| Salesforce Flow | Business process automation |
| Apex | Custom development and logic |
| Python | Data generation and analysis |
| Pandas | Data manipulation |
| Excel | Data cleaning and analysis |
| Microsoft Power BI | Data visualization and business intelligence |
| GitHub | Version control and project documentation |

---

# Project Development – Day 1 to Day 10

## Day 1 – Project Planning and Setup

### Completed

- Identified the business problem and project objectives.
- Defined the LeadLens project concept.
- Prepared the initial project plan and user requirements.
- Created the Salesforce Developer Edition environment.
- Created the LeadLens GitHub repository.
- Established the initial project folder structure.

**Status:** Project planning and initial setup completed.

## Day 2 – Salesforce Data Model and Configuration

### Completed

- Configured Salesforce Lead and related CRM fields.
- Created custom fields to support lead management and business analysis.
- Configured Lead Source picklist values.
- Customized Salesforce page layouts.
- Created validation rules.
- Configured duplicate management.
- Tested data validation and duplicate detection.

**Status:** Salesforce data model and initial configuration completed.

## Day 3 – Data Generation and Analysis

### Completed

- Used Python, Google Colab, Faker, and Pandas to generate sample CRM datasets.
- Generated 300 Accounts, 1,500 Leads, and 400 Opportunities.
- Created six CSV files for Salesforce data preparation and analysis.
- Used Excel to clean and prepare datasets.
- Removed 29 duplicate email records.
- Handled missing Industry values by replacing them with "Unknown".
- Created two PivotTables for business analysis.

### Key Findings

- Referral had the highest conversion rate at 40.21%.
- Cold Call had the lowest conversion rate at 8.75%.
- The West region had the highest overall budget.

**Status:** Sample data generation, data cleaning, and initial business analysis completed.

## Day 4 – Salesforce Security

### Completed

- Configured Organization-Wide Defaults for Leads and Opportunities as Private.
- Configured Account and Contact sharing settings.
- Created the LeadLens Manager Access permission set.
- Granted managers access to Lead Budget and Lead Score fields.
- Restricted Budget and Lead Score field access for Standard Users.
- Assigned the permission set to Sales Manager.
- Verified field-level access using Sales Manager and Sales Rep1 users.

**Status:** Salesforce security configuration completed.

## Day 5 – Lead Scoring Automation

### Completed

- Created the LeadLens Lead Scoring record-triggered Flow.
- Implemented a formula to calculate Lead Score.
- Implemented automatic Lead Grade assignment.
- Added Score Reason assignment.
- Activated and tested the scoring Flow using test lead records.

**Status:** Lead scoring automation completed.

## Day 6 – Lead Assignment and Automation

### Completed

- Created the Lead Assignment Flow.
- Configured Web and Phone Inquiry assignment outcomes.
- Configured both outcomes to assign leads to Sales Rep1.
- Created the scheduled Stale Lead Alert Flow.
- Created an Opportunity validation rule requiring Loss Reason when Stage is Closed Lost.
- Tested the Opportunity validation rule.

**Status:** Automation configuration completed.

## Day 7 – Apex Development

### Completed

- Created LeadLensLeadHandler Apex class.
- Created LeadLensLeadTrigger.
- Created LeadLensLeadHandlerTest.
- Created LeadLensWeeklyPipelineSummary.
- Created LeadLensWeeklyPipelineSummaryTest.
- Executed Apex tests successfully.

**Status:** Apex development and unit testing completed.

## Day 8 – Salesforce Reports and Dashboard

### Completed

Created five Salesforce reports:

1. Leads by Source and Grade
2. Sales Funnel Report
3. Opportunity Pipeline by Stage
4. Win/Loss Reasons Report
5. Stale Leads Report

Additional work:

- Built the LeadLens Manager Dashboard.
- Added five dashboard components.
- Organized reports to support sales performance monitoring.

**Status:** Salesforce reporting and dashboard configuration completed.

## Day 9 – Power BI Analysis

### Completed

- Connected Power BI to Salesforce.
- Imported Lead and Opportunity data.
- Created sales performance visualisations.
- Created a Business Insights and Recommendations page.
- Analysed lead sources and opportunity pipeline performance.
- Identified data-quality issues, including blank Lead Grade values.

**Status:** Power BI analysis and business insights completed.

## Day 10 – Business Analyst Documentation

### Completed

- Created the Business Requirements Document (BRD).
- Created the Process Flow Diagram.
- Created the Requirements Traceability Matrix (RTM).
- Prepared the User Acceptance Testing (UAT) document.
- Prepared the LeadLens Project README.
- Uploaded project documentation to GitHub.

**Status:** Project documentation completed.

---

## Key Features

### 1. Lead Management and Security

- Organization-Wide Default configuration.
- Permission set-based manager access.
- Field-Level Security for sensitive lead information.
- Separate access levels for managers and sales representatives.

### 2. Lead Scoring

- Automatic lead score calculation.
- Lead Grade assignment (A, B, and C).
- Score Reason generation.
- Record-triggered Salesforce Flow.

### 3. Sales Process Automation

- Automated lead assignment.
- Scheduled stale lead alert configuration.
- Opportunity validation for Closed Lost records.
- Improved consistency in sales processes.

### 4. Apex Development

- Custom Apex classes.
- Lead trigger.
- Apex unit test classes.
- Weekly opportunity pipeline summary logic.

### 5. Salesforce Reports and Dashboard

- Lead source and grade analysis.
- Sales funnel reporting.
- Opportunity pipeline monitoring.
- Win/Loss reason analysis.
- Stale lead reporting.
- Manager dashboard with five components.

### 6. Power BI Analytics

- Salesforce data integration.
- Sales performance visualisations.
- Lead source analysis.
- Opportunity pipeline analysis.
- Business insights and recommendations.
- Data-quality observations.

---

## Business Insights and Recommendations

The project highlights several areas for sales improvement:

- Monitor lead sources to understand lead generation performance.
- Prioritize high-scoring leads for sales team attention.
- Review leads with missing Lead Grades to improve data quality.
- Analyse Closed Lost opportunities to understand recurring loss reasons.
- Monitor stale leads and improve follow-up activities.
- Use sales dashboards to support business decision-making.

---

## Project Documentation

The following business analysis documents were prepared:

| Document | Description |
|---|---|
| Business Requirements Document (BRD) | Defines project objectives and business requirements |
| Process Flow Diagram | Illustrates key business processes |
| Requirements Traceability Matrix (RTM) | Maps requirements to implementation and testing |
| User Acceptance Testing (UAT) | Documents user acceptance test scenarios |
| Project README | Provides project overview and implementation details |

All project documentation is available in the `Day 10 - Documentation` folder.

---

## Screenshots

Project screenshots are organized in their respective day-wise folders:

- Day 4 - Security
- Day 5 - Lead Scoring
- Day 6 - Automation
- Day 7 - Apex Development
- Day 8 - Reports and Dashboard
- Day 9 - Power BI
- Day 10 - Documentation

---

## Project Structure

```text
LeadLens/
│
├── Day 4 - Security/
├── Day 5 - Lead Scoring/
├── Day 6 - Automation/
├── Day 7 - Apex Development/
├── Day 8 - Reports and Dashboard/
├── Day 9 - Power BI/
├── Day 10 - Documentation/
│
├── data/
├── docs/
├── python/
├── screenshots/
│   └── day2/
│
├── DAILY_LOG.md
└── README.md

---

## Project Outcomes

LeadLens demonstrates practical experience in:

- Salesforce CRM administration and configuration.
- Salesforce security and access management.
- Salesforce Flow automation.
- Apex programming and unit testing.
- Salesforce reporting and dashboard development.
- Python-based data generation and analysis.
- Excel data cleaning and analysis.
- Power BI data visualization and business intelligence.
- Business analysis and project documentation.

## Overall Project Status

**Completed – 10-Day Salesforce and Business Intelligence Project.**

---

## Author

**Project Name:** LeadLens – Lead-to-Revenue Intelligence Platform

**GitHub Repository:** [Ramya-M14/LeadLens](https://github.com/Ramya-M14/LeadLens)
