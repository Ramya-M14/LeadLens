# LeadLens – Day 2: Fields and Rules

## 1. Lead Custom Fields

| Field Label | API Name | Type | Values / Details |
|---|---|---|---|
| Budget | `Budget__c` | Currency | Estimated lead budget |
| Industry | `Industry__c` | Picklist | IT, Finance, Healthcare, Retail, Education |
| Region | `Region__c` | Picklist | North, South, East, West |
| Engagement Score | `Engagement_Score__c` | Number | 2 digits, 0 decimals |
| Lead Score | `Lead_Score__c` | Number | 3 digits, 0 decimals |
| Lead Grade | `Lead_Grade__c` | Picklist | A, B, C |
| Score Reason | `Score_Reason__c` | Long Text Area | 1,000 characters |
| Last Activity Date | `Last_Activity_Date__c` | Date | Tracks last activity date |

## 2. Opportunity Custom Fields

| Field Label | API Name | Type | Values / Details |
|---|---|---|---|
| Loss Reason | `Loss_Reason__c` | Picklist | Price, Competitor, No Response, Timing, Product Fit |
| Discount Percent | `Discount_Percent__c` | Percent | 3 digits, 2 decimals |
| Sales Cycle Days | `Sales_Cycle_Days__c` | Number | 3 digits, 0 decimals |

## 3. Lead Source Values

Added these active Lead Source values:

- Webinar
- Referral
- Website
- Cold Call
- Trade Show

## 4. Validation Rules

### Rule 1: Prevent Negative Budget

- Object: Lead
- Rule Name: `Prevent_Negative_Budget`
- Formula: `Budget__c < 0`
- Error Message: Budget cannot be negative.
- Error Location: Budget

### Rule 2: Require Loss Reason

- Object: Opportunity
- Rule Name: `Require_Loss_Reason`
- Formula: `AND(ISPICKVAL(StageName, "Closed Lost"), ISPICKVAL(Loss_Reason__c, ""))`
- Error Message: Please select a Loss Reason before closing the opportunity as Closed Lost.
- Error Location: Loss Reason

## 5. Duplicate Rule

- Object: Lead
- Matching Field: Email
- Action on Create: Allow + Alert
- Action on Edit: Allow + Alert

This allows users to save records while displaying a warning when a possible duplicate is detected.

## 6. Testing Results

| Test | Expected Result | Actual Result |
|---|---|---|
| Create Lead with Budget = -1000 | Save blocked | Passed |
| Create Opportunity with Stage = Closed Lost and no Loss Reason | Save blocked | Passed |
| Create Opportunity with Stage = Closed Lost and Loss Reason = Price | Save allowed | Passed |

## 7. Notes

- Custom fields were added to their respective page layouts.
- Field visibility was configured for the System Administrator profile during development.
- Validation rules are active.
