# Data Table Schema Design & Architecture

## 1. Overview
The **Currency Converter** system relies on a centralized n8n Data Table named `exchange_rates` to decouple daily rate ingestion (Workflow 1) from user-facing real-time chat conversions (Workflow 2). This architecture ensures low-latency querying, high availability during upstream API outages, and strict rate freshness auditing.

---

## 2. Table Definition: `exchange_rates`

### Schema Specification
| Column Name | n8n Data Type | Storage Type | Constraints | Description |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `uuid` / `string` | UUIDv4 / PK | Primary Key, Auto-generated | Unique record identifier |
| `base_currency` | `string` | VARCHAR(3) | NOT NULL, Indexed | ISO-4217 code of base currency (e.g., `USD`) |
| `currency_code` | `string` | VARCHAR(3) | NOT NULL, Indexed | ISO-4217 code of target currency (e.g., `EUR`) |
| `rate_to_base` | `number` | DECIMAL(18, 10) | NOT NULL, Positive | Exchange rate: units of `currency_code` per 1 `base_currency` |
| `fetched_at` | `datetime` / `string` | ISO 8601 UTC | NOT NULL | Timestamp when the rate was ingested from upstream |

### Constraints & Indexes
- **Composite Unique Logical Key**: `(base_currency, currency_code)`
  - Guarantees that at any given moment, there is at most one active exchange rate for a specific base-quote pair.
  - Used by Workflow 1 for in-memory upsert matching and deduplication.

---

## 3. Schema Rationale & Design Trade-Offs

### Normalized Tall/Long Format vs. Denormalized Wide Format

| Dimension | Normalized Tall Format (Chosen) | Denormalized Wide Format (Rejected) |
| :--- | :--- | :--- |
| **Schema Structure** | One row per currency pair (`USD-EUR`, `USD-GBP`, `USD-JPY`) | One giant row with columns for every currency (`EUR`, `GBP`, `JPY`, ...) |
| **Extensibility** | **Zero schema migration required** when upstream API adds new currencies (e.g., crypto, exotic fiat). | Requires altering table columns dynamically whenever a currency is added or removed. |
| **Sparse Data / Nulls** | No null values. Each row contains guaranteed complete data. | Highly sparse if specific currencies are missing from an API batch. |
| **Query Performance** | Direct hash map lookup by `currency_code` ($O(1)$ in memory). | Requires dynamic property traversal or unbounded column projections. |
| **Auditability & Freshness** | Granular per-currency `fetched_at` timestamps. | A single timestamp for the entire row; cannot represent per-rate sync differences. |

---

## 4. Cross-Rate Calculation Mathematics

Because the external API (`freecurrencyapi.com`) returns all exchange rates pegged to a configurable base currency (default: `USD`), any arbitrary currency conversion between `FROM` and `TO` is derived algebraically:

### Mathematical Proof
Let:
- $B$ = Base Currency (e.g., `USD`)
- $R_{from}$ = Rate of `FROM` relative to $B$ (i.e., $1\ B = R_{from}\text{ FROM}$)
- $R_{to}$ = Rate of `TO` relative to $B$ (i.e., $1\ B = R_{to}\text{ TO}$)

Therefore:
$$1\text{ FROM} = \frac{1}{R_{from}}\ B$$
$$1\text{ FROM} = \frac{1}{R_{from}} \times R_{to}\text{ TO} = \frac{R_{to}}{R_{from}}\text{ TO}$$

### Final Cross-Rate Formula
$$\text{CrossRate}(FROM \to TO) = \frac{R_{to}}{R_{from}}$$
$$\text{Converted Amount} = \text{Amount} \times \text{CrossRate}(FROM \to TO)$$

### Rate Freshness Rule
When converting between two currencies, the data freshness timestamp reported to the user is defined by the **oldest** (least recently updated) rate between the two:
$$\text{Effective Freshness} = \min(\text{fetched\_at}_{from}, \text{fetched\_at}_{to})$$

---

## 5. Upsert & Idempotency Strategy

Workflow 1 enforces safe upsert mechanics:
1. **Fetch & Validate**: Ingest the latest rates batch from `freecurrencyapi.com`.
2. **Read Current State**: Retrieve all existing rows from `exchange_rates` for `base_currency`.
3. **In-Memory Diffing**:
   - Compare incoming keys against existing database keys.
   - Separate into `updates` (rows with existing `id`) and `inserts` (new currencies).
4. **Atomic Batch Execution**: Execute updates and inserts. If the API fails mid-flight or returns an error status, the table is untouched and existing valid rates remain intact.
