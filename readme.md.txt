🚀 Ops Jaanu – Approval → Jira Ticket → Slack Handoff

This project demonstrates an Ops-grade approval and ticket handoff workflow built using n8n, Jira, and Slack.

The workflow automates the transition from an approved operational decision into a fully created Jira issue, followed by real-time Slack notification to the Ops team.

🧩 Workflow Overview

Trigger

Manual execution (can be extended to Webhooks / Slack interactions)

Steps

Canonical Decision Payload

Normalizes approval context

Ensures consistent downstream data

Jira – Create Issue

Creates a Jira ticket with structured metadata

Returns ticket key and URL

Extract Jira Artifact

Extracts:

linked_ticket_key

linked_ticket_url

Slack – Ops Notification

Posts a confirmation message to the Ops channel

Includes Jira ticket key and clickable URL

📣 Example Slack Output
✅ Ticket Created & Linked!
Jira: KAN-19
URL: https://<your-domain>.atlassian.net/browse/KAN-19

Ops notified successfully.
Affirmed by Agent Jaanu.

🛠️ Tools Used

n8n – Workflow orchestration

Jira Cloud – Issue tracking & ownership

Slack – Ops notification & audit trail

🎯 Why This Matters

Eliminates manual ticket creation

Reduces approval → execution latency

Provides real-time Ops visibility

Designed with production resilience in mind