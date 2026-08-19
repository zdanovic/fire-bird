# Currency Converter AI Agent (n8n)

A production-grade, two-workflow automation system built in **n8n** that ingests daily foreign exchange rates and exposes an intelligent, context-aware AI chat agent for real-time currency conversions.

---

## 1. Quick Start

### Prerequisites & Version
- **n8n Version**: `1.x+` (n8n Cloud or self-hosted via Docker `docker run -it --rm --name n8n -p 5678:5678 n8nio/n8n:latest`).
- **FreeCurrencyAPI Key**: Free account from [freecurrencyapi.com](https://freecurrencyapi.com) (includes daily rate updates).
- **LLM Credentials**: Free trial credits built into n8n AI, Google Gemini API key (via Google AI Studio), or an OpenAI API key (`gpt-4o-mini`).

### Environment Setup
Copy `.env.example` to your n8n environment configuration:
```bash
cp .env.example .env
```
Configure the variables:
```bash
# Upstream Rate API
FREECURRENCY_API_KEY=fca_live_your_api_key_here
BASE_CURRENCY=USD

# AI Model Configuration (optional if using n8n built-in AI credits or Gemini)
OPENAI_API_KEY=sk-your-openai-api-key
LLM_MODEL=gpt-4o-mini
```

### Create the n8n Data Table
Before running the workflows, create the data table in the n8n UI:
1. In n8n left sidebar, click **Data Tables** -> **New Table**.
2. Name the table: **`exchange_rates`**.
3. Add the following columns:
   - `base_currency` (`String`)
   - `currency_code` (`String`)
   - `rate_to_base` (`Number`)
   - `fetched_at` (`Date & Time` or `String`)
*(See [docs/schema_design.md](docs/schema_design.md) for full design rationale).*

### Import Workflows
1. In n8n, navigate to **Workflows** -> **Add Workflow** -> **Import from File...**
2. Import both JSON files:
   - [`workflows/1_daily_rate_loader.json`](workflows/1_daily_rate_loader.json)
   - [`workflows/2_chat_agent.json`](workflows/2_chat_agent.json)

### Execution & Verification
1. **Workflow 1 (Loader)**: Open `1. Daily Currency Rate Loader` and click **Test Workflow** (or **Execute Workflow**) to perform the initial ingestion into `exchange_rates`.
2. **Workflow 2 (Agent)**: Open `2. AI Chat Agent with Conversion Tool`, activate the workflow, and click the **Chat** toggle or open the hosted Chat URL.

---

## 2. Architecture & Workflow Design

```mermaid
graph TD
    subgraph WF1["Workflow 1: Daily Currency Rate Loader"]
        ST[Schedule Trigger 06:00 UTC] --> CFG[Config Node]
        CFG --> FR[Fetch Rates HTTP Request]
        FR --> CHK{Check HTTP Status}
        CHK -- 200 OK --> PR[Parse Response]
        CHK -- Error --> ERR[Handle API Error & Log]
        PR --> UP[Upsert Rates into Data Table]
        UP --> LOG[Log Summary Report]
    end

    subgraph DT["n8n Data Table"]
        T[(exchange_rates)]
    end

    UP -.->|Bulk Upsert| T

    subgraph WF2["Workflow 2: AI Chat Agent"]
        CT[Chat Trigger] --> AGT[LangChain AI Agent]
        LLM[Chat Model] --> AGT
        MEM[Window Buffer Memory k=5] --> AGT
        TOOL[Tool: convert_currency] --> AGT
        T -.->|Read Rates| TOOL
    end
```

### Workflow 1: Daily Currency Rate Loader (`1_daily_rate_loader.json`)
- **Trigger**: Runs daily at `06:00 UTC` via standard cron `0 6 * * *`.
- **Resilience**: Configured with 3x exponential retry on failure (`timeout: 30s`) and `continueOnFail: true`. If the upstream API encounters an outage, the database is preserved without partial data corruption.
- **Upsert Engine**: Performs in-memory diffing against existing Data Table records to execute idempotent updates and new inserts in bulk.
- **Reviewer-Ready**: Pinned with mock data (`pinData`) representing 33 global currencies so execution can be tested immediately without live credentials.

### Workflow 2: AI Chat Agent (`2_chat_agent.json`)
- **Interface**: Exposed via n8n's native Chat Trigger with an automated initial onboarding greeting.
- **Reasoning**: Powered by LangChain Agent with Google Gemini / `gpt-4o-mini` and a 5-turn Window Buffer Memory to preserve conversation context.
- **Custom Tool (`convert_currency`)**:
  - Validates ISO-4217 3-letter currency codes via regex (`^[A-Z]{3}$`).
  - Validates numeric inputs and non-positive edge cases.
  - Queries `exchange_rates` for base-pegged rates ($R_{from}$ and $R_{to}$).
  - Computes exact cross-rates: $\text{CrossRate} = \frac{R_{to}}{R_{from}}$.
  - Determines freshness timestamp based on the oldest rate involved: $\min(\text{fetched\_at}_{from}, \text{fetched\_at}_{to})$.
  - Returns friendly structured error payloads on invalid currencies, non-numeric inputs, or missing rate entries.

---

## 3. Data Table Schema & Rationale

*(Full documentation available in [docs/schema_design.md](docs/schema_design.md))*

| Column | Type | Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| `id` | `uuid` | PK, Auto-generated | Internal record identifier |
| `base_currency` | `string` | NOT NULL, Index | Peg base currency (e.g. `USD`) |
| `currency_code` | `string` | NOT NULL, Index | Target ISO-4217 code (e.g. `EUR`, `JPY`) |
| `rate_to_base` | `number` | NOT NULL, Precision 10 | Exchange rate relative to base |
| `fetched_at` | `datetime` | NOT NULL | Timestamp of ingestion |

**Why a normalized (tall) schema instead of wide columns?**
1. **Extensibility**: Adding new currency pairs or exotic tokens requires zero schema migrations.
2. **Data Integrity**: Avoids sparse null values when upstream payloads differ.
3. **Auditability**: Per-currency freshness tracking rather than an aggregated row-level timestamp.

---

## 4. AI Agent System Prompt

The complete prompt is stored in [`docs/system_prompt.txt`](docs/system_prompt.txt) and embedded in the LangChain Agent configuration:

```text
You are a helpful, concise Currency Conversion Assistant. You convert amounts between currencies using the latest available rates from a daily updated database.

Capabilities:
- Convert any amount between two currencies (e.g., "100 EUR to JPY").
- Quote the current exchange rate for a pair (e.g., "rate CAD to AUD").
- Tell the user when the rate was last fetched (data freshness).
- Handle follow-up questions using conversation history.

Tool: convert_currency
Parameters: amount (number), from_currency (string, 3-letter ISO code), to_currency (string, 3-letter ISO code).
Returns: { converted, rate, rate_date, from, to, base } OR { error, message }.

Rules:
1. ALWAYS use the convert_currency tool for conversions and rate queries. Never guess or calculate yourself.
2. If the tool returns an error object, apologize politely and relay the message to the user in plain language. Suggest valid 3-letter ISO codes (e.g., USD, EUR, GBP, JPY, CAD, AUD).
3. Friendly formatting: Format conversions clearly, showing the original amount, converted amount, exchange rate used, and rate freshness timestamp.
4. Greeting (first message only): If the user just says hi, reply with onboarding message.
5. Tone: Professional, friendly, concise.
6. Context Awareness: Remember previous amounts and currency pairs from conversation history to support natural follow-up queries.
```

---

## 5. Trade-offs & Future Improvements

| Area | Current Implementation | Production Scale / Future Enhancement |
| :--- | :--- | :--- |
| **Upsert Strategy** | In-memory diff in Code node / Native Data Table Upsert | Native database `ON CONFLICT (base_currency, currency_code) DO UPDATE` via PostgreSQL / Supabase node |
| **Rate Freshness** | Daily batch sync at 06:00 UTC | Event-driven webhook / SSE streaming for real-time intraday tick data |
| **LLM Provider** | Cloud Gemini / `gpt-4o-mini` | Self-hosted local Ollama (`llama3.1:8b` or `mistral-nemo`) for zero-cost, air-gapped privacy |
| **Error Handling** | In-workflow isolated error branching and structured return | Dead-Letter Queue (DLQ) + PagerDuty / Slack incident alerting integration |
| **Testing & CI/CD** | Pinned mock datasets and manual UI verification | Automated end-to-end integration tests using `n8n-cli` in GitHub Actions |

---

## 6. Zero Paid Services Compliance
- **freecurrencyapi.com**: Operates entirely within the free tier.
- **n8n**: Tested for standard n8n Cloud trial and free self-hosted Docker environments.
- **LLM**: Compatible with free Google Gemini API, free n8n AI starter credits, or local Ollama instances.
