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
The format follows [Debezium's PostgreSQL events](https://debezium.io/documentation/reference/stable/connectors/postgresql.html#postgresql-events), a tool that reads changes from a database and publishes them as messages.

| Field | What it is |
| --- | --- |
| `before` | Full row before the change, `null` on `r` and `c` |
| `after` | Full row after the change, `null` on `d` |
| `op` | `r` = snapshot (row already existed), `c` = insert, `u` = update, `d` = delete |
| `ts_ms` | When the event was captured, epoch milliseconds |
| `source.connector` | Always `postgresql` |
| `source.name`, `source.db` | `kwik_e_mart` for users, products, employees and sales. `kwik_e_chain` for transactions |
| `source.schema` | Always `public` |
| `source.table` | `users`, `products`, `employees`, `sales` or `transactions` |
| `source.lsn` | Position in the database log. A bigger number means a later change |
| `source.ts_ms` | When the row changed in the database, epoch milliseconds |

### Rules

- **Order:** files are sorted by `source.lsn`. Only compare it between events of the same table.
- **Decimals:** JSON numbers (`12.5`). Declare the column as `DECIMAL` when reading, because letting the reader guess the type gives you a float.
- **Dates:** `YYYY-MM-DD` strings.
- **Timestamps:** ISO 8601 strings in UTC (`2026-04-01T10:00:00Z`).
- **Business time is not change time:** `sale_ts` is when the sale happened, `source.ts_ms` is when the row changed. A sale from April can be fixed in June.

<details>
<summary>Differences from the real Debezium 👇</summary>

- Only the event value is stored: no message key, and no `schema` / `payload` wrapper.
- No tombstones (the extra empty message sent after a delete).
- Dates are strings. By default, Debezium sends the number of days since 1970-01-01.
- Decimals are plain numbers. By default, Debezium sends them as encoded bytes.
- `source` has only the fields listed above.
- `before` is always the full row. In PostgreSQL this needs `REPLICA IDENTITY FULL`.

</details>

### Examples

<details>
<summary>Snapshot (<code>r</code>) 👇</summary>

```json
{
  "before": null,
  "after": {
    "product_id": "4edc9de3-8177-47d9-b1dc-e6b08a8ed686",
    "product_name": "Squishee",
    "category": "beverages",
    "base_price": 1.99
  },
  "source": {
    "connector": "postgresql",
    "name": "kwik_e_mart",
    "db": "kwik_e_mart",
    "schema": "public",
    "table": "products",
    "lsn": 1501,
    "ts_ms": 1774915200000
  },
  "op": "r",
  "ts_ms": 1774915200100
}
```

</details>

<details>
<summary>Insert (<code>c</code>) 👇</summary>

```json
{
  "before": null,
  "after": {
    "product_id": "ddf8b729-2c63-4154-8698-5eaa67f43bb2",
    "product_name": "Tomacco Juice",
    "category": "beverages",
    "base_price": 3.29
  },
  "source": {
    "connector": "postgresql",
    "name": "kwik_e_mart",
    "db": "kwik_e_mart",
    "schema": "public",
    "table": "products",
    "lsn": 1566,
    "ts_ms": 1777883400000
  },
  "op": "c",
  "ts_ms": 1777883400100
}
```

</details>

<details>
<summary>Update (<code>u</code>) 👇</summary>

```json
{
  "before": {
    "product_id": "4edc9de3-8177-47d9-b1dc-e6b08a8ed686",
    "product_name": "Squishee",
    "category": "beverages",
    "base_price": 1.99
  },
  "after": {
    "product_id": "4edc9de3-8177-47d9-b1dc-e6b08a8ed686",
    "product_name": "Squishee",
    "category": "beverages",
    "base_price": 2.19
  },
  "source": {
    "connector": "postgresql",
    "name": "kwik_e_mart",
    "db": "kwik_e_mart",
    "schema": "public",
    "table": "products",
    "lsn": 1562,
    "ts_ms": 1775725200000
  },
  "op": "u",
  "ts_ms": 1775725200100
}
```

</details>

<details>
<summary>Delete (<code>d</code>) 👇</summary>

```json
{
  "before": {
    "product_id": "df98c996-4a28-4ef2-8553-845c0d9cb368",
    "product_name": "Powersauce Bar",
    "category": "snacks",
    "base_price": 2.49
  },
  "after": null,
  "source": {
    "connector": "postgresql",
    "name": "kwik_e_mart",
    "db": "kwik_e_mart",
    "schema": "public",
    "table": "products",
    "lsn": 1573,
    "ts_ms": 1779958800000
  },
  "op": "d",
  "ts_ms": 1779958800100
}
```

</details>

## Static Data

The snapshot is from `2026-03-31T00:00:00Z`, and the changes happen from April to June 2026.

| File | Snapshot `r` | Updates `u` | Inserts `c` | Deletes `d` | Lines | Rows after all events |
| --- | --- | --- | --- | --- | --- | --- |
| `users.jsonl` | 500 | 5 | 2 | 2 | 509 | 500 |
| `products.jsonl` | 50 | 3 | 1 | 1 | 55 | 50 |
| `employees.jsonl` | 10 | 1 | 1 | 1 | 13 | 10 |

- Users are characters from the show plus invented residents, who have a common first name and a surname from the show.
- These files have only valid events. Duplicates, replays and broken data are not covered here.

> ⚠️ **Generating sales or transactions?** Only use ids that are in the snapshot (`op = r`) and are never deleted.  
> This way every id exists at any date, and the joins always work.

```bash
# Ids that are safe to use 👇
jq -rs '(map(select(.op == "d").before.user_id)) as $deleted
    | map(select(.op == "r").after.user_id) - $deleted | .[]' users.jsonl
```
