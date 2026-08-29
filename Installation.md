# Installation (Python)

---

## Requirements

- **Python**: 3.10+
- **pip** or **poetry** or **uv**: Latest
- **Satu Sehat Account**: OAuth2 client credentials from [developer portal](https://satusehat.kemkes.go.id/platform/docs/id)
- **Network**: Outbound HTTPS (port 443) to Satu Sehat API endpoints

---

## Installation Steps

### 1. Install from PyPI

```bash
pip install satusehat-integration-python
```

Or with Poetry / UV:

```bash
poetry add satusehat-integration-python
uv add satusehat-integration-python
```

### 2. Configure environment

```env
# Environment: DEV (development), STAGING, or PROD (production)
SATUSEHAT_ENV=DEV

# OAuth2 credentials from Satu Sehat Developer Portal
SATUSEHAT_CLIENT_ID=your_client_id_here
SATUSEHAT_CLIENT_SECRET=your_client_secret_here

# Your organization IHS number
SATUSEHAT_ORGANIZATION_ID=your_org_ihs_number_here
```

In Python, use `python-dotenv` to load `.env`:

```bash
pip install python-dotenv
```

```python
from dotenv import load_dotenv
import os

load_dotenv()  # loads .env file

client_id = os.getenv("SATUSEHAT_CLIENT_ID")
```

### 3. Alternative: config object

Pass config directly to the client:

```python
from satusehat_integration import OAuth2Client, Env, SSConfig

client = OAuth2Client(
    client_id="your_client_id",
    client_secret="your_client_secret",
    organization_id="your_org_id",
    environment=Env.DEV,
)
```

---

## Environment Variables Reference

| Variable | Required | Values | Description |
|----------|----------|--------|-------------|
| `SATUSEHAT_ENV` | Yes | `DEV`, `STAGING`, `PROD` | API environment |
| `SATUSEHAT_CLIENT_ID` | Yes | string | OAuth2 client ID |
| `SATUSEHAT_CLIENT_SECRET` | Yes | string | OAuth2 client secret |
| `SATUSEHAT_ORGANIZATION_ID` | Yes | IHS number | Your organization ID |
| `SATUSEHAT_FHIR_BASE_URL` | No | URL | Override FHIR base URL |

---

## Verifying Installation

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

    print("Organization ID:", client.organization_id)
    print("FHIR Base URL:", client.fhir_base_url)

    try:
        token = await client.get_token()
        print("Token OK:", bool(token))
    except Exception as e:
        print("Token error:", e)

asyncio.run(verify())
```

---

## Satu Sehat Developer Portal Setup

1. Register at https://satusehat.kemkes.go.id/developer
2. Create OAuth2 application (Web Application type)
3. Generate client credentials
4. Request scopes: `read:Patient`, `write:Patient`, `read:Encounter`, `write:Encounter`, etc.
5. Register public key (required for JWT authentication)
6. Whitelist your server IP in the developer portal

---

## Project Structure

```
my-satusehat-app/
├── .env
├── pyproject.toml  # or requirements.txt / setup.py
├── main.py
└── config/
    └── __init__.py
```

---

## Dependencies

The library requires Python 3.10+ and uses only the Python standard library for core functionality. Optional dependencies:

| Package | Purpose | Install |
|---------|---------|---------|
| `python-dotenv` | Load `.env` files | `pip install python-dotenv` |
| `httpx` | Async HTTP (already bundled) | — |
| `pydantic` | Data validation (optional) | `pip install pydantic` |
| `pytest` or `pytest-asyncio` | Testing | `pip install pytest pytest-asyncio` |
| `ruff` | Linting | `pip install ruff` |
| `mypy` | Type checking | `pip install mypy` |

The library itself has no mandatory external dependencies beyond Python standard library (`json`, `os`, `datetime`, `uuid`, `asyncio`).
