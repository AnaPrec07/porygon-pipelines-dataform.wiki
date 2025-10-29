```mermaid
graph TB
    %% External Data Sources
    subgraph "Data Sources"
        PUB_DATA[("BigQuery Public Dataset<br/>thelook_ecommerce<br/>📊 Raw E-commerce Data")]
        CONFIG[("Cloud Storage<br/>📁 Business Config Files")]
    end

    %% Processing Layer
    subgraph "Data Processing & Transformation"
        DATAFORM[("Google Dataform<br/>🔄 SQL-based ETL<br/>• Git Version Control<br/>• Data Quality Checks<br/>• Dependency Management")]
    end

    %% Storage & Compute
    subgraph "Data Warehouse"
        BIGQUERY[("Google BigQuery<br/>🏬 Serverless Data Warehouse<br/>• Staging Layer<br/>• Dimensional Model<br/>• Analytics Views")]
    end

    %% Analytics & Visualization
    subgraph "Business Intelligence"
        LOOKER[("Looker Studio<br/>📈 Interactive Dashboards<br/>• Executive Summary<br/>• Profit Analysis")]
    end

    %% Shared Components
    subgraph "Utilities & Documentation"
        JS_UTILS[("JavaScript Modules<br/>📝 Shared Functions<br/>• Date Utilities<br/>• Documentation")]
    end

    %% Data Flow
    PUB_DATA -->|Raw Data| DATAFORM
    CONFIG -->|Configuration| DATAFORM
    DATAFORM -->|Transformed Data| BIGQUERY
    BIGQUERY -->|Analytics Data| LOOKER
    JS_UTILS -.->|Utilities| DATAFORM

    %% Technology Labels
    subgraph "Technology Stack"
        TECH1[("🔵 Google Cloud Platform")]
        TECH2[("📊 SQL-First Approach")]
        TECH3[("☁️ Serverless Architecture")]
        TECH4[("🔄 GitOps Workflow")]
    end

    %% Data Pipeline Stages
    classDef sourceStyle fill:#FFF3CD,stroke:#856404,stroke-width:3px
    classDef processStyle fill:#D4EDDA,stroke:#155724,stroke-width:3px
    classDef storageStyle fill:#CCE5FF,stroke:#004085,stroke-width:3px
    classDef analyticsStyle fill:#F8D7DA,stroke:#721C24,stroke-width:3px
    classDef utilsStyle fill:#E2E3E5,stroke:#383D41,stroke-width:2px

    class PUB_DATA,CONFIG sourceStyle
    class DATAFORM processStyle
    class BIGQUERY storageStyle
    class LOOKER analyticsStyle
    class JS_UTILS utilsStyle
```