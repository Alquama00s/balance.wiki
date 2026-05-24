# ERD

```mermaid
%% Common columns for all entities:
%% UUID created_by
%% UUID updated_by
%% UUID deleted_by
%% datetime created_at
%% datetime updated_at
%% datetime deleted_at
%% boolean enabled

erDiagram
  CURRENCIES {
      CHAR3 code PK
      VARCHAR name
      VARCHAR symbol
      SMALLINT decimal_places
  }

  ACCOUNT_TYPES {
      SMALLINT id PK
      VARCHAR code UK
      VARCHAR display_name
  }

  ACCOUNTS {
      UUID id PK
      UUID owner_id FK

      VARCHAR name
      TEXT description
      BOOLEAN is_archived

      TIMESTAMP created_at
      TIMESTAMP updated_at
  }

  SUB_ACCOUNTS {
      UUID id PK
      UUID parent_account_id FK
      SMALLINT account_type_id FK
      CHAR3 currency_code FK

      VARCHAR name
      TEXT description
      
      NUMERIC opening_balance
      NUMERIC current_balance

      BOOLEAN is_archived
      VARCHAR associated_color
      
      TIMESTAMP created_at
      TIMESTAMP updated_at
  }

  ACCOUNT_BALANCES {
      UUID sub_account_id PK,FK

      NUMERIC available_balance
      NUMERIC cleared_balance

      TIMESTAMP updated_at
  }

  TRANSACTIONS {
      UUID id PK
      UUID sub_account_id FK
      UUID category_id FK

      NUMERIC amount
      VARCHAR transaction_type

      TEXT description

      TIMESTAMP transaction_time
      TIMESTAMP created_at
  }

  CATEGORIES {
      UUID id PK
      UUID parent_category_id FK

      VARCHAR name
      VARCHAR category_type
  }

  TRANSFERS {
      UUID id PK

      UUID from_sub_account_id FK
      UUID to_sub_account_id FK

      NUMERIC amount

      TIMESTAMP transfer_time

      TEXT note
  }

  BUDGETS {
      UUID id PK

      UUID category_id FK
      CHAR3 currency_code FK

      VARCHAR name

      NUMERIC amount_limit

      DATE start_date
      DATE end_date

      TIMESTAMP created_at
  }

  GOALS {
      UUID id PK

      UUID sub_account_id FK  
      CHAR3 currency_code FK

      VARCHAR name

      NUMERIC target_amount
      NUMERIC current_amount

      DATE target_date

      BOOLEAN completed

      TIMESTAMP created_at
  }

  RECURRING_TRANSACTIONS {
      UUID id PK

      UUID sub_account_id FK
      UUID category_id FK

      NUMERIC amount

      VARCHAR frequency
      VARCHAR transaction_type

      TEXT description

      DATE start_date
      DATE end_date

      TIMESTAMP next_execution_at
      BOOLEAN active
  }

  TAGS {
      UUID id PK
      VARCHAR name UK
      TEXT description
  }

  SUB_ACCOUNT_TAGS {
      UUID sub_account_id FK
      UUID tag_id FK
  }

  AUDIT_LOGS {
      UUID id PK

      VARCHAR entity_type
      UUID entity_id

      VARCHAR action_type

      JSONB old_value
      JSONB new_value

      TIMESTAMP created_at
  }


  %% Relationships

  ACCOUNT_TYPES ||--o{ SUB_ACCOUNTS : defines

  CURRENCIES ||--o{ SUB_ACCOUNTS : uses
  CURRENCIES ||--o{ BUDGETS : uses
  CURRENCIES ||--o{ GOALS : uses

  ACCOUNTS ||--o{ SUB_ACCOUNTS : contains

  SUB_ACCOUNTS ||--|| ACCOUNT_BALANCES : has

  SUB_ACCOUNTS ||--o{ TRANSACTIONS : records

  CATEGORIES ||--o{ TRANSACTIONS : categorizes

  CATEGORIES ||--o{ CATEGORIES : parent_of

  SUB_ACCOUNTS ||--o{ TRANSFERS : source_sub_account
  SUB_ACCOUNTS ||--o{ TRANSFERS : destination_sub_account

  CATEGORIES ||--o{ BUDGETS : budget_for

  SUB_ACCOUNTS ||--o{ GOALS : saves_for

  SUB_ACCOUNTS ||--o{ RECURRING_TRANSACTIONS : schedules

  CATEGORIES ||--o{ RECURRING_TRANSACTIONS : classifies

  TAGS ||--o{ SUB_ACCOUNT_TAGS : defines
  SUB_ACCOUNTS ||--o{ SUB_ACCOUNT_TAGS : tagged_with

```

## Entity explanations

The following sections describe each entity from the ERD in detail: purpose, important columns, constraints/behaviour, suggested indexes, business rules and edge cases to consider during implementation.

### CURRENCIES
- Purpose: canonical list of currencies used across the system (budgets, goals, amounts).
- Important columns: `code` (CHAR3, PK), `name`, `symbol`, `decimal_places`.
- Constraints/behaviour: `code` should be stable (ISO-4217 style) and upper-cased; `decimal_places` drives formatting/validation of monetary values.
- Suggested indexes: primary key on `code`.
- Business rules: all money columns must reference an existing currency; conversions require explicit FX handling outside this table.
- Edge cases: support for currencies with non-standard decimal places (crypto) — ensure `decimal_places` is flexible.

### ACCOUNT_TYPES
- Purpose: classify sub-account behavior (e.g., CHECKING, SAVINGS, CREDIT_CARD).
- Important columns: `id` (SMALLINT PK), `code` (unique), `display_name`.
- Constraints/behaviour: unique `code` used by business logic to drive behavior (limits, interest rules).
- Suggested indexes: unique index on `code`.
- Business rules: adding a new type may require application changes.

### ACCOUNTS
- Purpose: logical container or owner for one or many `SUB_ACCOUNTS` (e.g., a user's account or household).
- Important columns: `id` (UUID PK), `owner_id` (FK to user/tenant), `name`, `description`, `is_archived`, `created_at`, `updated_at`.
- Constraints/behaviour: `owner_id` should reference the identity table in the application; archival should not automatically delete financial data.
- Suggested indexes: `owner_id`, `(owner_id, is_archived)`.
- Business rules: archiving an `ACCOUNT` should define behavior for child `SUB_ACCOUNTS` (cascade-archive, prevent new children, or leave children intact).

### SUB_ACCOUNTS
- Purpose: primary operational account entity — holds balances, receives transactions, is the subject of transfers, goals and recurring transactions.
- Important columns: `id` (UUID PK), `parent_account_id` (FK to ACCOUNTS), `account_type_id` (FK), `currency_code` (FK to CURRENCIES), `name`, `description`, `opening_balance`, `current_balance`, `is_archived`, `associated_color`, timestamps.
- Constraints/behaviour: `parent_account_id` links this sub-account to its container; `current_balance` should be the result of applying transactions to `opening_balance` (either maintained transactionally or via reconciliation processes).
- Suggested indexes: `parent_account_id`, `account_type_id`, `currency_code`, and `(parent_account_id, is_archived)`.
- Business rules: archiving should block new transactions; currency mismatches require explicit FX handling on transfers.
- Edge cases: concurrent balance updates require transactional/locking strategies; multi-currency transfers require mapping or denial.

### ACCOUNT_BALANCES
- Purpose: store a quick-access balance snapshot per `SUB_ACCOUNT` for performance (available vs cleared balances).
- Important columns: `sub_account_id` (PK, FK), `available_balance`, `cleared_balance`, `updated_at`.
- Constraints/behaviour: one-to-one with `SUB_ACCOUNTS` (PK on `sub_account_id`); keep consistent with posted `TRANSACTIONS` via immediate update or scheduled reconciliation.
- Suggested indexes: primary key on `sub_account_id`.
- Business rules: `available_balance` may subtract pending holds; `cleared_balance` reflects settled amounts.

### TRANSACTIONS
- Purpose: immutable ledger of debits/credits applied to `SUB_ACCOUNTS`.
- Important columns: `id` (UUID PK), `sub_account_id` (FK), `category_id` (FK), `amount`, `transaction_type`, `description`, `transaction_time`, `created_at`.
- Constraints/behaviour: amount may be signed or use `transaction_type` to indicate debit/credit; transactions should be append-only and idempotent (use idempotency keys at API layer).
- Suggested indexes: `sub_account_id`, `(sub_account_id, transaction_time)`, `category_id`.
- Business rules: posting a transaction should update balance snapshots atomically or be reconciled by a worker.
- Edge cases: reversals should be modelled (reverse transaction) rather than mutating historic records.

### CATEGORIES
- Purpose: hierarchical classification for transactions, budgets and recurring transactions.
- Important columns: `id` (UUID PK), `parent_category_id` (FK), `name`, `category_type`.
- Constraints/behaviour: prevent cycles in parent references; `category_type` can be used to distinguish income/expense/transfer.
- Suggested indexes: `parent_category_id`, `category_type`.

### TRANSFERS
- Purpose: represent a funds movement between two `SUB_ACCOUNTS`.
- Important columns: `id` (UUID PK), `from_sub_account_id` (FK), `to_sub_account_id` (FK), `amount`, `transfer_time`, `note`.
- Constraints/behaviour: a transfer should be atomic (both sides succeed or fail) and typically produces two ledger entries (debit + credit) in `TRANSACTIONS`.
- Suggested indexes: `from_sub_account_id`, `to_sub_account_id`, `transfer_time`.
- Edge cases: cross-currency transfers require FX support; disallow transfers to the same sub-account if undesired.

### BUDGETS
- Purpose: planned spending limits over a time window for a category and currency.
- Important columns: `id` (UUID PK), `category_id` (FK), `currency_code` (FK), `name`, `amount_limit`, `start_date`, `end_date`, `created_at`.
- Constraints/behaviour: budgets typically aggregate transactions by category within their period; recurrence is not encoded here (if required add recurrence fields).
- Suggested indexes: `category_id`, `(category_id, start_date, end_date)`.
- Business rules: enforcement is application-level (warnings or blocking transactions when limits are exceeded).

### GOALS
- Purpose: savings targets used to track accumulation toward `target_amount`.
- Important columns: `id` (UUID PK), `sub_account_id` (FK), `currency_code` (FK), `name`, `target_amount`, `current_amount`, `target_date`, `completed`, `created_at`.
- Constraints/behaviour: current ERD ties goals to a single `SUB_ACCOUNT` via `sub_account_id`. If you want global goals, consider making `sub_account_id` nullable.
- Suggested indexes: `sub_account_id`, `currency_code`, `completed`.
- Business rules: mark `completed` when `current_amount >= target_amount`; `current_amount` may be derived from transactions rather than stored.
- Edge cases: multi-account goals require a many-to-many mapping table (not present in current ERD).

### RECURRING_TRANSACTIONS
- Purpose: schedule repeating transactions (subscriptions, salaries, etc.).
- Important columns: `id` (UUID PK), `sub_account_id` (FK), `category_id` (FK), `amount`, `frequency`, `transaction_type`, `description`, `start_date`, `end_date`, `next_execution_at`, `active`.
- Constraints/behaviour: scheduler workers should select active items where `next_execution_at <= now()` and atomically create transactions and update `next_execution_at`.
- Suggested indexes: `active`, `next_execution_at`, `sub_account_id`.
- Edge cases: timezone handling for execution times, idempotency for worker failures.

### TAGS
- Purpose: user-facing labels to categorise `SUB_ACCOUNTS` (and extendable to other entities).
- Important columns: `id` (UUID PK), `name` (unique), `description`.
- Constraints/behaviour: enforce unique names (case-normalize if tenant-scoped naming rules apply).

### SUB_ACCOUNT_TAGS
- Purpose: many-to-many join between `SUB_ACCOUNTS` and `TAGS`.
- Important columns: `sub_account_id` (FK), `tag_id` (FK).
- Constraints/behaviour: add a composite unique constraint `(sub_account_id, tag_id)` to avoid duplicates; optionally store `created_at` and `created_by` for audit.

### AUDIT_LOGS
- Purpose: generic audit trail to capture changes across entities.
- Important columns: `id` (UUID PK), `entity_type`, `entity_id`, `action_type`, `old_value` (JSONB), `new_value` (JSONB), `created_at`.
- Constraints/behaviour: include `performed_by` if you want to track actor; keep retention/archival policies to avoid unbounded growth.
- Suggested indexes: `created_at` for retention queries and GIN indexes on JSONB fields if searching them frequently.

## Relationships & implementation notes
- `ACCOUNTS` contain many `SUB_ACCOUNTS` (grouping/ownership).
- All operational financial data (balances, transactions, transfers, goals, recurring transactions) reference `SUB_ACCOUNTS` to centralize money movement at that entity.
- `CATEGORIES` are used for classification across transactions, budgets and recurring transactions.
- `TAGS` provide flexible categorisation of `SUB_ACCOUNTS` via `SUB_ACCOUNT_TAGS`.

Practical implementation guidance:
- Monetary types: use a consistent `NUMERIC(precision, scale)` across the DB and validate against `CURRENCIES.decimal_places`.
- Foreign keys: add FK constraints and prefer NO ACTION on delete for ledger tables to preserve historical data.
- Concurrency: use DB transactions or optimistic locking (version/update timestamps) for balance updates.
- Audit: use `AUDIT_LOGS` or DB triggers to capture critical changes; ensure audits are written reliably.
- Scheduling: recurring transactions should be processed by a worker that selects by `next_execution_at` and `active` and uses idempotency keys to avoid duplicates.

If you want, I can now:
- commit a small Liquibase changelog template for any required schema changes,
- make `GOALS.sub_account_id` explicitly nullable in the ERD and provide a migration plan,
- or run a code search to list places in the repository that reference `account_id`/`sub_account_id` to prepare implementation tasks.
