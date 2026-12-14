# Calendly Booking to Slack Notification

Posts a message in Slack every time someone books a meeting through
Calendly, so the team sees new bookings without watching the calendar.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Calendly Booking | Webhook (POST) | Receives the booking event from Calendly at `/calendly-booking`. |
| Format Message | Set | Pulls the event name, invitee name and email, and start time out of the webhook payload and builds one plain message line. |
| Post to Slack | Slack | Sends the message to the `#bookings` channel. |

## Setup

1. Import `workflows/calendly-booking-to-slack.json` into n8n.
2. In **Post to Slack**, connect your Slack credential and replace
   `#bookings` with the channel the alerts should go to.
3. Activate the workflow, then copy the webhook's production URL (shown
   on the Webhook node once the workflow is active).
4. In Calendly, go to **Integrations → Webhooks → Add webhook**, paste
   the production URL as the subscriber URL, and choose the
   **invitee.created** event so only new bookings post.

## Customisation

- **Only certain event types:** add an IF node after the Webhook that
  only continues when the payload's `event_type.name` equals the meeting
  you care about, for example "Intro call".
- **Cancellations too:** subscribe to the **invitee.canceled** event in
  Calendly as well, and add a second Set node that builds a
  "Booking cancelled" message for those events.
- **Richer message:** change the Slack node to use Block Kit, putting
  the invitee, event and time in separate fields instead of one line.
