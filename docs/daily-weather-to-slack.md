# Daily Weather Report to Slack

Runs every morning at 07:00, fetches today's forecast from the free
Open-Meteo API and posts a one-line summary to Slack — a quick heads-up
for the team (or the household) before the day starts, with no weather
API key needed.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Every Day 7am | Schedule Trigger | Starts the workflow daily at 07:00 (server timezone). |
| Fetch Weather | HTTP Request | GETs today's forecast from Open-Meteo. Ships pointing at Lahore (31.52, 74.36), Asia/Karachi timezone. |
| Format Message | Set | Pulls the date, high/low temperatures and rain chance out of the forecast into a one-line message. |
| Post to Slack | Slack | Posts the message to `#general`. |

## Setup

1. Import `workflows/daily-weather-to-slack.json` into n8n.
2. In **Fetch Weather**, change the `latitude` and `longitude` in the URL
   to your own city (find them at
   [open-meteo.com](https://open-meteo.com/en/docs#latitude=31.52&longitude=74.36&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max))
   and set `timezone` to match.
3. In **Post to Slack**, connect your Slack credential and set the channel.
4. Activate the workflow.

## Customisation

- **More detail:** add `weather_code` or `wind_speed_10m_max` to the
  `daily` list in the URL and reference them in the Set node the same way.
- **A different time:** edit the Schedule Trigger — 06:30, weekdays only,
  or twice a day.
- **Another chat app:** swap the Slack node for Discord, Telegram or
  WhatsApp and keep the same formatted message.
- **Several cities:** duplicate the HTTP Request node with different
  coordinates and combine the results in the Set node.
