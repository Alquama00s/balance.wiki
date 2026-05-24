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