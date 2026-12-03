# Sofi: 24/7 AI Sales Agent for a Car-Rental Company (US)

> Case study. The source code belongs to the client and is not published. This page explains the problem, the architecture and the results.

## The problem
A car-rental company with locations in Orlando, Miami and Fort Lauderdale received hundreds of WhatsApp inquiries a week. Many came at night or on weekends, waited hours for an answer and went to a competitor.

## The solution
**Sofi** is an AI agent that answers every customer on WhatsApp in seconds, 24/7:

- Understands text and voice notes in English and Spanish.
- Asks for dates, location and vehicle type, and qualifies the lead.
- Sends a quote and moves the opportunity through the client's sales pipeline in GoHighLevel.
- Hands the conversation to a human when the case needs it.
- Feeds a live metrics dashboard embedded inside the CRM.

## Architecture
```mermaid
flowchart LR
    C[Customer on WhatsApp] --> GHL[GoHighLevel CRM]
    GHL -->|webhook| N8N[n8n workflows]
    N8N --> LLM[LLM agent + knowledge base]
    N8N --> DB[(PostgreSQL: conversation memory)]
    LLM --> N8N
    N8N -->|reply, tags, pipeline stage| GHL
    DB --> DASH[Metrics dashboard - Node.js]
    DASH -->|embedded| GHL
```

## Results
| Metric | Value |
|---|---|
| Contacts handled | **3,817** |
| Quotes sent | **1,096** |
| Quotes accepted | **247** |
| Human intervention needed | Only for escalated cases |

## Stack
n8n (self-hosted) · GoHighLevel · OpenAI · PostgreSQL · Node.js + Express · Docker · Nginx

## My role
End to end: conversation design and prompts, n8n workflows, CRM integration, database, dashboard, deployment and ongoing operation.

---
Built by **Leonardo Silva**, AI Automation Engineer at HubOne Solutions LLC.
