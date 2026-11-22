# RSS to Google Sheets

Appends new items from an RSS feed to a Google Sheet, one row per item —
useful for content monitoring, competitor tracking or building a reading
list without manual copy-pasting.

## Nodes

| Node | Type | Purpose |
| --- | --- | --- |
| Read RSS Feed | RSS Feed Read | Polls the feed URL and outputs one item per feed entry. |
| Append to Google Sheet | Google Sheets (append) | Adds each item as a new row with `title`, `link`, `published` and `summary` columns. |

## Setup

1. Import `workflows/rss-to-google-sheets.json` into n8n.
2. In **Read RSS Feed**, replace the example URL (`https://hnrss.org/newest`)
   with the feed you want to track.
3. In **Append to Google Sheet**, connect your Google account (create a
   Google Sheets OAuth2 credential) and pick the spreadsheet and sheet.
   Create the sheet first with these header columns in row 1:
   `title`, `link`, `published`, `summary`.
4. Activate the workflow. The RSS node polls on n8n's default schedule;
   adjust polling in the node's settings if you need it faster or slower.

## Customisation

- Map different feed fields by editing the column values in the Google
  Sheets node — expressions like `={{ $json.title }}` refer to fields of
  the RSS item.
- Add a Filter node between the two nodes to only store items whose title
  contains certain keywords.
- To avoid duplicates across runs, add a step that reads existing `link`
  values from the sheet and filters out items already present.
