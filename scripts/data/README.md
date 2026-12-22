# 🗂️ Mock Data

Data model, event format and static data for the Kwik-E-Mart (sales) and Kwik-E-Chain (DonutCoin transactions) datasets.  
Everything here is fictional and inspired by The Simpsons 🍩

| File | What it is |
| --- | --- |
| [users.jsonl](./users.jsonl) | Customers, and also the people sending and receiving DONU |
| [products.jsonl](./products.jsonl) | Products sold at the Kwik-E-Mart |
| [employees.jsonl](./employees.jsonl) | People working at the Kwik-E-Mart |

## Data Model

```mermaid
erDiagram
    USERS ||--o{ SALES : purchases
    PRODUCTS ||--o{ SALES : contains
    EMPLOYEES ||--o{ SALES : handles
    USERS ||--o{ TRANSACTIONS : sends
    USERS ||--o{ TRANSACTIONS : receives

    classDef static fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef generated fill:#ffedd5,stroke:#ea580c,color:#431407
    class USERS,PRODUCTS,EMPLOYEES static
    class SALES,TRANSACTIONS generated
```

- 🔵 **Blue: static tables**, the files in this folder.
- 🟠 **Orange: generated tables**, created by scripts. Not available yet, only the model is defined.

<details>
<summary>Detailed Data Model 👇</summary>

```mermaid
erDiagram
    USERS ||--o{ SALES : user_id
    PRODUCTS ||--o{ SALES : product_id
    EMPLOYEES ||--o{ SALES : employee_id
    USERS ||--o{ TRANSACTIONS : "from"
    USERS ||--o{ TRANSACTIONS : "to"

    USERS {
        uuid user_id PK
        string user_name
        date birth_date "Calendar date; not later than the sale date"
        string gender "male or female"
        string city
        string state "NT for the fictional cities"
        string country "ISO 3166-1 alpha-2 code, e.g. BR"
    }

    PRODUCTS {
        uuid product_id PK
        string product_name
        string category
        decimal base_price "DECIMAL(18,2); nonnegative list price per unit, excluding tax"
    }

    EMPLOYEES {
        uuid employee_id PK
        string employee_name
        string role "Job title, e.g. cashier"
    }

    SALES {
        uuid sale_id PK
        uuid user_id FK
        uuid product_id FK
        uuid employee_id FK "Employee who handled the sale"
        timestamp sale_ts "Sale instant, normalized to UTC"
        long quantity "Whole units, minimum 1"
        decimal unit_price "DECIMAL(18,2); nonnegative price per unit, excluding tax"
        decimal discount_pct "DECIMAL(6,5); fraction from 0 to 1"
        decimal tax_amount "DECIMAL(18,2); nonnegative total tax on this row"
    }

    TRANSACTIONS {
        string transaction_id PK "64-character SHA-256 hex identifier"
        timestamp timestamp "Transfer instant, normalized to UTC"
        uuid from FK "Sender user_id"
        uuid to FK "Receiver user_id; different from sender"
        decimal amount "DECIMAL(18,5); positive DONU amount"
        string currency "DONU"
        decimal fee "DECIMAL(18,5); 5 percent of amount, rounded half-up"
    }

    classDef static fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef generated fill:#ffedd5,stroke:#ea580c,color:#431407
    class USERS,PRODUCTS,EMPLOYEES static
    class SALES,TRANSACTIONS generated
```

</details>

- The same person can be a user and an employee (e.g. Apu). Each table has its own id, and nothing links them.
- `transaction_id` is the sha256 of `from::to::amount::timestamp`. Write the amount as a plain decimal, without trailing zeros or exponent (`7.5`, not `7.50000`).

## Event Format

The files are [JSON Lines](https://jsonlines.org): one event per line, each one saying what changed in a table row.  
The events have the same shape as the ones [Debezium](https://debezium.io/documentation/reference/stable/connectors/postgresql.html#postgresql-events) sends when it reads changes from a PostgreSQL database.

<details>
<summary>Event Fields 👇</summary>

| Field | What it is |
| --- | --- |
| `before` | Full row before the change, `null` on `r` and `c` |
| `after` | Full row after the change, `null` on `d` |
| `op` | What happened to the row, see [Operations](#operations) |
| `ts_ms`, `ts_us`, `ts_ns` | When Debezium processed the event, in milli, micro and nanoseconds since 1970-01-01 |
| `transaction` | Transaction details, always `null` (off by default in Debezium) |
| `source.version`, `source.connector` | Debezium version and connector type |
| `source.name`, `source.db` | `kwik_e_mart` for users, products, employees and sales. `kwik_e_chain` for transactions |
| `source.schema`, `source.table` | Table the row belongs to |
| `source.ts_ms`, `source.ts_us`, `source.ts_ns` | When the row changed in the database |
| `source.snapshot` | `"false"` for normal changes. Snapshot rows have `"true"`, or a text marking the first and last ones |
| `source.lsn` | Position in the database log. A bigger number means a later change, and all snapshot rows share the same one |
| `source.sequence` | Last committed position and current position in the log, as text |
| `source.txId` | Database transaction that made the change |
| `source.xmin` | Always `null` (off by default in Debezium) |

Dates, like `birth_date`, are the number of days since 1970-01-01. This is the Debezium default.  
Timestamps, like `sale_ts`, are text in UTC (`2026-04-01T10:00:00Z`).

</details>

<details>
<summary>Debezium settings that give this format 👇</summary>

| Setting | Value | Effect |
| --- | --- | --- |
| `decimal.handling.mode` | `double` | Decimals are JSON numbers, instead of encoded bytes |
| `tombstones.on.delete` | `false` | No extra empty message after a delete |
| `value.converter.schemas.enable` | `false` | No `schema` block repeated in every message |
| `REPLICA IDENTITY` (PostgreSQL) | `FULL` | `before` has the full row |

Everything else is the default. The files have only the message value, not the key.

</details>

### Operations

The `op` field says what happened to the row:

- `r` (read): the row already existed when the snapshot was taken.
- `c` (create): a new row was inserted.
- `u` (update): an existing row changed.
- `d` (delete): the row was removed.

## Ids That Are Safe to Use

Generating sales or transactions? Only use ids that are in the snapshot (`op = r`) and are never deleted.  
This way every id exists at any date, and the joins always work.

```bash
# Ids that are safe to use 👇
jq -rs '(map(select(.op == "d").before.user_id)) as $deleted
    | map(select(.op == "r").after.user_id) - $deleted | .[]' users.jsonl
```
