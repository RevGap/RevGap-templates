# Closed-Lost Win-Back Workflow: Setup Guide

Most closed-lost deals are not dead. They are waiting for something to change: a new leader, a new budget, or a new tool. This workflow watches for that change and tells the AE when it happens, with the context to write a relevant note instead of another cold drip.

## What it does

The workflow has two branches.

**Branch A: load closed-lost deals into Clay (weekly)**
1. A weekly schedule runs Monday at 8 AM.
2. It pulls deals marked closed-lost more than 60 days ago from your CRM.
3. It cleans each deal down to account, domain, deal ID, loss reason, close date, and owner.
4. It sends each deal to your Clay table webhook.

**Branch B: Clay signal to AE brief (event-driven)**
1. Clay enriches the accounts and watches for a new VP, C-level, sales, or RevOps hire, or a tech-stack swap.
2. When a signal fires, Clay calls this workflow's webhook.
3. The workflow pulls the original loss reason and last deal note from the CRM.
4. It builds a short brief: account, signal detected, original closed-lost reason, last note, and a suggested 2-line opener.
5. It posts the brief to `#winback-alerts` in Slack.

Nothing goes to the prospect automatically. The AE reads the brief and decides what to send.

## What you need

- n8n (cloud or self-hosted)
- A Clay account with a table that has a webhook source
- A CRM API key with read access to deals (HubSpot, Close, or Salesforce)
- A Slack app credential in n8n, and a `#winback-alerts` channel the bot can post in

## 5-minute import

1. Download [`workflow.json`](workflow.json).
2. In n8n, create a new workflow and drag the file onto the canvas, or use **Import from File**.
3. Create a **Header Auth** credential for your CRM and select it on **Fetch Closed-Lost Deals** and **Pull CRM Loss Note**. For HubSpot, the header is `Authorization` with value `Bearer <your private app token>`.
4. Open **Send Accounts to Clay** and replace the URL with your Clay table webhook URL.
5. Connect your Slack credential on **Post Brief to Slack**. The channel defaults to `winback-alerts`.
6. Run Branch A once by hand to confirm deals land in Clay.
7. Open **Clay Signal Received**, copy its Production URL, and activate the workflow.
8. In Clay, add an HTTP API step that POSTs to that URL when a signal matches.

## Clay setup

Send these fields from Clay so the brief fills in correctly:

```json
{
  "account_name": "Acme Logistics",
  "domain": "acme.com",
  "deal_id": "123456",
  "signal_type": "new_vp_hire",
  "signal_detail": "New VP of Sales, Jane Doe, started Dec 1",
  "signal_date": "2026-12-01",
  "crm_link": "https://app.hubspot.com/contacts/PORTAL/deal/123456"
}
```

`deal_id` is required, because Branch B uses it to look up the CRM record. `crm_link` is optional and adds an "Open deal in CRM" link to the brief.

## Using Close or Salesforce

The two CRM nodes ship with HubSpot URLs. Swap them:

| CRM | Fetch closed-lost deals | Look up one deal |
| --- | --- | --- |
| HubSpot (default) | `POST https://api.hubapi.com/crm/v3/objects/deals/search` | `GET https://api.hubapi.com/crm/v3/objects/deals/{deal_id}?properties=...` |
| Close | Opportunity search filtered to lost status, or `GET https://api.close.com/api/v1/opportunity/?...` | `GET https://api.close.com/api/v1/opportunity/{deal_id}/` |
| Salesforce | `GET https://YOUR_DOMAIN.my.salesforce.com/services/data/v60.0/query?q=SELECT Id,Name,CloseDate,Loss_Reason__c FROM Opportunity WHERE IsClosed=true AND IsWon=false AND CloseDate < LAST_N_DAYS:60` | `GET .../services/data/v60.0/sobjects/Opportunity/{deal_id}` |

**Normalize Deals** already reads HubSpot, Close, and Salesforce response shapes. If your loss reason lives in a custom field, add that field name to the `lossReason` line in that node and in **Assemble AE Win-Back Brief**.

## How to customize the trigger signals

- **Change which signals fire.** Keep the filter logic in Clay. Add signals such as new funding, a new CRO, headcount growth in sales, or a job post for a role your product supports. Set `signal_type` to a short label.
- **Change the opener per signal.** In **Assemble AE Win-Back Brief**, the opener is picked from `signal_type`. Values containing `hire`, `vp`, or `leader` get the new-leader opener. Values containing `tech`, `tool`, or `stack` get the tool-change opener. Everything else gets the generic opener. Edit the text or add a branch for a new signal.
- **Change timing.** Edit **Weekly Schedule** to run daily or on a different day. Change the `60` in the fetch filter to use a different closed-lost age.
- **Route to the AE directly.** On **Post Brief to Slack**, switch the target from Channel to User and set the AE's Slack user ID. Map owner IDs to Slack IDs in the Code node if you have several AEs.

## Notes

- The workflow ships inactive.
- Test Branch B by sending the sample JSON above to the webhook's Test URL from Clay or curl.
- Keep the loss reason internal. The suggested openers reference timing, not the CRM note, so the AE does not quote an internal reason back to the prospect.

Published by @RevGap. Follow [@RevGap](https://x.com/RevGap) on X for daily sales prompts, outbound workflows, and voice AI call tests.
