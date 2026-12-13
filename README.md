# GitHub Repo Settings Sync as a Service — n8n & MCP Starter Template

Hosted SaaS that syncs and versions GitHub repository settings—branch protection, labels, templates and non-sensitive config—with visual diffs and rollback.

**Try it live on Apify Store**: [GitHub Repo Settings Sync as a Service](https://apify.com/gaussien/repo-settings-sync-as-a-service-1207)

## 1. Import into n8n (30 seconds)
1. Download `n8n-workflow.json` from this repository.
2. In **n8n**, click **Import from File** and set your `APIFY_TOKEN` and `SLACK_WEBHOOK_URL` environment variables.
3. Enable the schedule to receive automated alerts.

## 2. Use with AI Agents (Claude / Cursor via Apify MCP)
Add Apify MCP Server (`https://mcp.apify.com/`) to your AI client and call this Actor directly in one tool call:
- Actor URL: https://apify.com/gaussien/repo-settings-sync-as-a-service-1207

## 3. Run via CLI / cURL
```bash
export APIFY_TOKEN='apify_api_...'
bash run_example.sh
```
