# ai-lead-qualifier-n8n
Automated AI Inbound Lead Qualifier, CRM Logger &amp; Instant Notification Pipeline built with n8n &amp; Google Gemini.
# 🤖 AI-Powered Inbound Lead Qualifier & Automation Pipeline (n8n)

![Workflow Architecture](./workflow-screenshot.png)

An end-to-end automated workflow built with **n8n** and **Google Gemini** that captures incoming client inquiries via Webhook, evaluates lead quality in real time, logs structured data into Google Sheets, and triggers instant Telegram alerts and automated email follow-ups.

## 🏗️ How It Works
1. **Webhook Trigger:** Receives incoming JSON payloads (`name`, `email`, `message`) from website forms or external apps.
2. **AI Lead Scoring (Google Gemini + Basic LLM Chain):** Analyzes client intent, budget, and urgency, outputting structured JSON (`budget`, `score` 1–10, `summary`).
3. **Data Parsing (Code Node):** Cleans and parses the LLM response into structured fields.
4. **CRM Logging (Google Sheets):** Automatically appends/updates lead records in a centralized CRM spreadsheet and tags them as `Hot` or `Normal`.
5. **Conditional Routing (IF Node):** Filters high-value leads (`score >= 7`).
6. **Instant Notification & Follow-up (Telegram + Gmail):** Sends a real-time alert to Telegram for high-priority leads and dispatches tailored automated email responses.

## 🛠️ Tech Stack
- **Orchestration:** n8n (Self-Hosted via Docker)
- **AI / LLM:** Google Gemini API (LangChain Basic LLM Chain)
- **Database / CRM:** Google Sheets API (OAuth2)
- **Alerting & Communication:** Telegram Bot API & Gmail API

## 🚀 How to Import & Run
1. Download `workflow.json` from this repository.
2. Open your n8n dashboard, create a new workflow, click **`...` → Import from File**, and select `workflow.json`.
3. Connect your credentials for **Google Gemini**, **Google Sheets**, **Telegram** (and **Gmail** if enabled).
4. Activate the workflow and send a `POST` request to the Webhook URL with `name`, `email`, and `message`.
