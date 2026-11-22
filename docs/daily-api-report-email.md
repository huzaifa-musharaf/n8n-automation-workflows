# Daily API Report Email

Runs every morning at 09:00, fetches JSON from an API and emails a short
summary — a lightweight daily report for any API-backed metric: open
tickets, signups, orders, uptime checks and so on.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Every Day 9am | Schedule Trigger | Starts the workflow daily at 09:00 (server timezone). |
| Fetch API Data | HTTP Request | GETs the API endpoint. Ships pointing at the public JSONPlaceholder test API. |
| Send Report Email | Gmail (send) | Emails the item count and a preview of the first item. |

## Setup

1. Import `workflows/daily-api-report-email.json` into n8n.
2. In **Fetch API Data**, replace the URL with your API. If the API needs
   authentication, add it in the node's Authentication section (header
   auth, bearer token, etc.) — don't hardcode secrets in the URL.
3. In **Send Report Email**, connect your Gmail credential and set the
   recipient address.
4. Activate the workflow.

## Customisation

- **Summarise properly:** add a Code or Aggregate node between the HTTP
  Request and Gmail nodes to compute totals/averages, then reference the
  results in the email text with expressions.
- **Change the schedule:** edit the Schedule Trigger to run weekly, on
  weekdays only, or at a different time.
- **HTML emails:** switch the Gmail node to HTML mode and build a small
  table of the key numbers.
- **Failure alerts:** connect the HTTP Request node's error output to a
  second Gmail/Slack node so a failed API call doesn't go unnoticed.
