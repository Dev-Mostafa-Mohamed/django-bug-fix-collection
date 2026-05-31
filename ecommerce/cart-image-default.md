# Cart image default logic bug

## Project
Ecommerce_Web

## Severity
Low

## Category
UX / Data Handling

## Problem Description
The cart detail view builds an `image` field for each cart item using a conditional expression that yields `None` even when a reasonable default path is expected.

## Root Cause Analysis
The code uses `item.get('image', '/static/default.jpg')if item.get('image') else None` which evaluates to `None` when `item.get('image')` is falsy. The default fallback inside `get()` is not reached because the outer ternary prevents it.

## Reproduction Steps
1. Add a product with no image to cart.
2. Visit the cart page and inspect the `image` field; it is `None` instead of the expected default path.

## Impact
Missing images can lead to broken UI or the need for additional template checks.

## Original Code
```python
# ecommerce_web/cart/views.py (excerpt)
'image': item.get('image', '/static/default.jpg')if item.get('image') else None
```

## Improved Code
```python
# Use a clear default fallback
'image': item.get('image') or '/static/default.jpg'
```

## Why the Fix Works
Using the `or` operator returns the default when the image is falsy and avoids nested conditional logic that bypasses the default argument.

## Lessons Learned
Prefer clear, straightforward fallbacks to complex inline conditionals when building UI data.

