# n8n Setup

## Required nodes

1. Schedule Trigger
2. Get Websites (Google Sheets)
3. Filter Active Websites (IF)
4. Start Timer (Code)
5. HTTP Request
6. Code (Analyze Response)
7. Website UP? (IF)
8. Get Previous Website Logs (Google Sheets)
9. Recovery Detection (Code)
10. Log Monitoring Result (UP) (Google Sheets)
11. Recovery Detected? (IF)
12. Gmail Recovery Alert
13. Log Recovery Event (Google Sheets)
14. Get Previous Website Logs (Failure Branch) (Google Sheets)
15. Failure Detection (Code)
16. Log Monitoring Result (DOWN) (Google Sheets)
17. Failure Detected? (IF)
18. Gmail Down Alert
19. Log Failure Event (Google Sheets)

## Important configuration notes

- Set the Schedule Trigger to an explicit interval.
- Configure both history nodes to read rows from `Monitoring_Logs`.
- Configure both monitoring-result nodes to append rows to `Monitoring_Logs`.
- Connect each monitoring-result node directly from its detection Code node in parallel with its corresponding IF node.
- Configure Gmail credentials in n8n; do not place credentials in workflow code.
- Confirm the correct Google Sheets document and tabs are selected in every Sheets node.

## Workflow export

Export the completed workflow from n8n and save the JSON file in this directory as:

`workflows/website-uptime-monitoring.json`

Before publishing, inspect the JSON for personal email addresses, credential references, internal hostnames, and other sensitive values.
