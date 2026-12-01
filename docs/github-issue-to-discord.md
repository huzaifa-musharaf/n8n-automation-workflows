# GitHub Issue to Discord Notification

Posts a message in Discord every time a new issue is opened on a GitHub
repository, so the team sees bug reports and feature requests without
watching the repository.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| GitHub Issue | Webhook (POST) | Receives the issue event from GitHub at `/github-issue`. |
| Format Message | Set | Pulls the issue number, title, author and link out of the webhook payload and builds one plain message line. |
| Post to Discord | Discord | Sends the message to the chosen Discord channel. |

## Setup

1. Import `workflows/github-issue-to-discord.json` into n8n.
2. In **Post to Discord**, connect your Discord credential (bot token) and
   replace `YOUR_DISCORD_CHANNEL_ID` with the channel the alerts should
   go to. The bot needs permission to post in that channel.
3. Activate the workflow, then copy the webhook's production URL (shown
   on the Webhook node once the workflow is active).
4. In the GitHub repository, go to **Settings → Webhooks → Add webhook**,
   paste the production URL as the payload URL, set the content type to
   `application/json`, and choose "Let me select individual events" with
   only **Issues** ticked.

## Customisation

- **Only new issues, not edits:** GitHub sends an event for every issue
  change. Add an IF node after the Webhook that only continues when the
  payload's `action` field equals `opened`, so edits and closes do not
  post again.
- **Richer message:** change the Discord node to send an embed instead of
  plain text, putting the title, author and link in separate fields.
- **Labels in the message:** add a `labels` assignment to the Set node
  using `{{ $json.body.issue.labels.map(l => l.name).join(", ") }}` and
  include it in the message text.
