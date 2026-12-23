# LeadLens – Lead-to-Revenue Intelligence Platform

## Project Overview

LeadLens is a Salesforce-based Lead-to-Revenue Intelligence Platform designed to help sales teams manage leads, prioritize potential customers, automate sales processes, and monitor sales performance.

The project combines Salesforce CRM capabilities with Apex development, Python, and Power BI to demonstrate CRM administration, business process automation, reporting, and data-driven decision-making.

## Problem Statement

Sales teams often face challenges in identifying high-quality leads, managing follow-ups, maintaining data quality, and tracking opportunities throughout the sales pipeline.

Without proper lead prioritization and performance monitoring, sales teams may miss valuable conversion opportunities.

## Solution

LeadLens addresses these challenges through Salesforce automation, lead scoring, security controls, reporting, and business intelligence.

It helps sales managers and representatives organize lead information, automate selected processes, monitor opportunity performance, and identify areas for improvement.

## Tech Stack

- CRM: Salesforce Sales Cloud
- Automation: Salesforce Flow
- Development: Apex
- Programming & Analysis: Python
- Data Handling: Excel
- Business Intelligence: Microsoft Power BI
- Documentation: BRD, Process Flow Diagram, RTM, UAT

## Key Features

### 1. Lead Management and Security

- Configured Organization-Wide Defaults.
- Implemented role-based access using permission sets.
- Restricted sensitive lead fields for Standard Users.
- Provided managers with access to Lead Budget and Lead Score.

### 2. Lead Scoring

- Developed a record-triggered Flow for automatic lead scoring.
- Calculated Lead Score using lead information and rating.
- Assigned Lead Grades (A, B, and C).
- Generated a Score Reason to support lead prioritization.

### 3. Sales Process Automation

- Created lead assignment automation for Web and Phone Inquiry leads.
- Configured scheduled Stale Lead Alert automation.
- Implemented an Opportunity validation rule requiring a Loss Reason when an opportunity is marked Closed Lost.

### 4. Apex Development

- Developed Apex classes and a Lead trigger.
- Created unit test classes.
- Executed Apex tests successfully.

### 5. Salesforce Reports and Dashboard

Created five Salesforce reports:

- Leads by Source and Grade
- Sales Funnel Report
- Opportunity Pipeline by Stage
- Win/Loss Reasons Report
- Stale Leads Report

Developed the LeadLens Manager Dashboard with five dashboard components to support sales monitoring.

### 6. Power BI Analytics

- Connected Power BI to Salesforce.
- Imported Lead and Opportunity data.
- Created sales performance visualisations.
- Developed a Business Insights and Recommendations page.
- Identified data-quality issues, including blank Lead Grade values.

## Business Insights and Recommendations

The project highlights several areas for sales improvement:

- Monitor lead sources to understand lead generation performance.
- Prioritize high-scoring leads for sales team attention.
- Review leads with missing Lead Grades to improve data quality.
- Analyse Closed Lost opportunities to understand recurring loss reasons.
- Monitor stale leads and improve follow-up activities.

## Project Documentation

The following business analysis documents were prepared:

- Business Requirements Document (BRD)
- Process Flow Diagram
- Requirements Traceability Matrix (RTM)
- User Acceptance Testing (UAT) Document
- Project Documentation

## Screenshots

Project screenshots are organized in their respective day-wise folders.

- Day 4 - Security
- Day 5 - Lead Scoring
- Day 6 - Automation
- Day 7 - Apex Development
- Day 8 - Reports and Dashboard
- Day 9 - Power BI
- Day 10 - Documentation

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
│
├── DAILY_LOG.md
└── README.md
