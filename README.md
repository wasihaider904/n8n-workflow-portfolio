# n8n Workflow Portfolio

**Syed Muhammad Ali Naqvi** — Automation & AI Engineer

A curated portfolio of **25 production-style n8n workflows** spanning lead generation, qualification, AI agents, RAG, customer support, data enrichment and orchestration. Each entry links to a runnable n8n template you can import and adapt.

![Workflows](https://img.shields.io/badge/workflows-25-blue) ![Categories](https://img.shields.io/badge/categories-11-green) ![Total%20Nodes](https://img.shields.io/badge/total%20nodes-612-orange)

---

## Categories

- [Lead Gen & Sales](#lead-gen--sales) (2)
- [Recruiting & HR](#recruiting--hr) (2)
- [Scheduling & Productivity](#scheduling--productivity) (2)
- [AI Agents & Chatbots](#ai-agents--chatbots) (3)
- [Customer Support](#customer-support) (3)
- [RAG & Knowledge Base](#rag--knowledge-base) (3)
- [Data Extraction & Enrichment](#data-extraction--enrichment) (4)
- [Email & Messaging](#email--messaging) (1)
- [Content & Social](#content--social) (2)
- [Orchestration & Sub-Workflows](#orchestration--sub-workflows) (2)
- [Reporting & Analytics](#reporting--analytics) (1)

---

## Lead Gen & Sales

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 1 | **AI-Driven Lead Management & Inquiry Automation** | Captures inbound website leads, qualifies them with an AI agent, drafts tailored responses and logs everything to the CRM/sheet. | AI Agent, OpenAI, Google Sheets, Outlook | Webhook | 27 | [View →](https://n8n-library.com/workflow/ai-driven-lead-management-and-inquiry-automation-with-erpnext-n8n/) |
| 2 | **AI Web Researcher for Sales** | Runs automated account/company research from the web using an AI agent + search, returning structured sales-ready insights. | OpenAI, Tool Workflow, SerpAPI, Output Parser | Scheduled | 22 | [View →](https://n8n-library.com/workflow/ai-web-researcher-for-sales/) |

## Recruiting & HR

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 3 | **AI-Powered Candidate Shortlisting** | Receives applications via webhook, extracts the key data and scores/shortlists candidates against role criteria with an LLM. | Gemini, HTTP Request, Webhook | Webhook | 39 | [View →](https://n8n-library.com/workflow/ai-powered-candidate-shortlisting-automation-for-erpnext/) |
| 4 | **HR-Focused Automation Pipeline with AI** | Handles job applications end-to-end: extracts info from submissions, summarises each candidate and writes structured rows to Sheets. | Form, Information Extractor, Summarization Chain, Google Sheets | Event | 18 | [View →](https://n8n-library.com/workflow/hr-focused-automation-pipeline-with-ai/) |

## Scheduling & Productivity

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 5 | **AI Agent: Google Calendar Assistant** | Chat-driven agent that books, edits and checks calendar events from natural-language requests — ideal for interview scheduling. | Chat Trigger, OpenAI, Buffer Memory, Google Calendar Tool | Event | 13 | [View →](https://n8n-library.com/workflow/ai-agent-google-calendar-assistant-using-openai/) |
| 6 | **Action Meeting Next Steps from Transcripts** | Reads meeting transcripts, extracts action items with AI and auto-creates the relevant calendar events. | OpenAI, HTTP, Google Drive, Google Calendar | Event | 28 | [View →](https://n8n-library.com/workflow/actioning-your-meeting-next-steps-using-transcripts-and-ai/) |

## AI Agents & Chatbots

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 7 | **Branded AI-Powered Website Chatbot** | Embeddable branded chatbot that answers via an LLM and calls sub-workflows for live data — an orchestration pattern. | Buffer Memory, OpenAI, HTTP Tool, Execute Workflow | Webhook | 24 | [View →](https://n8n-library.com/workflow/create-a-branded-ai-powered-website-chatbot/) |
| 8 | **AI Chatbot That Can Search the Web** | Conversational agent with rolling memory that can look up live information and answer in context. | Chat, OpenAI, Wikipedia Tool, Buffer Memory | Manual | 9 | [View →](https://n8n-library.com/workflow/ai-chatbot-that-can-search-the-web/) |
| 9 | **Host Your Own AI Deep Research Agent** | Multi-step autonomous research agent that asks clarifying questions, runs searches and compiles a full report. | OpenAI o3, Apify, Form, LLM Chain, Output Parser | Event | 87 | [View →](https://n8n-library.com/workflow/host-your-own-ai-deep-research-agent-with-n8n-apify-and-openai-o3/) |

## Customer Support

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 10 | **AI-Powered WooCommerce Support Agent** | Support agent that looks up customers and past orders and answers through coordinated sub-workflows acting as sub-agents. | Buffer Memory, Execute Workflow, WooCommerce, HTTP | Event | 40 | [View →](https://n8n-library.com/workflow/ai-powered-woocommerce-support-agent/) |
| 11 | **Automated Support Issue Resolution (AI Classifier)** | Scans unresolved tickets on a schedule, classifies them with AI and routes or auto-resolves them. | OpenAI, Schedule, Jira, Output Parser | Scheduled | 36 | [View →](https://n8n-library.com/workflow/automate-customer-support-issue-resolution-using-ai-text-classifier/) |
| 12 | **AI Customer Feedback Sentiment Analysis** | Collects feedback via a form, runs sentiment analysis with OpenAI and logs scored results for review. | Google Sheets, OpenAI, Form | Event | 9 | [View →](https://n8n-library.com/workflow/ai-customer-feedback-sentiment-analysis/) |

## RAG & Knowledge Base

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 13 | **Chat with API Docs using RAG (Pinecone + OpenAI)** | Indexes documentation into a Pinecone vector store and answers questions via retrieval-augmented generation. | HTTP, Pinecone Vector Store, Data Loader, Text Splitter | Event | 17 | [View →](https://n8n-library.com/workflow/chat-with-github-openapi-specification-using-rag-pinecone-and-openai/) |
| 14 | **AI Agent to Chat with a PostgreSQL Database** | Natural-language agent that queries a Supabase/Postgres database and returns answers conversationally. | Chat, OpenAI, Postgres Tool, AI Agent | Event | 11 | [View →](https://n8n-library.com/workflow/ai-agent-to-chat-with-supabase-postgresql-db/) |
| 15 | **Voice RAG Chatbot (ElevenLabs + OpenAI)** | Voice chatbot grounded on a Qdrant knowledge base that responds with synthesised speech. | AI Agent, Vector Store Tool, Qdrant, OpenAI | Webhook | 23 | [View →](https://n8n-library.com/workflow/voice-rag-chatbot-with-elevenlabs-and-openai/) |

## Data Extraction & Enrichment

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 16 | **AI Data Extraction with Dynamic Prompts + Airtable** | Extracts structured data using prompts dynamically built from an Airtable schema, then writes records back. | HTTP, LLM Chain, OpenAI, Airtable | Webhook | 51 | [View →](https://n8n-library.com/workflow/ai-data-extraction-with-dynamic-prompts-and-airtable/) |
| 17 | **AI-Powered Web Scraping (Jina + Google Sheets)** | No-code scraping pipeline that extracts page content and writes clean, structured rows to Google Sheets. | Google Sheets, OpenAI, Information Extractor, HTTP | Manual | 7 | [View →](https://n8n-library.com/workflow/ai-powered-web-scraping-with-jina-google-sheets-and-openai-the-easy-way/) |
| 18 | **Deduplicate & Qualify Scraped Data with AI** | Fetches records, removes duplicates and uses AI to check eligibility/qualification before logging to the database. | HTTP, OpenAI, Information Extractor, Airtable | Scheduled | 24 | [View →](https://n8n-library.com/workflow/deduplicate-scraping-ai-grants-for-eligibility-using-ai/) |
| 19 | **Scrape Reviews + Sentiment Analysis** | Scrapes review sites with DeepSeek and runs OpenAI sentiment scoring, writing results to Sheets. | Information Extractor, HTTP, Google Sheets, Sentiment Analysis | Manual | 20 | [View →](https://n8n-library.com/workflow/scrape-trustpilot-reviews-with-deepseek-analyze-sentiment-with-openai/) |

## Email & Messaging

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 20 | **Email AI Auto-Responder (Summarise & Reply)** | Reads the inbox, summarises incoming mail and drafts/sends AI replies grounded on a Qdrant knowledge base. | Email IMAP, OpenAI, Email Send, Qdrant | Manual | 26 | [View →](https://n8n-library.com/workflow/email-ai-auto-responder-summerize-and-send-email/) |

## Content & Social

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 21 | **AI Social Media Caption Creator** | Auto-generates social post captions from inputs and stores the output in Airtable for scheduling. | AI Agent, OpenAI, Buffer Memory, Airtable | Event | 10 | [View →](https://n8n-library.com/workflow/ai-social-media-caption-creator/) |
| 22 | **Social Media AI Agent (Telegram → LinkedIn/Twitter)** | Curates trending items and auto-publishes formatted posts to LinkedIn and Twitter on a schedule. | HTTP, Airtable, LinkedIn, Twitter | Scheduled | 26 | [View →](https://n8n-library.com/workflow/social-media-ai-agent-telegram/) |

## Orchestration & Sub-Workflows

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 23 | **Ask a Human (Human-in-the-Loop Sub-Workflow)** | A custom tool sub-workflow that lets an AI agent escalate to a human when it lacks the needed information. | Buffer Memory, Tool Workflow, Execute Workflow, Chat | Event | 17 | [View →](https://n8n-library.com/workflow/ask-a-human/) |
| 24 | **OpenAI Assistant with Custom n8n Tools** | Assistant that calls multiple custom n8n tool sub-workflows, each acting as a specialised sub-agent for a task. | Manual Chat, OpenAI Assistant, Execute Workflow, Tool Workflow | Event | 14 | [View →](https://n8n-library.com/workflow/openai-assistant-with-custom-n8n-tools/) |

## Reporting & Analytics

| # | Workflow | What It Does | Key Integrations & Nodes | Trigger | Nodes | Template |
|---|----------|--------------|--------------------------|---------|-------|----------|
| 25 | **Google Analytics Weekly Report (AI + Telegram)** | Scheduled pull of GA data, an AI-written performance summary delivered by email and Telegram. | Schedule, Google Analytics, Email, Telegram | Scheduled | 14 | [View →](https://n8n-library.com/workflow/google-analytics-weekly-report/) |

---

## Summary by Category

| Category | Workflows |
|----------|-----------|
| Lead Gen & Sales | 2 |
| Recruiting & HR | 2 |
| Scheduling & Productivity | 2 |
| AI Agents & Chatbots | 3 |
| Customer Support | 3 |
| RAG & Knowledge Base | 3 |
| Data Extraction & Enrichment | 4 |
| Email & Messaging | 1 |
| Content & Social | 2 |
| Orchestration & Sub-Workflows | 2 |
| Reporting & Analytics | 1 |
| **Total** | **25** |

---

## Tech & Patterns Showcased

- **AI Agents & Orchestration** — agent + tool-workflow patterns, sub-agents, human-in-the-loop escalation
- **RAG / Vector Stores** — Pinecone, Qdrant, Supabase/Postgres knowledge bases
- **LLMs** — OpenAI (incl. o3), Gemini, DeepSeek, ElevenLabs voice
- **Integrations** — Google Sheets/Calendar/Analytics, Airtable, Jira, WooCommerce, LinkedIn, Twitter, Telegram, Outlook/IMAP
- **Triggers** — Webhook, Scheduled, Event, Manual and Chat triggers
- **Capabilities** — structured data extraction, web scraping, sentiment analysis, classification & routing, reporting

---

> Source templates: [n8n-library.com](https://n8n-library.com) (community workflow templates). Each row links to the original template.
