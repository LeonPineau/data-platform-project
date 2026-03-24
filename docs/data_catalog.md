# Data Catalog

## Entry Data

Here are the schemas of the different schemas of the data that we'll ingest.
Here is some important informations :
- files are in `.tbl` format (sometime zipped)
- files don't have header
- data is delimited by `|`
- 

### customer
---
- **Purpose:** Stores information about customers who place orders in the system, including their account balance, location, and market segment classification.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| c_custkey | VARCHAR | Unique identifier assigned to each customer. |
| c_name | VARVARCHAR | Full name of the customer. |
| c_address | VARCHAR | Postal address of the customer. |
| c_nationkey | VARCHAR | Reference to the nation where the customer is located. |
| c_phone | VARCHAR | Phone number of the customer, typically including a country code. |
| c_acctbal | VARCHAR | Current account balance of the customer. |
| c_mktsegment | VARCHAR | Marketing segment classification used for business analysis. |
| c_comment | VARCHAR(117) | Free text comment providing additional information about the customer. |

### lineitem
---
- **Purpose:** Stores detailed information about each item within an order. This is the largest and most detailed transactional table and represents the individual products purchased in each order.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| l_orderkey | VARCHAR | Identifier of the order to which this line item belongs. |
| l_partkey | VARCHAR | Identifier of the part (product) being ordered. |
| l_suppkey | VARCHAR | Identifier of the supplier providing the part. |
| l_linenumber | VARCHAR | Sequential number identifying the position of the item within the order. |
| l_quantity | VARCHAR | Quantity of the product ordered. |
| l_extendedprice | VARCHAR | Total price for the line item before discounts and taxes. |
| l_discount | VARCHAR | Discount applied to the line item. |
| l_tax | VARCHAR | Tax applied to the line item. |
| l_returnflag | VARCHAR | Indicates whether the item has been returned. |
| l_linestatus | VARCHAR | Status of the line item in the order lifecycle. |
| l_shipdate | VARCHAR | Date when the item was shipped. |
| l_commitdate | VARCHAR | Date when the supplier committed to ship the item. |
| l_receiptdate | VARCHAR | Date when the customer received the item. |
| l_shipinstruct | VARCHAR | Special shipping instructions associated with the item. |
| l_shipmode | VARCHAR | Mode of transportation used to ship the item. |
| l_comment | VARCHAR | Free text comment about the line item. |

### nation
---
- **Purpose:** Stores the list of nations used to categorize customers and suppliers geographically.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| n_nationkey | VARCHAR | Unique identifier assigned to each nation. |
| n_name | VARCHAR | Name of the nation. |
| n_regionkey | VARCHAR | Identifier of the region to which the nation belongs. |
| n_comment | VARCHAR | Additional descriptive information about the nation. |

### orders
---
- **Purpose:** Stores high-level information about orders placed by customers.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| o_orderkey | VARCHAR | Unique identifier assigned to each order. |
| o_custkey | VARCHAR | Identifier of the customer who placed the order. |
| o_orderstatus | VARCHAR | Current status of the order (e.g., open, closed). |
| o_totalprice | VARCHAR | Total price of the order including all line items. |
| o_orderdate | VARCHAR | Date when the order was placed. |
| o_orderpriority | VARCHAR | Priority level assigned to the order. |
| o_clerk | VARCHAR | Identifier of the clerk responsible for processing the order. |
| o_shippriority | VARCHAR | Shipping priority associated with the order. |
| o_comment | VARCHAR | Free text comment describing additional details about the order. |

### part
---
- **Purpose:** Stores information about the products available for sale in the system.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| p_partkey | VARCHAR | Unique identifier assigned to each product. |
| p_name | VARCHAR | Name of the product. |
| p_mfgr | VARCHAR | Manufacturer of the product. |
| p_brand | VARCHAR | Brand associated with the product. |
| p_type | VARVARCHAR | Category or type classification of the product. |
| p_size | VARCHAR | Size specification of the product. |
| p_container | VARCHAR | Packaging type used for the product. |
| p_retailprice | VARCHAR | Standard retail price of the product. |
| p_comment | VARCHAR | Additional descriptive information about the product. |

### partsupp
---
- **Purpose:** Represents the relationship between parts and suppliers, including supply cost and available inventory.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| ps_partkey | VARCHAR | Identifier of the part supplied. |
| ps_suppkey | VARCHAR | Identifier of the supplier providing the part. |
| ps_availqty | VARCHAR | Available inventory quantity for the part at the supplier. |
| ps_supplycost | VARCHAR | Cost charged by the supplier for supplying the part. |
| ps_comment | VARCHAR | Free text comment related to the part-supplier relationship. |

### region
---
- **Purpose:** Stores geographic regions used to group nations for analytical purposes.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| r_regionkey | VARCHAR | Unique identifier assigned to each region. |
| r_name | VARCHAR | Name of the region (e.g., Europe, Asia). |
| r_comment | VARCHAR | Additional descriptive information about the region. |

### supplier
---
- **Purpose:** Stores information about suppliers who provide parts used in the orders.
- **Columns:**

| Column Name | Data Type | Description |
| --- | --- | --- |
| s_suppkey | VARCHAR | Unique identifier assigned to each supplier. |
| s_name | VARCHAR | Name of the supplier. |
| s_address | VARCHAR | Postal address of the supplier. |
| s_nationkey | VARCHAR | Identifier of the nation where the supplier is located. |
| s_phone | VARCHAR | Phone number of the supplier. |
| s_acctbal | VARCHAR | Current account balance of the supplier. |
| s_comment | VARCHAR | Free text comment describing additional details about the supplier. |