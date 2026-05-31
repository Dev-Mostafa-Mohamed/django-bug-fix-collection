# Unsafe secret fallback for Stripe webhook

## Project
Ecommerce_Web

## Severity
Critical

## Category
Security / Deployment

## Problem Description
The Stripe webhook handler uses `os.environ.get('STRIPE_WEBHOOK_SECRET', 'your_webhook_secret')` so when the environment is missing, it silently uses a placeholder secret. This masks deployment misconfiguration and weakens webhook verification.

## Root Cause Analysis
Providing a default placeholder secret ensures the code path always has a value and therefore won't raise configuration errors, but it does not guarantee correctness; this can allow invalid or spoofed webhooks to be accidentally validated or at least prevents safe failure.

## Reproduction Steps
1. Start the service without setting `STRIPE_WEBHOOK_SECRET`.
2. Trigger the webhook handler; it will use the placeholder secret rather than failing loudly on missing configuration.

## Impact
Potentially masks broken deployments and compromises webhook verification guarantees; in production this could allow incorrect handling of payment events.

## Original Code
```python
# ecommerce_web/orders/views.py (excerpt)
endpoint_secret = os.environ.get('STRIPE_WEBHOOK_SECRET', 'your_webhook_secret')

event = stripe.Webhook.construct_event(
    payload, sig_header, endpoint_secret
)
```

## Improved Code
```python
# Require the secret and fail loudly if missing
endpoint_secret = os.environ.get('STRIPE_WEBHOOK_SECRET')
if not endpoint_secret:
    return HttpResponse(status=500)  # or log and raise configuration error

event = stripe.Webhook.construct_event(
    payload, sig_header, endpoint_secret
)
```

## Why the Fix Works
Failing early prevents operations running with incorrect or placeholder secrets and makes deployment misconfiguration immediately visible during testing or startup.

## Lessons Learned
Secrets should never have silent defaults in production code; prefer required environment variables and explicit startup checks.


