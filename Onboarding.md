# Onboarding (Python)

Quick start guide for getting up and running with satusehat-integration-python.

## Prerequisites

- Python 3.10+
- Satu Sehat Developer account with OAuth2 credentials
- pip

## Step 1 — Install

```bash
pip install satusehat-integration-python
```

## Step 2 — Configure Environment

```env
SATUSEHAT_ENV=DEV           # DEV | STAGING | PROD
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

## Step 3 — Verify Token

```python
import asyncio
import os
from dotenv import load_dotenv
from satusehat_integration import OAuth2Client, Env

load_dotenv()

async def verify():
    client = OAuth2Client(
        client_id=os.getenv("SATUSEHAT_CLIENT_ID", ""),
        client_secret=os.getenv("SATUSEHAT_CLIENT_SECRET", ""),
        organization_id=os.getenv("SATUSEHAT_ORGANIZATION_ID", ""),
        environment=Env.DEV,
    )
    token = await client.get_token()
    print("Token OK:", bool(token))

asyncio.run(verify())
```

If you see `Token OK: True` — credentials are valid.

## Step 4 — Your First POST

```python
import asyncio
import os
from dotenv import load_dotenv
from satusehat_integration import OAuth2Client, SSRequest, Env
from satusehat_integration.datatype import Identifier, HumanName
from satusehat_integration.builder import PayloadBuilderPatient

load_dotenv()

async def main():
    oauth2 = OAuth2Client(
        client_id=os.getenv("SATUSEHAT_CLIENT_ID", ""),
        client_secret=os.getenv("SATUSEHAT_CLIENT_SECRET", ""),
        organization_id=os.getenv("SATUSEHAT_ORGANIZATION_ID", ""),
        environment=Env.DEV,
    )
    ss = SSRequest(oauth2)

    patient = (
        PayloadBuilderPatient()
        .add_identifier(
            Identifier(
                system="http://sys-ids.kemkes.go.id/nik",
                value="3312345678901234",
            )
        )
        .add_name(
            HumanName(
                family="Sitorus",
                given=["John"],
                use="official",
            )
        )
        .set_gender("male")
        .set_birth_date("1990-01-15")
        .build()
    )

    response = await ss.post("Patient", patient)
    if response.is_success():
        print("Patient ID:", response.get_resource_id())
    else:
        for msg in response.get_error_messages():
            print("Error:", msg)

asyncio.run(main())
```

## Next Steps

- **Usage.md** — Full usage guide
- **FHIR-Resources.md** — All 38 FHIR resources with code examples
- **FHIR-DataTypes.md** — 32 DataType classes reference
- **PayloadBuilder.md** — Builder API documentation
- **SSRequest-SSResponse.md** — HTTP layer & response handling
- **Error-Handling.md** — Validation errors & Rule Numbers
- **Installation.md** — Detailed installation guide
