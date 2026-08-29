# SSRequest & SSResponse

HTTP client for SATUSEHAT FHIR API with OAuth2 token management, automatic retry, and typed response parsing.

---

## SSRequest

```python
from satusehat_integration.ssrequest import SSRequest

ss = SSRequest(
    base_url='https://api-satusehat.kemkes.go.id/fhir-r4/v1',
    token='your-bearer-token',
    max_retries=3,
    timeout=30,
)
```

### HTTP Methods

```python
# GET (search)
resp = ss.get('Patient', {'Name': 'John'})

# GET (read by ID)
resp = ss.get('Patient/abc-123')

# POST (create)
resp = ss.post('Patient', patient_payload)

# PUT (update/replace)
resp = ss.put('Patient/abc-123', patient_payload)

# DELETE
resp = ss.delete('Encounter/xyz-789')
```

---

## SSResponse

```python
class SSResponse:
    def __init__(self, http_code: int, body: dict, content: str): ...

    def is_success(self) -> bool
    def is_error(self) -> bool
    def get_http_code(self) -> int
    def get_body(self) -> dict
    def get_error_messages(self) -> list[str]
    def get_resource_id(self) -> str | None
    def get(self, key: str) -> str | None
```

### Usage

```python
resp = ss.post('Patient', patient_payload)

if resp.is_success():
    patient_id = resp.get_resource_id()
    print(f'Created Patient/{patient_id}')
else:
    for msg in resp.get_error_messages():
        print(f'Error: {msg}')
```

### GetResourceId() Resolution

1. `body['id']` — standard resource create/read response
2. `Bundle.link[?].url` — extract ID from self link
3. `Bundle.entry[0].resource.id` — first entry in Bundle response
4. `None` — not found

---

## Retry Behavior

### 401 Unauthorized
- Refresh token automatically if OAuth2 is configured
- Exponential backoff: `2^retryCount` seconds (max 60s)
- Max retries: `max_retries` (default 5)

### 429 Rate Limited
- Read `Retry-After` header, sleep that many seconds
- Fallback: `2^retryCount` seconds, capped at 60s

### 5xx Server Error
- Exponential backoff: `2^retryCount` seconds, capped at 60s

### 4xx Client Error
- No retry — return immediately

---

## Full Example

```python
from satusehat_integration.ssrequest import SSRequest
from satusehat_integration.builder import (
    PatientBuilder, EncounterBuilder, BundleBuilder
)
import uuid

async def main():
    ss = SSRequest(
        base_url='https://api-satusehat.kemkes.go.id/fhir-r4/v1',
        token=os.environ['SS_TOKEN'],
        max_retries=3,
    )

    patient_id = str(uuid.uuid4())
    patient = (
        PatientBuilder()
        .set_nik('3312345678901234')
        .set_name(family='Doe', given=['John'], use='official')
        .set_gender('male')
        .set_birth_date('1990-01-15')
        .set_active(True)
        .build()
    )

    encounter_id = str(uuid.uuid4())
    encounter = (
        EncounterBuilder()
        .set_status('finished')
        .set_class(code='IMP', display='inpatient encounter')
        .set_patient(f'urn:uuid:{patient_id}')
        .set_service_provider(f'Organization/{org_id}')
        .build()
    )

    bundle = (
        BundleBuilder()
        .set_type('transaction')
        .set_timestamp('2024-01-15T08:00:00+00:00')
        .add_entry({
            'fullUrl': f'urn:uuid:{patient_id}',
            'resource': patient,
            'request': {'method': 'POST', 'url': 'Patient'},
        })
        .add_entry({
            'fullUrl': f'urn:uuid:{encounter_id}',
            'resource': encounter,
            'request': {'method': 'POST', 'url': 'Encounter'},
        })
        .build()
    )

    resp = ss.post('', bundle)

    if resp.is_success():
        print('Bundle created successfully')
    else:
        print('Errors:')
        for msg in resp.get_error_messages():
            print(f' - {msg}')
```

---

## OAuth2Client

```python
from satusehat_integration.oauth2 import OAuth2Client

oauth2 = OAuth2Client(
    client_id=os.environ['SS_CLIENT_ID'],
    client_secret=os.environ['SS_CLIENT_SECRET'],
    base_url='https://api-satusehat.kemkes.go.id/oauth2/v1',
)

token = oauth2.get_access_token()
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
