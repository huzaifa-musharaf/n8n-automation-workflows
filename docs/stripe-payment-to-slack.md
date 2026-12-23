# Stripe Payment to Slack

Posts a Slack message whenever a Stripe payment succeeds, so a small
team sees new revenue where it already talks instead of checking the
Stripe dashboard. Other Stripe events are ignored: the IF node only
lets `payment_intent.succeeded` through.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Stripe Webhook | Webhook | Receives the POST Stripe sends for each event, at the path `stripe-payment`. |
| Payment succeeded? | IF | True only when the event type is `payment_intent.succeeded`. The false branch is left unconnected, so every other event ends quietly. |
| Format Message | Set | Builds the message text. Stripe sends the amount in the smallest currency unit (cents for USD), so the expression divides by 100 and shows two decimals. |
| Post to Slack | Slack | Posts the formatted message to `#payments`. |

## Setup

1. Import `workflows/stripe-payment-to-slack.json` into n8n.
2. In **Post to Slack**, connect your Slack credential and set the
   channel.
3. Activate the workflow and copy the production webhook URL from the
   **Stripe Webhook** node.
4. In the Stripe dashboard, add that URL as a webhook endpoint
   (Developers → Webhooks) and select the
   `payment_intent.succeeded` event.
5. Test it with Stripe's "Send test webhook" button, or a test-mode
   payment, and check the message lands in Slack.

## Customisation

- **Failed payments too:** add a second IF branch for
  `payment_intent.payment_failed` and post those to an alerts channel.
- **Zero-decimal currencies:** for currencies like JPY or KRW, Stripe
  amounts are already whole units, so remove the `/ 100` and the
  `.toFixed(2)` from the Format Message expressions.
- **Richer message:** the payment object also carries fields such as
  `description` and `receipt_email` (when set) — add them to the
  message text in the Format Message node.
- **Keep a record:** put a Google Sheets append node after Format
  Message to log every payment as a row as well as announcing it.

## Note on security

This template does not verify Stripe's webhook signature. Before
using it for anything beyond notifications, add signature verification
(Stripe signs each event with your endpoint secret) so only genuine
Stripe events can trigger the workflow.
