# Cart page uses raw string prices from session data

## Project
Ecommerce_Web

## Severity
Medium

## Category
Performance / Data Integrity

## Problem Description
The application stores product prices as strings in session state and repeatedly converts them to `float` when computing totals. Repeated float conversions may cause precision drift and are not ideal for monetary calculations.

## Root Cause Analysis
Floating point arithmetic is unsafe for monetary values; storing prices as strings in the session and converting to `float` loses precision compared to `Decimal`.

## Reproduction Steps
1. Add items to the cart that have fractional prices.
2. Inspect cart calculations or invoice totals to observe small rounding inconsistencies.

## Impact
Potential mismatches in displayed totals and stored order totals; harder to audit financial calculations.

## Original Code
```python
# ecommerce_web/cart/views.py (excerpt)
item_total = float(item['price']) * item['quantity']
```

## Improved Code
```python
from decimal import Decimal

price = Decimal(item['price'])
item_total = price * Decimal(item['quantity'])
```

## Why the Fix Works
`Decimal` provides precise decimal arithmetic suitable for currency, avoiding floating-point rounding errors.

## Lessons Learned
Treat monetary values with decimal arithmetic and be consistent with the value types stored in session state.


