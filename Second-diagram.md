```mermaid
graph TB
    %% ====== External Data Sources ======
    subgraph "Data Sources"
        PUB_DATA[("![BigQuery Logo](https://upload.wikimedia.org/wikipedia/commons/6/6b/Google_BigQuery_Logo.svg)<br/>**BigQuery Public Dataset**<br/>thelook_ecommerce<br/><i>Raw E-commerce Data</i>")]
        CONFIG[("![Cloud Storage Logo](https://upload.wikimedia.org/wikipedia/commons/2/2d/Google_Cloud_Storage_Logo.svg)<br/>**Cloud Storage**<br/><i>Business Config Files</i>")]
    end

    %% ====== Ingestion & Processing ======
    subgraph "Data Processing"
        PUBSUB[("![Pub/Sub Logo](https://upload.wikimedia.org/wikipedia/commons/1/1a/Google_Cloud_PubSub_Logo.svg)<br/>**Pub/Sub**<br/><i>Streaming & Messaging</i>")]
        DATAFORM[("![Dataform Logo](https://avatars.githubusercontent.com/u/50347103?s=200&v=4)<br/>**Google Dataform**<br/><i>SQL-based Data Transformation (ETL)</i>")]
    end

    %% ====== Data Warehouse ======
    subgraph "Data Warehouse"
        BIGQUERY[("![BigQuery Logo](https://upload.wikimedia.org/wikipedia/commons/6/6b/Google_BigQuery_Logo.svg)<br/>**Google BigQuery**<br/><i>Central Analytical Data Store</i>")]
    end

    %% ====== Security & Governance ======
    subgraph "Security & Governance"
        IAM[("![GCP IAM Logo](https://upload.wikimedia.org/wikipedia/commons/6/6c/Google_Cloud_Identity_Access_Management_Logo.svg)<br/>**IAM & Data Governance**<br/><i>Access Control, Permissions, Audit</i>")]
    end

    %% ====== Analytics & Visualization ======
    subgraph "Business Intelligence"
        LOOKER[("![Looker Studio Logo](https://upload.wikimedia.org/wikipedia/commons/1/1f/Looker_logo.svg)<br/>**Looker Studio**<br/><i>Interactive Dashboards & Reports</i>")]
    end

    %% ====== Stakeholders ======
    subgraph "Stakeholders"
        ANALYST[("👩‍💻 **Data Analyst**<br/><i>Builds Reports</i>")]
        SCIENTIST[("🧠 **Data Scientist**<br/><i>Explores Datasets</i>")]
        EXEC[("💼 **Business Stakeholder**<br/><i>Decision Making</i>")]
    end

    %% ====== Data Flow Connections ======
    PUB_DATA -->|Batch Data| DATAFORM
    CONFIG -->|Configuration Files| DATAFORM
    PUBSUB -->|Streaming Data| DATAFORM
    DATAFORM -->|Transformed Data| BIGQUERY
    BIGQUERY -->|Analytics Data| LOOKER
    IAM -.-> BIGQUERY
    IAM -.-> LOOKER

    LOOKER --> ANALYST
    LOOKER --> SCIENTIST
    LOOKER --> EXEC

    %% ====== Styling ======
    classDef sourceStyle fill:#E6E9F5,stroke:#4B0082,stroke-width:2px,color:#000
    classDef processStyle fill:#DCE9F9,stroke:#1B4F72,stroke-width:2px,color:#000
    classDef storageStyle fill:#E1EAF7,stroke:#154360,stroke-width:2px,color:#000
    classDef securityStyle fill:#E8E8E8,stroke:#5A5A5A,stroke-width:2px,color:#000
    classDef analyticsStyle fill:#F1E7F7,stroke:#6A0DAD,stroke-width:2px,color:#000
    classDef stakeholderStyle fill:#F8F9FA,stroke:#6C757D,stroke-width:1.5px,color:#000

    class PUB_DATA,CONFIG sourceStyle
    class PUBSUB,DATAFORM processStyle
    class BIGQUERY storageStyle
    class IAM securityStyle
    class LOOKER analyticsStyle
    class ANALYST,SCIENTIST,EXEC stakeholderStyle
```