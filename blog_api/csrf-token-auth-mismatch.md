# Token-based blog API exposes CSRF risk with session auth enabled

## Project
Blog_API

## Severity
High

## Category
Authentication / Django REST Framework

## Problem Description
The blog API endpoints apply both `SessionAuthentication` and `TokenAuthentication` on the same views. When `SessionAuthentication` is attempted, DRF enforces CSRF for unsafe HTTP methods; token-based clients that do not send CSRF tokens can receive `403 Forbidden` even though token auth should allow them.

## Root Cause Analysis
Using `SessionAuthentication` and `TokenAuthentication` together makes the authentication order and CSRF enforcement dependent on which authentication is tried first, causing token clients to be blocked by CSRF if session auth is evaluated first.

## Reproduction Steps
1. Obtain a valid token for a user.
2. Send a PUT request to the post update endpoint with the Authorization header `Token <key>` but without CSRF headers.
3. Observe a `403 Forbidden` response triggered by CSRF verification instead of the expected token authorization flow.

## Impact
External API clients can experience intermittent authorization failures and poor developer experience.

## Original Code
```python
# blog_api/posts/views.py (excerpt)
@authentication_classes([SessionAuthentication, TokenAuthentication])
@permission_classes([IsAuthenticated])
def api_post_detail(request, pk):
    ...
```

## Improved Code
```python
# Use token-only authentication for API endpoints intended for non-browser clients
@authentication_classes([TokenAuthentication])
@permission_classes([IsAuthenticated])
def api_post_detail(request, pk):
    ...
```

## Why the Fix Works
Restricting the endpoint to token authentication prevents CSRF enforcement that is only applicable to session-based browser clients. It clarifies the intended client model for each endpoint.

## Lessons Learned
Match authentication classes to the client model; avoid mixing session-based and token-based auth on the same API entrypoints.


