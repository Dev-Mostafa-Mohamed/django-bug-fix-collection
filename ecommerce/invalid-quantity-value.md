# Cart API crashes on invalid quantity input

## Project
Ecommerce_Web

## Severity
High

## Category
Django REST Framework / Validation

## Problem Description
The cart API converts the `quantity` parameter directly to `int` without validating the incoming payload. If a client sends a non-numeric value (for example `"abc"`) the view raises `ValueError`, producing a 500 server error.

## Root Cause Analysis
The view trusts client-provided data and performs `int(request.data.get('quantity', 1))` directly. Casting without validation allows malformed input to bubble up as an unhandled exception.

## Reproduction Steps
1. Start the `ecommerce_web` server.
2. Send a POST request to the cart API endpoint with payload `{ "product_id": 1, "quantity": "abc" }`.
3. Observe a 500 Internal Server Error in the API response and a `ValueError` in the server logs.

## Impact
Malformed requests can crash the cart endpoint, creating denial-of-service for users and exposing an unstable API surface.

## Original Code
```python
# ecommerce_web/cart/api.py (excerpt)
quantity = int(request.data.get('quantity', 1))

if not product_id:
    return Response({'detail': 'product_id is required.'}, status=status.HTTP_400_BAD_REQUEST)
```

## Improved Code
```python
# Validate quantity safely before casting
quantity_raw = request.data.get('quantity', 1)
try:
    quantity = int(quantity_raw)
except (TypeError, ValueError):
    return Response({'detail': 'Quantity must be a valid number.'}, status=status.HTTP_400_BAD_REQUEST)

if not product_id:
    return Response({'detail': 'product_id is required.'}, status=status.HTTP_400_BAD_REQUEST)
```

## Why the Fix Works
Validating the raw input prevents exceptions from propagating and returns a clear, client-facing error code (400 Bad Request). This protects server stability and documents the API contract.

## Lessons Learned
Always validate and sanitize external input before casting or performing domain logic.


