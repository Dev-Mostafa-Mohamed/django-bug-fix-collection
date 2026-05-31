# Order creation API writes partial data without atomic rollback

## Project
Ecommerce_Web

## Severity
High

## Category
Database Reliability / Transactions

## Problem Description
The order creation flow constructs an `Order` and then iterates over cart items to create `OrderItem` rows without wrapping the entire operation in a database transaction. If an error occurs mid-way, the order may be partially saved while some items fail to be created.

## Root Cause Analysis
Multi-step writes are performed without transactional guarantees; Django's ORM will persist changes as they happen unless an explicit atomic block is used.

## Reproduction Steps
1. Create a cart with multiple items.
2. Force an exception during item creation (e.g., by making a product lookup fail or raising an exception inside the loop).
3. Observe that the `Order` may exist while only a subset of `OrderItem` rows were created.

## Impact
Leads to inconsistent order states, inventory and accounting problems, and difficult-to-reconcile data.

## Original Code
```python
# ecommerce_web/orders/api.py (excerpt)
order = Order.objects.create(user=request.user, total_price=0)
for product_id, item in cart.items():
    product = get_object_or_404(Product, id=product_id)
    OrderItem.objects.create(order=order, product=product, price=item['price'], quantity=item['quantity'])
```

## Improved Code
```python
from django.db import transaction

with transaction.atomic():
    order = Order.objects.create(user=request.user, total_price=0)
    for product_id, item in cart.items():
        product = get_object_or_404(Product, id=product_id)
        OrderItem.objects.create(order=order, product=product, price=item['price'], quantity=item['quantity'])
    # Only clear the cart once the transaction completes successfully
    request.session['cart'] = {}
```

## Why the Fix Works
A transaction ensures that either all writes succeed or none of them are committed, preserving database consistency.

## Lessons Learned
Use transactions for multi-step database modifications that must be atomic.


