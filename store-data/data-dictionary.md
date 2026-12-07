# Data dictionary: the two tables in this project

From a fictional online store, January 2024 through October 2026. Every name and email is invented. These definitions say what each column is supposed to hold. As with any real database, check the data before you trust it.

Conventions: timestamps are UTC (`YYYY-MM-DD HH:MM:SS`). The business reports in US Eastern time. Money is in US dollars unless a column or its definition says otherwise. An empty cell means no value, never zero. Booleans are `true` or `false`.

## customers

Every customer account on the store, including internal test accounts.

One row is: One row per customer account. One real person can have more than one account.

| Column | Type | Required | Definition |
|---|---|---|---|
| `customer_id` | whole number | Yes | Unique ID of the account. Primary key. Starts at 10001. |
| `email` | text | Yes | Email address the customer typed at signup. Stored exactly as entered, so it can contain upper case letters or trailing spaces. |
| `first_name` | text | Yes | Customer's first name as entered at signup. |
| `last_name` | text | Yes | Customer's last name as entered at signup. |
| `created_at` | timestamp (UTC) | Yes | When the account was created, in UTC. |
| `country_code` | text | Yes | Country the customer lives in, from signup. Entered by the customer, so formatting is not guaranteed to be clean. |
| `birth_date` | date (YYYY-MM-DD) | No, can be empty | Customer's date of birth. Optional at signup, so it is empty for many accounts. |
| `marketing_opt_in` | true / false | Yes | true if the customer agreed to receive marketing emails, false otherwise. Reflects the setting at the end of the data, not at signup. |
| `acquisition_channel_id` | whole number | No, can be empty | Marketing channel credited with the visit that led to account creation. Empty when the source could not be determined. |
| `is_test` | true / false | Yes | true for internal staff and QA accounts used to test the store, false for real customers. |

## orders

Customer orders with their amounts, status and attribution. This is the main fact table.

One row is: One row per order.

| Column | Type | Required | Definition |
|---|---|---|---|
| `order_id` | whole number | Yes | Unique ID of the order. Starts at 500001. |
| `customer_id` | whole number | Yes | Account that placed the order. |
| `order_placed_at` | timestamp (UTC) | Yes | When the order was placed, in UTC. The business reports daily numbers in US Eastern time (America/New_York). |
| `status` | text | Yes | Current order status: 'completed' (delivered and closed), 'pending' (placed but not yet completed), 'canceled', or 'payment_failed' (payment never succeeded). |
| `subtotal` | number, 2 decimals | Yes | Sum of item prices before discount, in USD. Excludes tax and shipping. |
| `discount` | number, 2 decimals | No, can be empty | Total discount applied to the items, in USD, as a positive number. Empty when no discount was used. |
| `tax` | number, 2 decimals | Yes | Sales tax or VAT charged, in USD, calculated on subtotal minus discount. |
| `shipping_fee` | number, 2 decimals | Yes | Shipping fee charged to the customer, in USD. 0.00 means free shipping. |
| `total` | number, 2 decimals | Yes | Amount the customer was charged, in USD: subtotal minus discount plus tax plus shipping_fee. |
| `local_currency_code` | text | Yes | Local currency of the customer's country, which is the currency they saw prices in and paid in. All money columns in this table are in USD regardless of this value. |
| `local_currency_per_usd` | number, 4 decimals | Yes | Units of local currency per 1 USD at checkout. 1.0000 for USD orders. Multiply a USD amount by this to get what the customer paid in local currency. |
| `order_source` | text | Yes | Where the order came from: 'web', 'mobile_app', 'phone' or 'subscription_renewal'. |
| `shipping_address_id` | whole number | Yes | Address the order ships to. |
| `session_id` | whole number | No, can be empty | Web session that produced the order. Empty for phone orders, subscription renewals and orders whose session could not be tracked. |
| `channel_id` | whole number | No, can be empty | Marketing channel credited with the order, based on the last channel in the session. Empty when unattributed. |
| `subscription_id` | whole number | No, can be empty | Subscription plan that created the order. Empty for non-renewal orders. |
| `is_test` | true / false | Yes | true if the order is flagged as a test order placed by staff, false otherwise. |
| `loaded_at` | timestamp (UTC) | Yes | When the row was loaded into the warehouse from the store system, in UTC. |
