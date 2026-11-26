# Form Submission to Sheets and Slack

Saves every website form submission (contact form, quote request, signup)
as a row in Google Sheets and posts a notification in Slack, so nothing
submitted through the site gets lost in an inbox.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Form Submission | Webhook (POST) | Receives the form data at `/form-submission`. Expects `name`, `email` and `message` fields. |
| Save to Sheet | Google Sheets (append) | Appends one row per submission to the spreadsheet. |
| Notify in Slack | Slack | Posts the name, email and message to `#general`. |

## Setup

1. Import `workflows/form-submission-to-sheets-and-slack.json` into n8n.
2. In **Save to Sheet**, connect your Google Sheets credential, replace
   `YOUR_SPREADSHEET_ID` in the spreadsheet URL with your own sheet's ID,
   and pick the sheet (tab) to append to. The sheet needs header columns
   `name`, `email` and `message` in the first row.
3. In **Notify in Slack**, connect your Slack credential and set the
   channel you want the notifications in.
4. Activate the workflow, then point your form's action at the webhook's
   production URL (shown on the Webhook node once the workflow is active).

## Customisation

- **Different form fields:** add the extra field names to the first row of
  the sheet, then add matching entries to the Google Sheets node's column
  mapping and to the Slack message text.
- **Confirmation reply:** the webhook answers with an empty 200 by
  default. Add a Respond to Webhook node after the Slack node to return a
  thank-you page or a JSON confirmation to the person who submitted.
- **Spam filter:** add an IF node between the Webhook and the Sheet that
  drops submissions whose message is empty or whose email fails a simple
  format check, before they reach the spreadsheet.
- **Lead channel:** change the Slack node's channel to a dedicated
  `#leads` or `#enquiries` channel so sales submissions stand out from
  general chat.
