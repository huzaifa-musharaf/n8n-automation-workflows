# Webhook to Slack Alert

Receives an HTTP POST at a webhook URL and routes the message to Slack:
payloads with `severity: "high"` go to `#alerts`, everything else goes to
`#general` as a lower-priority notice. A simple alerting pattern for
monitoring tools, CI pipelines or custom scripts.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Webhook | Webhook (POST `/alert`) | Entry point. Any system that can POST JSON can trigger it. |
| Is severity high? | IF | Routes on the `severity` field of the incoming JSON body. |
| Send Slack Alert | Slack | Posts the alert text to `#alerts` (true branch). |
| Send Slack Notice | Slack | Posts a short notice to `#general` (false branch). |

## Expected payload

```json
{
  "severity": "high",
  "title": "Disk almost full",
  "message": "Server web-01 is at 93% disk usage."
}
```

Test it with curl (use the webhook node's test URL while listening):

```bash
curl -X POST <webhook-url> \
  -H 'Content-Type: application/json' \
  -d '{"severity":"high","title":"Disk almost full","message":"web-01 at 93%"}'
```

## Setup

1. Import `workflows/webhook-to-slack-alert.json` into n8n.
2. In both Slack nodes, connect your Slack credential and change the
   channel names if you don't use `#alerts` / `#general`.
3. Activate the workflow and use the **production** webhook URL.

## Customisation

- Change the IF condition to route on any field — `status`, `source`,
  numeric thresholds (e.g. `amount > 1000`) — or add more branches with a
  Switch node instead of IF.
- Add fields to the Slack text by editing the message expressions, e.g.
  `{{ $json.body.source }}`.
- Protect the webhook with header authentication in the Webhook node's
  settings if it will be publicly reachable.
