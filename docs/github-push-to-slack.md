# GitHub Push to Slack Notification

Posts a message in Slack every time code is pushed to the main branch of
a GitHub repository, so the team sees what landed without watching the
repository.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| GitHub Push | Webhook (POST) | Receives the push event from GitHub at `/github-push`. |
| Is it the main branch? | IF | Only continues when the push went to `refs/heads/main`, so feature-branch pushes stay quiet. |
| Format Message | Set | Pulls the repository, branch, pusher, commit count and compare link out of the webhook payload and builds one plain message line. |
| Post to Slack | Slack | Sends the message to the chosen Slack channel. |

## Setup

1. Import `workflows/github-push-to-slack.json` into n8n.
2. In **Post to Slack**, connect your Slack credential and replace
   `#dev` with the channel the alerts should go to.
3. Activate the workflow, then copy the webhook's production URL (shown
   on the Webhook node once the workflow is active).
4. In the GitHub repository, go to **Settings → Webhooks → Add webhook**,
   paste the production URL as the payload URL, set the content type to
   `application/json`, and choose "Let me select individual events" with
   only **Pushes** ticked.

## Customisation

- **Watch another branch:** change the IF node's right value from
  `refs/heads/main` to the branch you care about, for example
  `refs/heads/develop`.
- **Alert on every branch:** delete the IF node and connect the Webhook
  straight to the Set node; the message already includes the branch
  name, so each alert says where the push went.
- **List the commits:** add a `commits` assignment to the Set node using
  `{{ $json.body.commits.map(c => c.message).join("; ") }}` and include
  it in the message text.
