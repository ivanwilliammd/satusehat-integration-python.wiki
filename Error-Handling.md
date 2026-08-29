# Error Handling

Error classification and handling strategies for SATUSEHAT FHIR API integration.

---

## SSResponse Error Detection

```python
resp = ss.post('Patient', patient_payload)

if not resp.is_success():
    for msg in resp.get_error_messages():
        print(f'API Error: {msg}')
```

---

## Error Categories

```python
from satusehat_integration.error import ErrorCategory, ErrorClassifier

err_category = ErrorClassifier.classify(resp)

if err_category == ErrorCategory.DUPLICATE:
    # Resource already exists
    pass
elif err_category == ErrorCategory.VALIDATION:
    # Field validation failed
    pass
elif err_category == ErrorCategory.TERMINOLOGY:
    # Code not in valueset
    pass
elif err_category == ErrorCategory.REFERENCE:
    # Reference resolution failed
    pass
elif err_category == ErrorCategory.AUTHENTICATION:
    oauth2.refresh_token()
elif err_category == ErrorCategory.RATE_LIMIT:
    # Wait and retry
    pass
elif err_category == ErrorCategory.SERVER:
    # Retry with backoff
    pass
```

| Category | HTTP | Description | Action |
|----------|------|-------------|--------|
| `DUPLICATE` | 400 | Resource already sent | Check existence first |
| `VALIDATION` | 400 | Missing/invalid field | Fix payload |
| `TERMINOLOGY` | 400 | Invalid code | SATUSEHAT valueset |
| `REFERENCE` | 400 | Missing referenced resource | Create prerequisite first |
| `AUTHENTICATION` | 401 | Token expired | Refresh token |
| `AUTHORIZATION` | 403 | Insufficient permissions | Check scopes |
| `NOT_FOUND` | 404 | Resource not found | Verify IHS |
| `RATE_LIMIT` | 429 | Too many requests | Wait `Retry-After` |
| `SERVER` | 5xx | Server error | Retry with backoff |

---

## Parsing OperationOutcome

```python
body = resp.get_body()
issues = body.get('issue', [])

for issue in issues:
    severity = issue.get('severity')
    details = issue.get('details', {}).get('text', '')
    expressions = issue.get('expression', [])

    print(f'[{severity}] {details}')
    for expr in expressions:
        print(f'  Field: {expr}')
```

---

## Retry with Error Classification

```python
import time
from satusehat_integration.error import ErrorCategory, ErrorClassifier

def send_with_retry(ss, resource, payload, max_retries=5):
    for attempt in range(max_retries):
        resp = ss.post(resource, payload)

        if resp.is_success():
            return resp

        category = ErrorClassifier.classify(resp)

        # Non-retryable
        if category in [
            ErrorCategory.DUPLICATE,
            ErrorCategory.VALIDATION,
            ErrorCategory.TERMINOLOGY,
            ErrorCategory.REFERENCE,
            ErrorCategory.AUTHORIZATION,
            ErrorCategory.NOT_FOUND,
        ]:
            return resp

        # Retry with backoff
        backoff = min(2 ** attempt, 60)
        time.sleep(backoff)

    raise Exception('Max retries exceeded')
```

---

## RateLimiter

```python
from satusehat_integration.ratelimiter import RateLimiter

limiter = RateLimiter(rpm=60, burst=10)

for patient in patients:
    limiter.wait()
    resp = ss.post('Patient', patient)
```

---

## Best Practices

1. **Always check `is_success()`** — HTTP 200 doesn't guarantee API success
2. **Extract RuleNumber** from error messages
3. **Prerequisite chain**: Organization → Location → Practitioner → Patient → Encounter → Clinical
4. **Retry on 429/5xx** — never retry on 4xx
5. **Use RateLimiter** — prevent 429 proactively
6. **Bundle transactions** — batch related resources
