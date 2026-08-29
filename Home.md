# SATUSEHAT Integration Library — Wiki Home (Python)

**Python library for Satu Sehat FHIR R4 API integration.**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)](https://hl7.org/fhir/R4)
[![MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## Quick Start

```bash
pip install satusehat-integration-python
```

```env
SATUSEHAT_ENV=DEV
SATUSEHAT_CLIENT_ID=your_client_id
SATUSEHAT_CLIENT_SECRET=your_client_secret
SATUSEHAT_ORGANIZATION_ID=your_org_id
```

```python
import asyncio
from satusehat_integration import (
    OAuth2Client,
    SSRequest,
    SSConfig,
    Env,
)
from satusehat_integration.datatype import (
    Identifier,
    HumanName,
    CodeableConcept,
    Coding,
    Period,
    Reference,
)
from satusehat_integration.builder import PayloadBuilderPatient


async def main():
    # Initialize OAuth2 + HTTP client
    client = OAuth2Client(
        client_id="your_client_id",
        client_secret="your_client_secret",
        organization_id="your_org_id",
        environment=Env.DEV,
    )
    ss = SSRequest(client, config=SSConfig(max_retries=5))

    # Build a Patient using PayloadBuilder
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
                family="Doe",
                given=["John", "Michael"],
                use="official",
            )
        )
        .set_gender("male")
        .set_birth_date("1990-01-15")
        .set_active(True)
        .build()
    )

    # POST to Satu Sehat
    response = await ss.post("Patient", patient)

    if response.is_success():
        patient_id = response.get_resource_id()
        print(f"Patient created: {patient_id}")
    else:
        for msg in response.get_error_messages():
            print(f"Error: {msg}")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Documentation Map

| Page | Description |
|------|-------------|
| [Installation](Installation) | Requirements, pip install, config, env vars |
| [FHIR-Resources](FHIR-Resources) | All 38 FHIR resources, legacy vs Builder status |
| [FHIR-DataTypes](FHIR-DataTypes) | All 31 DataType classes with methods |
| [PayloadBuilder](PayloadBuilder) | All 38 PayloadBuilder classes, fluent API |
| [SSRequest-SSResponse](SSRequest-SSResponse) | HTTP methods, response parsing, retry logic |
| [Error-Handling](Error-Handling) | Error types, OperationOutcome parsing |
| [Validation-Rule-Numbers](Validation-Rule-Numbers) | Full Rule Number index from kamus validasi |
| [Onboarding](Onboarding) | Satu Sehat developer account setup |
| [Usage](Usage) | OAuth, Patient, Encounter, Bundle examples |
| [Features](Features) | Full feature matrix, version history |

---

## Architecture Overview

```
satusehat_integration_python/
├── satusehat_integration/
│   ├── __init__.py
│   ├── oauth2_client.py      # OAuth2 token management
│   ├── ss_request.py         # HTTP client (get/post/put/delete)
│   ├── ss_response.py        # Response wrapper (is_success, get_resource_id, get_error_messages)
│   ├── datatype/             # 31 FHIR primitive/complex types
│   │   ├── __init__.py
│   │   ├── base.py           # Base: to_array(), typed setters
│   │   ├── codeable_concept.py
│   │   ├── coding.py
│   │   ├── identifier.py
│   │   ├── reference.py
│   │   ├── period.py
│   │   ├── human_name.py
│   │   └── ... (25 more)
│   ├── builder/              # 38 resource payload builders
│   │   ├── __init__.py
│   │   ├── base.py           # Base: set(), push(), merge(), build()
│   │   ├── patient.py
│   │   ├── encounter.py
│   │   ├── observation.py
│   │   └── ... (34 more)
│   └── error/
│       ├── __init__.py
│       ├── fhir_error.py
│       └── oauth_error.py
```

---

## Package Versions

- **Python**: 3.10+
- **FHIR**: R4
- **Satu Sehat Platform**: v3 (FHIR Store v2)
