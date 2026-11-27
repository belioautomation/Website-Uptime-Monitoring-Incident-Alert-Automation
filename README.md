# Website Uptime Monitoring & Incident Alert Automation

An n8n automation that periodically checks configured websites, records uptime results, detects new outages and recoveries, and sends email notifications.

## Overview

This project uses **n8n**, **Google Sheets**, **HTTP requests**, and **Gmail** to monitor website availability.

### Key features

- Scheduled website checks.
- Reads website URLs and active/inactive settings from Google Sheets.
- Measures approximate HTTP response time.
- Classifies each check as `UP` or `DOWN`.
- Records every check in a monitoring history sheet.
- Detects a new failure when a website changes from `UP` to `DOWN`.
- Detects recovery when a website changes from `DOWN` to `UP`.
- Sends email alerts for new incidents and recoveries.
- Avoids repeatedly alerting for an unchanged status by comparing against the latest historical result.

## Workflow architecture

```mermaid
flowchart TD
    A[Schedule Trigger] --> B[Get Websites]
    B --> C[Filter Active Websites]
    C --> D[Start Timer]
    D --> E[HTTP Request]
    E --> F[Analyze Response]
    F --> G{Website UP?}

    G -->|UP| H[Get Previous Website Logs]
    H --> I[Recovery Detection]
    I --> J[Log Monitoring Result - UP]
    I --> K{Recovery Detected?}
    K -->|Yes| L[Gmail Recovery Alert]
    L --> M[Log Recovery Event]

    G -->|DOWN| N[Get Previous Website Logs - Failure Branch]
    N --> O[Failure Detection]
    O --> P[Log Monitoring Result - DOWN]
    O --> Q{Failure Detected?}
    Q -->|Yes| R[Gmail Down Alert]
    R --> S[Log Failure Event]
```

> The monitoring log nodes should run in parallel from their respective detection Code nodes, not after Gmail. This allows every check to be logged even when no alert is needed or an email operation fails.

## Technology stack

- n8n (self-hosted)
- Google Sheets
- Gmail
- HTTP Request
- JavaScript (n8n Code node)

## Google Sheets setup

Create a Google Sheets document named `Website_Uptime_Monitor` with these four tabs.

### 1. Websites

| website_id | website_name | url | active |
|---|---|---|---|
| WEB-001 | Google | https://www.google.com | TRUE |
| WEB-002 | GitHub | https://github.com | TRUE |

Use `templates/websites.csv` as a starter template.

### 2. Monitoring_Logs

Headers:

```text
timestamp,website_id,website_name,url,status,status_code,response_time_ms,error_message
```

Every check should be appended to this sheet, whether the result is UP or DOWN.

### 3. Failure_Events

Headers:

```text
timestamp,website_id,website_name,url,status,status_code,response_time_ms,error_message,incident_type
```

Append only newly detected failures. Use `NEW_FAILURE` for `incident_type`.

### 4. Recovery_Events

Headers:

```text
timestamp,website_id,website_name,url,status,status_code,response_time_ms,error_message,incident_type
```

Append only newly detected recoveries. Use `RECOVERY` for `incident_type`.

CSV header templates are included in `templates/`.

## n8n workflow setup

1. Import your exported workflow JSON into n8n.
2. Configure the Schedule Trigger interval (for example, every 5 minutes).
3. Connect Google Sheets credentials and select the `Website_Uptime_Monitor` document.
4. Configure the Gmail credential and recipient address.
5. Confirm both previous-log nodes read rows from `Monitoring_Logs`.
6. Confirm both monitoring-result nodes append every check to `Monitoring_Logs`.
7. Confirm the incident nodes append to their respective event sheets.
8. Execute test runs before activating the workflow.

## Incident detection logic

- **New failure:** latest recorded status is `UP`, current status is `DOWN`.
- **Recovery:** latest recorded status is `DOWN`, current status is `UP`.
- **No previous history:** do not send an incident alert on the first check; record the result to establish a baseline.
- **Unchanged status:** do not send another incident alert; continue logging the check.

## Testing checklist

- [ ] An active website is checked.
- [ ] An inactive website is skipped.
- [ ] A successful HTTP response is classified as `UP`.
- [ ] A failed HTTP response is classified as `DOWN`.
- [ ] Every check is appended to `Monitoring_Logs`.
- [ ] A transition from UP to DOWN sends one failure email.
- [ ] Repeated DOWN checks do not send duplicate failure emails.
- [ ] A transition from DOWN to UP sends one recovery email.
- [ ] Repeated UP checks do not send duplicate recovery emails.
- [ ] Failure and recovery events are written to the correct tabs.
- [ ] The workflow is activated only after testing.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── GOOGLE_SHEETS_SETUP.md
│   ├── N8N_SETUP.md
│   └── TESTING.md
├── screenshots/
│   └── README.md
├── templates/
│   ├── websites.csv
│   ├── monitoring_logs.csv
│   ├── failure_events.csv
│   └── recovery_events.csv
└── workflows/
    └── README.md
```

## Security

- Do not commit credentials, OAuth tokens, API keys, passwords, or private environment files.
- Use n8n credentials for Google Sheets and Gmail authentication.
- Remove personal email addresses from exported workflow JSON before publishing, or replace them with a neutral placeholder.
- Review exported workflow JSON for sensitive information before committing.

## Project status

This repository is a publication-ready documentation and template scaffold. Add your actual n8n workflow export to `workflows/` and screenshots of your tested workflow before describing the project as fully validated.

## License

MIT
