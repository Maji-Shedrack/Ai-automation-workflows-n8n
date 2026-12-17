#  n8n AI Automation & Workflow Portfolio

A collection of production-minded **n8n AI automation workflows** showcasing API integration, asynchronous polling, structured JSON extraction, data validation, and LLM agent orchestration—including a dedicated **FortyGuard Temperature Intelligence Agent** and the **TalentBridge Recruitment CV Screening** capstone.

## Highlighted Workflows

### 1. FortyGuard Temperature Intelligence Agent (`FortyGuard Temperature Int...`)
An asynchronous AI agent built for the **FortyGuard Enterprise API** that translates raw urban heat and environmental metrics into actionable thermal risk briefings.
* **Architecture:** `Trigger (Chat/Webhook)` → `HTTP POST (Submit Task)` → `Wait (5s)` → `Bounded Polling Loop (GET /v1/status/{activity_id})` → `JS Data Sanitization` → `LLM Risk Summary`
* **Key Engineering Decisions & Bottlenecks Handled:**
  * **Async Polling Loop:** Handles FortyGuard’s asynchronous `activity_id` job queue using a bounded retry loop (`max_retries`) to prevent infinite loops or empty payloads.
  * **404 Race Condition Prevention:** Enforces a 5-second `Wait` node *before* the first status check so the job initializes before querying.
  * **Legacy `-999` & `null` Sanitization:** Uses a JavaScript Code node to strip `-999` values and flag `null` metrics as `"N/A (unavailable)"` so the LLM never hallucinates missing data as `0°C`.
  * **Webhook Timeout & Error Safety:** Caps polling retries and enables `Continue On Fail` on HTTP nodes to handle `400/401/403/404/429/500` responses gracefully.

### 2. TalentBridge Recruitment CV Screening & Shortlisting (`TALENT BRIDGE RECRUITM...`)
An end-to-end automated recruitment capstone workflow built in n8n to ingest candidate CVs, perform structured JSON extraction, evaluate candidates against role criteria, and output shortlisted rankings.

### 3. Foundational & Production API Workflows
* **Day 01 – Google Sheets Event Automation:** Automated event-driven spreadsheet logging and updates[span_2](start_span)[span_2](end_span).
* **Day 02 – Open-Meteo Weather Integration:** REST API weather data fetching and JSON parsing[span_3](start_span)[span_3](end_span).
* **Day 03 – Header-Authenticated API Workflow:** Secure header-based API authentication patterns[span_4](start_span)[span_4](end_span).
* **Day 08 – Daily Validation Agent & Production Ingestion:** Automated data ingestion and validation pipelines built for reliability[span_5](start_span)[span_5](end_span).

## Tech Stack
* **Orchestration:** n8n (Webhooks, HTTP Request, Switch/IF, Wait, Code, LLM Chain / AI Agent)
* **Data & APIs:** REST APIs, JSON Schema Structuring, Asynchronous Polling, JavaScript
* **Integrations:** FortyGuard API, Open-Meteo API, Google Sheets, LLMs (OpenAI / Gemini)

## How to Import & Run
1. Download any workflow `.json` file from this repository.
2. Open your **n8n** instance, go to **Workflows**, and click **Import from File**.
3. Configure your own API credentials / environment variables (e.g., `FORTYGUARD_API_KEY`). No secrets or live API keys are stored in this repository.

## Author
**Maji Shedrack Enyo-ojo**  
PharmD Undergraduate (400 Level), Ahmadu Bello University, Zaria | AI Automation & Workflow Builder
