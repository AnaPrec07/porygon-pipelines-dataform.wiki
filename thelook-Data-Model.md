## Database Schema Documentation

### Tables

#### **trx_fct** (Transaction Fact Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `order_id` | integer | Primary Key | Unique identifier for an order |
| `product_id` | integer | Primary Key | Unique identifier for a product |
| `inventory_item_id` | integer | Primary Key | Unique identifier for an inventory item |
| `user_id` | integer | | Unique identifier for a user |
| `date` | date | | Transaction date |
| `sale_price` | NUMERIC | | Sale price of the item in USD |

#### **inventory_dim** (Inventory Dimension Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `inventory_item_id` | integer | Primary Key | Unique identifier for an inventory item |
| `date_created` | date | | Date when the inventory item was created |
| `date_sold` | date | | Date when the inventory item was sold |

#### **event_fct** (Event Fact Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `event_id` | integer | Primary Key | Unique identifier for an event |
| `user_id` | integer | | Unique identifier for a user |
| `sequence_number` | integer | | Sequence number for ordering events within a session |
| `session_id` | integer | | Unique identifier for a session |
| `date_created` | date | | Date when the event was created |
| `traffic_source` | string | | Source of the traffic (e.g., 'Organic', 'Email') |
| `uri` | string | | URI associated with the event |
| `event_type` | string | | Type of event (e.g., 'cancel', 'purchase') |

#### **order_dim** (Order Dimension Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `order_id` | integer | Primary Key | Unique identifier for an order |
| `status` | string | | Status of the order (e.g., 'completed', 'canceled') |
| `date_created` | date | | Date when the order was created |
| `date_returned` | date | | Date when the order was returned |
| `date_shipped` | date | | Date when the order was shipped |
| `date_delivered` | date | | Date when the order was delivered |
| `num_of_item` | integer | | Number of items in the order |
| `order_processing_time` | time | | Time taken to process the order |
| `order_transit_time` | time | | Time taken for order transit |
| `order_lead_time` | time | | Total lead time for the order |

#### **product_dim** (Product Dimension Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `product_id` | integer | Primary Key | Unique identifier for a product |
| `cost` | NUMERIC | | Cost of the product in USD |
| `category` | string | | Category of the product |
| `brand` | string | | Brand of the product |
| `retail_price` | NUMERIC | | Retail price of the product in USD |
| `product_markup` | NUMERIC | | Markup amount for the product |
| `department` | string | | Department of the product |

#### **user_dim** (User Dimension Table)
| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | integer | Primary Key | Unique identifier for a user |
| `age` | integer | | Age of the user |
| `gender` | string | | Gender of the user |
| `country` | string | | Country of the user |
| `market` | string | | Market segment of the user |
| `demographic_segment` | string | | Demographic segment classification |
| `date_created` | date | | Date when the user account was created |

### Relationships

#### Transaction Fact Relationships
- `trx_fct.order_id` → `order_dim.order_id` (Many-to-One)
- `trx_fct.product_id` → `product_dim.product_id` (Many-to-One)
- `trx_fct.inventory_item_id` → `inventory_dim.inventory_item_id` (One-to-One)
- `trx_fct.user_id` → `user_dim.user_id` (Many-to-One)

#### Event Fact Relationships
- `event_fct.user_id` → `user_dim.user_id` (Many-to-One)

### Schema Diagram (Mermaid)

```mermaid
erDiagram
    trx_fct ||--o{ order_dim : "order_id"
    trx_fct ||--o{ product_dim : "product_id"
    trx_fct ||--|| inventory_dim : "inventory_item_id"
    trx_fct ||--o{ user_dim : "user_id"
    event_fct ||--o{ user_dim : "user_id"
    
    trx_fct {
        integer order_id PK
        integer product_id PK
        integer inventory_item_id PK
        integer user_id
        date date
        numeric sale_price
    }
    
    inventory_dim {
        integer inventory_item_id PK
        date date_created
        date date_sold
    }
    
    event_fct {
        integer event_id PK
        integer user_id
        integer sequence_number
        integer session_id
        date date_created
        string traffic_source
        string uri
        string event_type
    }
    
    order_dim {
        integer order_id PK
        string status
        date date_created
        date date_returned
        date date_shipped
        date date_delivered
        integer num_of_item
        time order_processing_time
        time order_transit_time
        time order_lead_time
    }
    
    product_dim {
        integer product_id PK
        numeric cost
        string category
        string brand
        numeric retail_price
        numeric product_markup
        string department
    }
    
    user_dim {
        integer user_id PK
        integer age
        string gender
        string country
        string market
        string demographic_segment
        date date_created
    }
```

### Notes
- **Fact Tables**: `trx_fct` and `event_fct` contain transactional/event data
- **Dimension Tables**: `order_dim`, `product_dim`, `user_dim`, and `inventory_dim` contain descriptive attributes
- **Composite Primary Key**: `trx_fct` uses a composite primary key of `order_id`, `product_id`, and `inventory_item_id`
- **Data Types**: Fixed typos in original schema (`ingeger` → `integer`, `integetr` → `integer`)


### References:
For more information please visit: https://dbdocs.io/anamargaritapreciado/thelook?view=changelog