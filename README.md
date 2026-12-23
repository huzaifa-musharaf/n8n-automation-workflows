# n8n Automation Workflows

A small collection of ready-to-import [n8n](https://n8n.io) workflow
templates covering ten patterns that come up again and again in business
automation: collecting feed items into a spreadsheet, turning webhooks
into chat alerts, emailing scheduled API reports, saving form
submissions to a spreadsheet with a chat notification, posting
GitHub issue alerts to Discord, posting GitHub push alerts to Slack,
posting a daily weather report to Slack, posting Calendly bookings
to Slack, alerting Slack when a website check fails, and posting
successful Stripe payments to Slack.

## How to import a workflow

1. Open your n8n instance.
2. Create a new workflow, click the **⋯** menu in the top right and choose
   **Import from File…** (or simply copy the JSON and paste it onto the
   canvas with Ctrl/Cmd+V).
3. Pick a file from the `workflows/` folder.
4. Connect your own credentials where a node asks for them (Google Sheets,
   Slack, Gmail, Discord) and replace placeholder values — feed URLs, spreadsheet,
   channel names, recipient email, API endpoints.
5. Save and activate.

> Credential fields in these exports are intentionally left empty: n8n
> never includes real secrets in an export, and you should always connect
> your own accounts after importing.

## Workflow catalogue

| Workflow | Pattern | Docs |
| --- | --- | --- |
| `workflows/rss-to-google-sheets.json` | Poll an RSS feed and append each item as a row in Google Sheets. | [docs/rss-to-google-sheets.md](docs/rss-to-google-sheets.md) |
| `workflows/webhook-to-slack-alert.json` | POST webhook → IF on severity → Slack alert (`#alerts`) or notice (`#general`). | [docs/webhook-to-slack-alert.md](docs/webhook-to-slack-alert.md) |
| `workflows/daily-api-report-email.json` | Daily schedule → HTTP Request to an API → Gmail summary email. | [docs/daily-api-report-email.md](docs/daily-api-report-email.md) |
| `workflows/form-submission-to-sheets-and-slack.json` | Form webhook → append a row to Google Sheets → Slack notification. | [docs/form-submission-to-sheets-and-slack.md](docs/form-submission-to-sheets-and-slack.md) |
| `workflows/github-issue-to-discord.json` | GitHub issue webhook → format message → Discord notification. | [docs/github-issue-to-discord.md](docs/github-issue-to-discord.md) |
| `workflows/github-push-to-slack.json` | GitHub push webhook → only main branch → format message → Slack notification. | [docs/github-push-to-slack.md](docs/github-push-to-slack.md) |
| `workflows/daily-weather-to-slack.json` | Daily schedule → Open-Meteo forecast → format message → Slack notification. | [docs/daily-weather-to-slack.md](docs/daily-weather-to-slack.md) |
| `workflows/calendly-booking-to-slack.json` | Calendly booking webhook → format message → Slack notification. | [docs/calendly-booking-to-slack.md](docs/calendly-booking-to-slack.md) |
| `workflows/website-uptime-to-slack.json` | Every 15 minutes → HTTP check → Slack alert only when the status is not 200. | [docs/website-uptime-to-slack.md](docs/website-uptime-to-slack.md) |
| `workflows/stripe-payment-to-slack.json` | Stripe webhook → only successful payments → format amount → Slack notification (`#payments`). | [docs/stripe-payment-to-slack.md](docs/stripe-payment-to-slack.md) |

Each docs page explains the nodes, the setup steps and the most useful
ways to customise the workflow.

## Notes

- Built and tested as structural n8n exports (nodes + connections);
  node type versions track current n8n releases.
- Example endpoints use public test services (Hacker News RSS,
  JSONPlaceholder) so you can run each workflow immediately after
  connecting credentials, then swap in your real sources.

## License

MIT — see [LICENSE](LICENSE).
