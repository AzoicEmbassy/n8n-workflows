# Azoic Embassy – n8n Workflows

A growing, curated library of sanitized **n8n** workflow templates maintained by **Azoic Embassy** for lead capture, inbox triage, CRM synchronization, API/webhook orchestration, and human-in-the-loop AI operations.

## What's Inside

Workflows are organized by operational domain so teams and builders can import JSON exports directly into n8n and wire up their own credentials:

- **Lead Capture & CRM Sync** – Webhook ingestion, qualification/scoring steps, and CRM/spreadsheet updates.
- **Inbox Triage & Drafting** – Incoming message classification and draft-response pipelines with human approval.
- **API & Webhook Integrations** – Reusable connectors, retries, and payload normalization across tools.
- **AI & Agentic Utilities** – Tool-calling steps, RAG/policy lookups, and structured output validation.

## Repository Structure

```text
.
├── workflows/          # Exported n8n workflow JSON files (sanitized)
├── docs/               # Architecture notes, payloads, and setup guides
└── README.md
