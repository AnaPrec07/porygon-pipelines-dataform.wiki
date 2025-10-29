```mermaid
graph TD
    %% External Data Sources
    subgraph "External Data Sources"
        BQ_PUBLIC[BigQuery Public Dataset<br/>thelook_ecommerce]
        CS_CONFIG[Cloud Storage<br/>Business Config Data]
    end

    %% Dataform Processing Layers
    subgraph "Dataform ETL Pipeline"
        subgraph "Source Layer"
            S_USERS[users.sqlx<br/>External Table Declaration]
            S_ORDERS[orders.sqlx<br/>External Table Declaration]
            S_PRODUCTS[products.sqlx<br/>External Table Declaration]
            S_EVENTS[events.sqlx<br/>External Table Declaration]
            S_INVENTORY[inventory_items.sqlx<br/>External Table Declaration]
            S_ORDER_ITEMS[order_items.sqlx<br/>External Table Declaration]
            S_COUNTRY[country_lookup.sqlx<br/>Business Config]
        end

        subgraph "Intermediate Layer (Star Schema)"
            I_USERS_DIM[users_dim.sqlx<br/>User Dimension]
            I_PRODUCTS_DIM[products_dim.sqlx<br/>Product Dimension]
            I_ORDERS_DIM[orders_dim.sqlx<br/>Order Dimension]
            I_INVENTORY_DIM[inventory_dim.sqlx<br/>Inventory Dimension]
            I_EVENTS_FCT[events_fct.sqlx<br/>Events Fact]
            I_TRX_FCT[trx_fct.sqlx<br/>Transaction Fact]
        end

        subgraph "Reporting Layer"
            R_PROFIT_VIEW[profit_view.sqlx<br/>Profit Analytics View]
            R_PROFIT_MATRIX[profit_matrix_view.sqlx<br/>Category Profit Matrix]
        end
    end

    %% BigQuery Data Warehouse
    subgraph "BigQuery Data Warehouse"
        DWH_STAGE[Staging Dataset<br/>Raw Data Storage]
        DWH_CORE[Core Dataset<br/>Dimensional Model]
        DWH_MARTS[Data Marts<br/>Business Views]
    end

    %% Business Intelligence
    subgraph "Business Intelligence"
        LS_EXEC[Looker Studio<br/>Executive Dashboard]
        LS_PROFIT[Looker Studio<br/>Profit Matrix Dashboard]
    end

    %% Shared Components
    subgraph "Shared Components"
        JS_DATES[date_functions.js<br/>Date Utilities]
        JS_DOCS[docs.js<br/>Documentation Constants]
    end

    %% Data Flow Connections
    BQ_PUBLIC --> S_USERS
    BQ_PUBLIC --> S_ORDERS
    BQ_PUBLIC --> S_PRODUCTS
    BQ_PUBLIC --> S_EVENTS
    BQ_PUBLIC --> S_INVENTORY
    BQ_PUBLIC --> S_ORDER_ITEMS
    CS_CONFIG --> S_COUNTRY

    %% Source to Intermediate
    S_USERS --> I_USERS_DIM
    S_PRODUCTS --> I_PRODUCTS_DIM
    S_ORDERS --> I_ORDERS_DIM
    S_INVENTORY --> I_INVENTORY_DIM
    S_EVENTS --> I_EVENTS_FCT
    S_USERS --> I_TRX_FCT
    S_ORDERS --> I_TRX_FCT
    S_PRODUCTS --> I_TRX_FCT
    S_ORDER_ITEMS --> I_TRX_FCT
    S_INVENTORY --> I_TRX_FCT
    S_COUNTRY --> I_TRX_FCT
    S_COUNTRY --> I_USERS_DIM

    %% Intermediate to Reporting
    I_TRX_FCT --> R_PROFIT_VIEW
    I_PRODUCTS_DIM --> R_PROFIT_VIEW
    I_TRX_FCT --> R_PROFIT_MATRIX
    I_PRODUCTS_DIM --> R_PROFIT_MATRIX

    %% Storage in BigQuery
    S_USERS --> DWH_STAGE
    S_ORDERS --> DWH_STAGE
    S_PRODUCTS --> DWH_STAGE
    S_EVENTS --> DWH_STAGE
    S_INVENTORY --> DWH_STAGE
    S_ORDER_ITEMS --> DWH_STAGE
    S_COUNTRY --> DWH_STAGE

    I_USERS_DIM --> DWH_CORE
    I_PRODUCTS_DIM --> DWH_CORE
    I_ORDERS_DIM --> DWH_CORE
    I_INVENTORY_DIM --> DWH_CORE
    I_EVENTS_FCT --> DWH_CORE
    I_TRX_FCT --> DWH_CORE

    R_PROFIT_VIEW --> DWH_MARTS
    R_PROFIT_MATRIX --> DWH_MARTS

    %% BI Consumption
    DWH_MARTS --> LS_EXEC
    DWH_MARTS --> LS_PROFIT

    %% Shared Components Usage
    JS_DATES -.-> I_USERS_DIM
    JS_DATES -.-> I_PRODUCTS_DIM
    JS_DATES -.-> I_ORDERS_DIM
    JS_DATES -.-> I_INVENTORY_DIM
    JS_DATES -.-> I_EVENTS_FCT
    JS_DATES -.-> I_TRX_FCT
    JS_DOCS -.-> I_USERS_DIM
    JS_DOCS -.-> I_PRODUCTS_DIM
    JS_DOCS -.-> I_ORDERS_DIM
    JS_DOCS -.-> I_INVENTORY_DIM
    JS_DOCS -.-> I_EVENTS_FCT
    JS_DOCS -.-> I_TRX_FCT

    %% Styling
    classDef sourceLayer fill:#e1f5fe,stroke:#0277bd,stroke-width:2px
    classDef intermediateLayer fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    classDef reportingLayer fill:#e8f5e8,stroke:#2e7d32,stroke-width:2px
    classDef externalData fill:#fff3e0,stroke:#ef6c00,stroke-width:2px
    classDef bigqueryLayer fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
    classDef biLayer fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    classDef sharedLayer fill:#f1f8e9,stroke:#558b2f,stroke-width:2px

    class S_USERS,S_ORDERS,S_PRODUCTS,S_EVENTS,S_INVENTORY,S_ORDER_ITEMS,S_COUNTRY sourceLayer
    class I_USERS_DIM,I_PRODUCTS_DIM,I_ORDERS_DIM,I_INVENTORY_DIM,I_EVENTS_FCT,I_TRX_FCT intermediateLayer
    class R_PROFIT_VIEW,R_PROFIT_MATRIX reportingLayer
    class BQ_PUBLIC,CS_CONFIG externalData
    class DWH_STAGE,DWH_CORE,DWH_MARTS bigqueryLayer
    class LS_EXEC,LS_PROFIT biLayer
    class JS_DATES,JS_DOCS sharedLayer
```
