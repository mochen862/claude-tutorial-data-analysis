# Metric definitions

How we calculate the numbers we report. If a metric is not on this list, ask before calculating it.

## Revenue

Revenue is the sum of subtotal minus discount (an empty discount counts as 0).

- Count completed orders only.
- Leave out test orders (orders.is_test = true) and every order placed by a test account (customers.is_test = true).
- Count each order once.
- A month means the month the order was placed (order_placed_at), in US Eastern time.

## Orders

Orders is the number of orders counted in revenue.

## Average order value

Average order value is revenue divided by orders.
