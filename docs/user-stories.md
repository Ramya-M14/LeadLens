# LeadLens – User Stories

## US1: Lead Scoring
**As a Sales Representative,** I want every lead to receive an automatic score and grade, so that I can prioritize the most promising leads.

**Acceptance Criteria:**
- Given a lead with a budget above ₹5 lakh, when it is saved, then 30 points are added to its score.
- Given a lead with a score of 75 or more, when scoring is completed, then its grade is set to A.

## US2: Lead Assignment
**As a Sales Manager,** I want leads to be assigned based on region, so that each representative receives the right leads.

**Acceptance Criteria:**
- Given a lead from the North region, when it is created, then it is assigned to the North region representative.
- Given a lead from the South region, when it is created, then it is assigned to the South region representative.

## US3: Stale Lead Follow-up
**As a Sales Representative,** I want follow-up tasks created for leads untouched for more than 7 days, so that I do not forget important leads.

**Acceptance Criteria:**
- Given an unconverted lead with no activity for more than 7 days, when the scheduled flow runs, then a follow-up task is created.
- Given a lead with activity within the last 7 days, when the scheduled flow runs, then no stale-lead task is created.

## US4: Lost Opportunity Reason
**As a Sales Manager,** I want a loss reason recorded for every closed-lost opportunity, so that I can understand why deals fail.

**Acceptance Criteria:**
- Given an opportunity being changed to Closed Lost, when no loss reason is entered, then the system displays an error.
- Given a Closed Lost opportunity with a valid loss reason, when it is saved, then the record is accepted.

## US5: Sales Dashboard
**As a Sales Manager,** I want a dashboard showing pipeline, stale leads and revenue, so that I can monitor sales performance.

**Acceptance Criteria:**
- Given sales records exist, when I open the manager dashboard, then I can see the open pipeline by stage.
- Given closed-won opportunities exist, when I open the dashboard, then I can see closed-won revenue.

## US6: Lead Source Analysis
**As a Marketing Team Member,** I want to compare lead conversion by source, so that I can understand which channels perform best.

**Acceptance Criteria:**
- Given leads from different sources exist, when I view the source performance report, then I can compare their conversion rates.
- Given the report is grouped by lead source, when I review it, then I can identify the sources with the highest and lowest conversions.
