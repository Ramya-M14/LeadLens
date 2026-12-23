# Daily Log

## Day 1 - 2026-12-04
- Built: Salesforce org, GitHub repository, README, problem statement and user stories
- Learned: How to plan a Salesforce project before building it
- Problem: Data model diagram creation was difficult
- Next: Salesforce custom fields

## Day 2 – Salesforce Configuration
**Completed:**
- Created custom Lead fields.
- Created custom Opportunity fields.
- Added Lead Source picklist values.
- Configured Lead and Opportunity page layouts.
- Created and activated two validation rules.
- Configured the standard Lead duplicate rule.
- Tested negative Budget validation.
- Tested Closed Lost validation with and without Loss Reason.
- Uploaded validation screenshots to GitHub.

**Status:** Day 2 Salesforce configuration and testing completed.

## Day 3 – Python Data Generation and Excel Analysis

### Completed
- Generated 300 Accounts, 1,500 original Leads and 400 Opportunities using Python.
- Added 30 duplicate rows and 40 missing Industry values for cleaning practice.
- Created six CSV files, including Salesforce import subsets.
- Removed 29 duplicate email records in Excel.
- Replaced missing Industry values with `Unknown`.
- Created a PivotTable for conversion rate by Lead Source.
- Created a PivotTable for total Budget by Region.
- Uploaded CSV datasets and the Python notebook to GitHub.
- Documented Excel findings.

### Key Findings
- Referral had the highest conversion rate at 40.21%.
- Cold Call had the lowest conversion rate at 8.75%.
- West had the highest total lead budget.

### Tools Used
Python, Google Colab, Faker, Pandas, Excel, GitHub

### Next
Load the Salesforce-ready datasets into Salesforce and configure security.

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

- Created Leads by Source and Grade report.
- Created Sales Funnel Report.
- Created Opportunity Pipeline by Stage report.
- Created Win/Loss Reasons Report.
- Created Stale Leads Report.
- Built the LeadLens Manager Dashboard with five dashboard components.

**Status:** Salesforce reporting and dashboard configuration completed.

## Day 9 – Power BI Analysis

### Completed

- Connected Power BI to Salesforce.
- Imported Lead and Opportunity data.
- Created sales performance visualisations.
- Created a Business Insights page.
- Documented business insights and recommendations.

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

# LeadLens Project Completion

**Overall Status:** All 10 project days completed successfully.
