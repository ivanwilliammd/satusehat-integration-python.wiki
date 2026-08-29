# Usage (Python)

## 1. Installation & Setup

```bash
pip install satusehat-integration-python
```

## 2. Environment Configuration

```env
SATUSEHAT_ENV=DEV  # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

## 3. v1.0.0 Usage Pattern (Recommended)

### Full Example: Create Patient

```python
import asyncio
import os
from dotenv import load_dotenv
from satusehat_integration import OAuth2Client, SSRequest, Env, SSConfig
from satusehat_integration.datatype import Identifier, HumanName, CodeableConcept, Coding
from satusehat_integration.builder import PayloadBuilderPatient

load_dotenv()

async def main():
    # 1. Initialize OAuth2 client
    oauth2 = OAuth2Client(
        client_id=os.getenv("SATUSEHAT_CLIENT_ID", ""),
        client_secret=os.getenv("SATUSEHAT_CLIENT_SECRET", ""),
        organization_id=os.getenv("SATUSEHAT_ORGANIZATION_ID", ""),
        environment=Env.DEV,
    )

    # 2. Initialize HTTP client
    ss = SSRequest(oauth2, config=SSConfig(max_retries=5))

    # 3. Build a Patient using PayloadBuilder
    patient = (
        PayloadBuilderPatient()
        .add_identifier(
            Identifier(
                system="http://sys-ids.kemkes.go.id/nik",
                value="3312345678901234",
                use="official",
            )
        )
        .add_name(
            HumanName(
                family="Sitorus",
                given=["John", "Michael"],
                use="official",
            )
        )
        .set_gender("male")
        .set_birth_date("1990-08-15")
        .set_active(True)
        .build()
    )

    # 4. POST to Satu Sehat
    response = await ss.post("Patient", patient)

    # 5. Handle response
    if response.is_success():
        patient_id = response.get_resource_id()
        print(f"Patient created: {patient_id}")
    else:
        for msg in response.get_error_messages():
            print(f"Error: {msg}")

asyncio.run(main())
```

### GET by ID

```python
response = await ss.get("Patient", "abc-123-uuid")

if response.is_success():
    print("Patient:", response.get_body())
```

### Search Patients

```python
response = await ss.get("Patient", "", params={"name": "Sitorus"})
```

### PUT (Update)

```python
updated = (
    PayloadBuilderPatient()
    .set_nik("3312345678901234")
    .set_name("Sitorus", ["John"], "official")
    .set_gender("male")
    .set_birth_date("1990-08-15")
    .set_active(True)
    .build()
)

response = await ss.put("Patient/abc-123-uuid", updated)
```

### DELETE

```python
response = await ss.delete("Encounter/xyz-789")
```

## 4. Using Individual DataTypes Directly

```python
from satusehat_integration.datatype import (
    Identifier,
    HumanName,
    CodeableConcept,
    Coding,
    Quantity,
    Reference,
    Period,
    Range,
    Ratio,
    Attachment,
    Annotation,
)

# Identifier
identifier = Identifier(
    system="http://sys-ids.kemkes.go.id/nik",
    value="3312345678901234",
    use="official",
)

# HumanName
name = HumanName(
    family="Doe",
    given=["John", "Michael"],
    use="official",
    prefix=["Dr."],
    suffix=["SpPD"],
)

# CodeableConcept with multiple codings
condition_code = (
    CodeableConcept()
    .add_coding(
        Coding(
            system="http://terminology.kemkes.go.id/CodeSystem/clinical-term",
            code="A00.1",
            display="Cholera due to Vibrio cholerae 01, biovar eltor",
        )
    )
    .add_coding(
        Coding(
            system="http://hl7.org/fhir/sid/icd-10",
            code="A00.1",
            display="Cholera due to Vibrio cholerae 01, biovar eltor",
        )
    )
    .set_text("A00.1 - Cholera due to Vibrio cholerae")
    .to_array()
)

# Quantity
quantity = Quantity(
    value=120.5,
    comparator=">=",
    unit="mmHg",
    system="http://unitsofmeasure.org",
    code="mm[Hg]",
)

# Reference
ref = Reference(
    reference="Patient/abc-123-uuid",
    display="John Doe",
)

# Period
period = Period(
    start="2024-01-01T00:00:00Z",
    end="2024-12-31T23:59:59Z",
)

# Range
range_obj = Range(
    low=Quantity(value=90, unit="mmHg"),
    high=Quantity(value=140, unit="mmHg"),
)

# Ratio
ratio = Ratio(
    numerator=Quantity(value=1, unit="tab"),
    denominator=Quantity(value=1, unit="day"),
)
```

## 5. Error Handling

```python
response = await ss.post("Patient", patient)

if response.is_error():
    # Quick message extraction
    for msg in response.get_error_messages():
        print(f"Error: {msg}")

    # Full body access
    body = response.get_body()
    for issue in body.get("issue", []):
        severity = issue.get("severity")  # "error", "warning", "information"
        code = issue.get("code")           # "value", "structure", "required"
        text = issue.get("details", {}).get("text")
        expression = issue.get("expression", [""])[0]
        print(f"[{severity}] {text} (at {expression})")
```

### Common Rule Patterns

| Rule | Path | Fix |
|------|------|-----|
| 10001 | `*` | Code not found in codesystem — use approved terminology |
| 10132 | `Composition.date` | Use format `YYYY-MM-DDThh:mm:ss+00:00`; dates cannot be future or before 2022-08-31 |
| 10117 | `Encounter.identifier` | Use `http://sys-ids.kemkes.go.id/asik/{org-id}` or `http://sys-ids.kemkes.go.id/sitb/{org-id}` |
| 10124 | `Encounter.serviceProvider` | Include a valid `serviceProvider` reference |
| 10134 | `Composition.title` | Text must not be empty |
| 10254 | `Claim.supportingInfo[*].sequence` | Integer must be sent as unquoted number |

## 6. OAuth2 Token

```python
oauth2 = OAuth2Client(...)
token = await oauth2.get_token()
```

Token is automatically resolved and refreshed by `SSRequest` on every HTTP call. Manual token access is rarely needed.

## 7. Retry Behavior

SSRequest handles retries automatically:

| Status | Action | Strategy |
|--------|--------|---------|
| 401 Unauthorized | Refresh token, retry | Exponential backoff (2^n sec) |
| 429 Rate Limited | Retry | `Retry-After` header or exponential backoff |
| 5xx Server Error | Retry | Exponential backoff (2, 4, 8, 16, 32s) |
| 4xx Client Error | No retry | Return error immediately |

Cap: sleep is capped at 60 seconds. Max retries configurable via `max_retries` in `SSConfig`.
