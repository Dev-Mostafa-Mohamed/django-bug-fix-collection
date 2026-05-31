# Email login fallback can mask invalid credentials path

## Project
Authentication_Service

## Severity
Medium

## Category
Authentication / UX

## Problem Description
The custom JWT serializer attempts to support email-based login by rewriting the `username` attribute when the login value contains `@`. If no user with the provided email exists, the code falls back to the original value without raising a clear error, which can lead to ambiguous authentication failures.

## Root Cause Analysis
The serializer checks for `@` in the login value and replaces `attrs['username']` with a matched username only if a user is found. If not found, authentication proceeds with the possibly-incorrect original username, resulting in generic invalid-credentials responses that obscure the root cause.

## Reproduction Steps
1. Attempt to log in with an email address that does not exist in the `users` table, and any password.
2. Observe a generic invalid credentials response without a clear distinction between 'user not found' and 'wrong password'.

## Impact
Makes debugging of login failures harder and degrades developer and user experience for email-based login flows.

## Original Code
```python
# authentication_service/authentication/serializers.py (excerpt)
if login_value and password and '@' in login_value:
    user = User.objects.filter(email__iexact=login_value).first()
    if user:
        attrs['username'] = user.username

return super().validate(attrs)
```

## Improved Code
```python
# Fail fast with explicit error when email not found
if login_value and password and '@' in login_value:
    user = User.objects.filter(email__iexact=login_value).first()
    if not user:
        raise serializers.ValidationError('Invalid login credentials.')
    attrs['username'] = user.username

return super().validate(attrs)
```

## Why the Fix Works
Raising an error early shows the real reason for login failure (missing user) and avoids ambiguous fallback authentication attempts.

## Lessons Learned
Authentication fallback logic must be explicit and fail fast to communicate the correct error conditions to clients.


