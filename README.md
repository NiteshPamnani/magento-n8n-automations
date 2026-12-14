# magento-n8n-automations

n8n workflows for Magento 2 / Adobe Commerce. They read the store through the miniOrange MCP Server and use a self-hosted NVIDIA Nemotron model for AI agents.

| File | Workflow | What it does |
|------|----------|--------------|
| `workflows/fraud-detection.json` | Magento 2 AI Order Fraud Detection & Status Reports | Scores open orders with risk rules, then an AI investigator checks the top-risk orders with read-only MCP tools (`investigate_order`, `admin_get_product_sales`, `admin_get_inventory`, `admin_get_product`). Raises Jira issues and serves an HTML report on a Basic-Auth webhook (`/webhook/magento-fraud-screen`). |
| `workflows/error-triage-agent.json` | Magento Error Triage Agent | Every 10 minutes it reads new EMERGENCY/ALERT/CRITICAL/ERROR log lines via MCP `admin_get_logs`, runs one AI diagnosis per new error (with indexer/cache/log tools), and emails a summary. A 24 h report is served on a Basic-Auth webhook (`/webhook/error-triage-report`). |
| `workflows/daily-store-report.json` | Daily Store Report (Multi-Agent) | Collects 8 MCP data sets in parallel, gives sales, operations and inventory to 3 specialist agents, and has a Chief agent produce a health score and a branded HTML daily report sent by email. |

## Import

```bash
docker cp workflows/daily-store-report.json n8n:/tmp/
docker exec n8n n8n import:workflow --input=/tmp/daily-store-report.json
docker exec n8n n8n publish:workflow --id=<workflow id>
```

Importing overwrites a workflow with the same id and leaves it inactive, so publish it afterwards.

## Credentials

The files hold no secrets, only references to n8n credentials. Create these in n8n and re-link them after import:

- **Magento MCP (read-only) - Bearer** / **Header Auth account**: miniOrange MCP integration token
- **miniOrange NVIDIA Nemotron (self-hosted)**: OpenAI-compatible model endpoint
- **Jira SW Cloud account**: Jira issues (fraud flow)
- **Fraud report webhook login**, **Error Triage report webhook login**: Basic Auth for the report webhooks

Also set your own MCP URL, Jira site and report recipient in each workflow's Config node.
