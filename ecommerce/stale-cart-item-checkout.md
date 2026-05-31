# Checkout crashes when a cart product has been deleted

## Project
Ecommerce_Web

## Severity
High

## Category
Database Reliability / Session Management

## Problem Description
The checkout flow fetches each product referenced in the session cart using `Product.objects.get()` without handling the `DoesNotExist` case. If a product was removed from the catalog after being added to the cart, the checkout view raises an exception.

## Root Cause Analysis
Session cart items persist across requests but the product catalogue can change independently. The code assumes the product always exists when resolving cart entries during checkout.

## Reproduction Steps
1. Add a product to the cart.
2. Delete that product from the `products` app (via admin or shell).
3. Attempt to checkout; the server raises `Product.DoesNotExist` and returns a 500 error.

## Impact
Users cannot complete purchases when their cart contains stale items; this causes lost sales and a poor UX.

## Original Code
```python
# ecommerce_web/orders/views.py (excerpt)
for product_id, item in cart.items():
    product = Product.objects.get(id=product_id)
    item_total = float(item['price']) * item['quantity']
    total_price += item_total
    OrderItem.objects.create(
        order=order,
        product=product,
        price=item['price'],
        quantity=item['quantity']
    )
```

## Improved Code
```python
# Handle missing products gracefully
for product_id, item in list(cart.items()):
    try:
        product = Product.objects.get(id=product_id)
    except Product.DoesNotExist:
        # remove stale entry and continue
        cart.pop(product_id, None)
        continue
    item_total = float(item['price']) * item['quantity']
    total_price += item_total
    OrderItem.objects.create(
        order=order,
        product=product,
        price=item['price'],
        quantity=item['quantity']
    )
```

## Why the Fix Works
By reconciling session state with the database and removing stale entries, checkout can continue for valid items and inform the user about removed products instead of crashing.

## Lessons Learned
Always validate session-backed references against persistent storage during critical flows like checkout.

