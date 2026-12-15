# Data Dictionary: `orders_clean`

| Column | Meaning | Type | Source Table | Known at Checkout? |
|---|---|---|---|---|
| `order_id` | Unique identifier for each order (grain: 1 row = 1 completed order) | STRING | `orders` | Yes |
| `customer_id` | Unique identifier for the customer placing the order | STRING | `orders` | Yes |
| `order_ts` | Timestamp when the order was placed by the customer | TIMESTAMP | `orders` | Yes |
| `order_month` | The Year-Month string parsed from `order_ts` (YYYY-MM) | STRING | Derived (`order_ts`) | Yes |
| `warehouse` | The physical fulfillment center dispatching the order | STRING | `orders` | Yes |
| `courier_id` | Active courier handler ID. Missing values are imputed using `has_fresh` | STRING | `orders` / Imputed | No (assigned post-checkout) |
| `courier_imputed` | Boolean flag representing whether the courier ID was missing and reconstructed | BOOLEAN | Derived | No (assigned post-checkout) |
| `n_lines` | Total distinct line-items present within the order | INTEGER | `order_items` | Yes (known from active cart) |
| `items_value` | Cumulative cost of the items inside the order (excluding delivery fees) | INTEGER | `order_items` | Yes (known from active cart) |
| `has_fresh` | Indicator (1/0) of whether the order contains temperature-sensitive fresh items | INTEGER | `order_items` | Yes (known from active cart) |
| `has_negative_line` | Indicator flag for orders containing abnormal negative product quantities | INTEGER | `order_items` | Yes (known from active cart) |
| `bad_delivery_ts` | Indicator flag showing if the delivery time is logically prior to order time | BOOLEAN | Derived | No (known only after delivery) |
| `refunded` | Flag indicating whether this order was subsequently refunded | BOOLEAN | `refunds` | No (known only after delivery) |