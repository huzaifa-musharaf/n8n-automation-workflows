# Website Uptime Check to Slack

Checks a website every 15 minutes and posts to Slack only when the
check fails, so a small team hears about downtime from its own
automation instead of from a customer. When the site answers normally,
the workflow does nothing and stays quiet.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Every 15 Minutes | Schedule Trigger | Starts the workflow every 15 minutes. |
| Check Website | HTTP Request | GETs the site and keeps the full response, including the status code. Ships pointing at `https://example.com`. Set to continue on error, so a site that does not answer at all still reaches the next node instead of stopping the workflow. |
| Is the site down? | IF | True when the status code is anything other than 200 (or missing, because the request failed). The false branch is left unconnected on purpose: a healthy site needs no message. |
| Send Slack Alert | Slack | Posts the alert, with the status code, to `#alerts`. |

## Setup

1. Import `workflows/website-uptime-to-slack.json` into n8n.
2. In **Check Website**, replace `https://example.com` with the page you
   want to watch. A health-check URL is ideal if the site has one.
3. In **Send Slack Alert**, connect your Slack credential and set the
   channel.
4. Activate the workflow. To test it, temporarily point the URL at a
   page that returns 404 and run the workflow once by hand.

## Customisation

- **Check more often:** edit the Schedule Trigger, for example every
  5 minutes for a site that matters more.
- **Several sites:** duplicate the HTTP Request and IF pair per site, or
  feed a list of URLs into the HTTP Request node so one workflow checks
  them all.
- **Accept redirects:** if the site answers 301 or 302 on purpose, add
  those codes as extra conditions in the IF node instead of treating
  them as downtime.
- **Another chat app:** swap the Slack node for Discord, Telegram or
  email and keep the same alert text.
