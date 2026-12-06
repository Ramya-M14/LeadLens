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
