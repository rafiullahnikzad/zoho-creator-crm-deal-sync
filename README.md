# zoho-creator-crm-deal-sync

![Zoho Creator](https://img.shields.io/badge/Zoho-Creator-blue) ![Deluge](https://img.shields.io/badge/Language-Deluge-orange) ![Topic](https://img.shields.io/badge/Topic-CRM%20Integration-green)

## Business Problem

Sales reps enter deals in CRM and project managers enter the same data in Creator. Duplicate entry wastes time, creates version conflicts, and causes data mismatches.

## Solution

On Creator submission, use zoho.crm.searchRecords to find an existing Deal. If found, update it. If not, create new. Store CRM Deal ID on the Creator record.

## Use Case

Project management and proposal tracking apps in Creator where sales team also tracks progress in Zoho CRM — eliminates double data entry entirely.

## Trigger

**On Submit — Project_Proposal Form**

## Fields Required

| Field Link Name | Type | Notes |
|---|---|---|
| proposal_name | Single Line | Becomes CRM Deal Name |
| client_name | Single Line | Mapped to Account Name |
| project_value | Decimal | Mapped to CRM Amount |
| expected_close_date | Date | Mapped to Closing Date |
| deal_stage | Dropdown | Must match CRM Stage values |
| crm_deal_id | Single Line | Auto-populated CRM ID |
| crm_sync_status | Single Line | Created or Updated |

## Setup

1. Ensure Creator app has Zoho CRM integration enabled.
2. deal_stage values must exactly match CRM Stage picklist values.
3. Add script to Project_Proposal form On Submit workflow.

## Deluge Script

```javascript
// ============================================================
// SCRIPT: Zoho CRM Deal Sync from Creator Form
// TRIGGER: On Submit - Project_Proposal Form
// AUTHOR: Rafiullah Nikzad | rafiullahnikzad.netlify.app
// ============================================================

proposalName = input.proposal_name;
clientName = input.client_name;
dealValue = input.project_value;
closeDate = input.expected_close_date;

searchCriteria = "(Deal_Name:equals:" + proposalName + ")";
existingDeals = zoho.crm.searchRecords("Deals", searchCriteria);

dealData = map();
dealData.put("Deal_Name", proposalName);
dealData.put("Account_Name", clientName);
dealData.put("Amount", dealValue);
dealData.put("Closing_Date", closeDate.toString("yyyy-MM-dd"));
dealData.put("Stage", input.deal_stage);
dealData.put("Description", input.project_description);
dealData.put("Lead_Source", "Zoho Creator");

if(existingDeals.size() > 0)
{
    existingDealID = existingDeals.get(0).get("id");
    zoho.crm.updateRecord("Deals", existingDealID, dealData);
    input.crm_deal_id = existingDealID;
    input.crm_sync_status = "Updated";
}
else
{
    createResp = zoho.crm.createRecord("Deals", dealData);
    input.crm_deal_id = createResp.get("id");
    input.crm_sync_status = "Created";
}

input.crm_sync_date = today();
```

## Notes

- Use zoho.crm.searchRecords with a unique field to avoid duplicates.
- For bidirectional sync, build a CRM webhook to update Creator on deal changes.
- Always store crm_deal_id to enable deep-links to CRM in Creator reports.

---
**Author:** Rafiullah Nikzad — Senior Zoho Developer
**Portfolio:** rafiullahnikzad.netlify.app | **Community:** Zoho Afghanistan on LinkedIn
