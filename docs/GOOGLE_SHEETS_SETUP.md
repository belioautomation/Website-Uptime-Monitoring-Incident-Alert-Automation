# Google Sheets Setup

Create a spreadsheet named `Website_Uptime_Monitor` with four tabs.

## Websites

Required columns: `website_id`, `website_name`, `url`, `active`.

- Use a unique ID for each website.
- Enter a complete URL including `https://`.
- Set `active` to `TRUE` or `FALSE`.

## Monitoring_Logs

Required columns:

`timestamp, website_id, website_name, url, status, status_code, response_time_ms, error_message`

Append one row for every website check.

## Failure_Events

Use the same monitoring columns plus `incident_type`. Append only newly detected UP-to-DOWN transitions.

## Recovery_Events

Use the same monitoring columns plus `incident_type`. Append only newly detected DOWN-to-UP transitions.

Use the CSV files in `../templates/` as header templates.
