# Features (Python)

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FHIR R4](https://img.shields.io/badge/FHIR-R4-0077B6?style=flat-square)
![MIT](https://img.shields.io/badge/MIT-License-4ECDC4?style=flat-square)

---

## v1.0.0 Highlights

v1.0.0 is a **ground-up design** of the library's core API layer, built on three pillars:

1. **Typed DataTypes** — 32 immutable FHIR primitive classes (`Identifier`, `CodeableConcept`, `Reference`, etc.) with `to_array()`, typed setters, and automatic null/empty filtering.
2. **Fluent PayloadBuilders** — 38 builder classes with a polymorphic setter API for composing FHIR resource payloads step-by-step.
3. **Structured HTTP Layer** — `SSRequest` (async HTTP client with retry/backoff) and `SSResponse` (parsed response wrapper) that eliminate raw dict handling.

---

## Architecture Overview

```
DataType classes            PayloadBuilder              SSRequest                Satu Sehat API
───────────────────        ────────────────            ───────────────         ──────────────
Identifier                  PatientBuilder()             ss.post('Patient',        POST /fhir-r4/v1/Patient
HumanName  .add_identifier( .add_name(...)             response.is_success()      GET /fhir-r4/v1/Patient/{id}
CodeableConcept  official)  .set_gender('male')        response.get_resource_id() PUT /fhir-r4/v1/Patient/{id}
Reference                   .set_birth_date('...')                        DELETE /fhir-r4/v1/Patient/{id}
Period                      .set_active(True)                                   (auto-retry on 401/429/5xx)
Quantity                    .build()                                                    OAuth2 Token
Range                       + 37 more builders                                 auto-refresh on expiry
Ratio                        auto-refresh token on 401                          managed by OAuth2Client
Dosage                       exponential backoff (2^n sec, cap 60s)
...                          max_retries: configurable (default 5)
```

---

## Package Components

### DataType Classes — 32 types

Module path: `satusehat_integration.datatype`

All DataTypes inherit from a base `DataType` class with `to_array()` output and typed setters.

| # | Class | Description |
|---|-------|-------------|
| 1 | DataType | Abstract base; to_array(), typed setters |
| 2 | Address | FHIR Address type |
| 3 | Age | Age quantity (extends Quantity) |
| 4 | Annotation | Clinical annotation/comment |
| 5 | Attachment | Content attachment |
| 6 | CodeableConcept | Coding array + text |
| 7 | Coding | system, code, display |
| 8 | ContactPoint | Phone/email/fax |
| 9 | Count | Count quantity (extends Quantity) |
| 10 | DataRequirement | Data requirements for queries |
| 11 | Distance | Distance quantity (extends Quantity) |
| 12 | Dosage | Medication dosage instructions |
| 13 | DosageDoseAndRate | Dosage dose and rate |
| 14 | Duration | Duration quantity (extends Quantity) |
| 15 | Expression | Clinical expression |
| 16 | Extension | FHIR extension wrapper |
| 17 | HumanName | Person name |
| 18 | Identifier | Identifier with system/value |
| 19 | Money | Monetary amount |
| 20 | Narrative | XHTML narrative |
| 21 | ParameterDefinition | Parameter definition |
| 22 | Period | Start/end time period |
| 23 | Quantity | Numeric value with unit |
| 24 | Range | Low/high range |
| 25 | Ratio | Numerator/denominator |
| 26 | Reference | Reference to another resource |
| 27 | RelatedArtifact | Related resource artifact |
| 28 | Signature | Digital signature |
| 29 | SimpleQuantity | Quantity with UCUM constraint |
| 30 | Timing | Event timing schedule |
| 31 | TimingRepeat | Repeat timing pattern |
| 32 | TriggerDefinition | Event trigger |

### Base DataType class:

```python
# satusehat_integration/datatype/base.py
from abc import ABC, abstractmethod
from typing import Any, Optional

class DataType(ABC):
    """Abstract base for all FHIR data types."""

    def to_array(self) -> dict[str, Any]:
        """Return filtered object vars (removes None/empty values)."""

    # Typed setters for type coercion
    def bool(self, v: bool) -> None: ...
    def str(self, v: str) -> None: ...
    def int(self, v: int) -> None: ...
    def float(self, v: float) -> None: ...
    def dt(self, v: datetime) -> None: ...
```

### PayloadBuilder Classes — 38 builders

All 38 resources support the fluent PayloadBuilder API.

| # | Class | Resource Type | Key Methods |
|---|-------|--------------|-------------|
| 1 | PayloadBuilderOrganization | Organization | set_name(), set_type(), add_address(), add_telecom() |
| 2 | PayloadBuilderLocation | Location | set_status(), set_name(), set_mode(), set_managing_organization() |
| 3 | PayloadBuilderPractitioner | Practitioner | set_identifier(), set_active(), add_name() |
| 4 | PayloadBuilderPractitionerRole | PractitionerRole | set_practitioner(), set_organization(), set_status(), add_specialty() |
| 5 | PayloadBuilderPatient | Patient | set_nik(), set_name(), set_gender(), set_birth_date(), set_marital_status(), add_address() |
| 6 | PayloadBuilderEncounter | Encounter | set_status(), set_class(), set_patient(), set_participant(), add_diagnosis() |
| 7 | PayloadBuilderCondition | Condition | set_clinical_status(), set_code(), set_subject(), set_encounter(), add_evidence() |
| 8 | PayloadBuilderObservation | Observation | set_status(), set_code(), set_subject(), set_value(), set_component() |
| 9 | PayloadBuilderProcedure | Procedure | set_status(), set_code(), set_subject(), set_encounter(), set_performed() |
| 10 | PayloadBuilderMedicationRequest | MedicationRequest | set_status(), set_intent(), set_medication(), set_subject(), set_dosage_instruction() |
| 11 | PayloadBuilderBundle | Bundle | set_type(), add_entry(), add_patient_entry(), add_encounter_entry() |
| 12 | PayloadBuilderCarePlan | CarePlan | set_status(), set_intent(), set_subject(), set_author(), add_activity() |
| 13 | PayloadBuilderComposition | Composition | set_status(), set_type(), set_subject(), set_author(), add_section() |
| 14 | PayloadBuilderClinicalImpression | ClinicalImpression | set_status(), set_subject(), set_encounter(), set_assessor(), add_finding() |
| 15 | PayloadBuilderGoal | Goal | set_lifecycle_status(), set_description(), set_subject(), set_start_date() |
| 16 | PayloadBuilderNutritionOrder | NutritionOrder | set_status(), set_subject(), set_date_time(), set_oral_diet() |
| 17 | PayloadBuilderAllergyIntolerance | AllergyIntolerance | set_clinical_status(), set_code(), set_patient(), set_reaction() |
| 18 | PayloadBuilderDevice | Device | set_udi_carrier(), set_status(), set_type(), set_patient() |
| 19 | PayloadBuilderDiagnosticReport | DiagnosticReport | set_status(), set_code(), set_subject(), add_result() |
| 20 | PayloadBuilderDocumentReference | DocumentReference | set_status(), set_type(), set_subject(), set_content() |
| 21 | PayloadBuilderEpisodeOfCare | EpisodeOfCare | set_status(), set_type(), set_patient(), set_managing_organization() |
| 22 | PayloadBuilderFamilyMemberHistory | FamilyMemberHistory | set_status(), set_patient(), add_condition() |
| 23 | PayloadBuilderGenomicStudy | GenomicStudy | set_status(), set_type(), set_subject(), add_analyzer() |
| 24 | PayloadBuilderGroup | Group | set_type(), set_name(), add_member() |
| 25 | PayloadBuilderImmunization | Immunization | set_status(), set_vaccine_code(), set_patient(), set_occurrence_date_time() |
| 26 | PayloadBuilderMedication | Medication | set_code(), set_status(), set_form() |
| 27 | PayloadBuilderMedicationAdministration | MedicationAdministration | set_status(), set_medication(), set_subject(), set_effective() |
| 28 | PayloadBuilderMedicationDispense | MedicationDispense | set_status(), set_medication(), set_subject(), set_when_handed_over() |
| 29 | PayloadBuilderMedicationStatement | MedicationStatement | set_status(), set_medication(), set_subject(), set_effective() |
| 30 | PayloadBuilderMolecularSequence | MolecularSequence | set_type(), set_patient(), set_seq_quantity() |
| 31 | PayloadBuilderQuestionnaireResponse | QuestionnaireResponse | set_status(), set_subject(), add_item() |
| 32 | PayloadBuilderRelatedPerson | RelatedPerson | set_active(), set_patient(), add_name(), add_telecom() |
| 33 | PayloadBuilderRiskAssessment | RiskAssessment | set_status(), set_subject(), add_prediction() |
| 34 | PayloadBuilderServiceRequest | ServiceRequest | set_status(), set_intent(), set_code(), set_subject() |
| 35 | PayloadBuilderSpecimen | Specimen | set_type(), set_subject(), add_collection() |
| 36 | PayloadBuilderSubstance | Substance | set_code(), set_description(), add_ingredient() |
| 37 | PayloadBuilderTask | Task | set_status(), set_intent(), set_description(), set_owner() |
| 38 | PayloadBuilderAccount | Account | set_status(), set_type(), set_name(), add_balance() |

### Base Builder class:

```python
# satusehat_integration/builder/base.py
from typing import Any

class Builder:
    """Abstract base for all PayloadBuilder classes."""

    def __init__(self) -> None:
        self._data: dict[str, Any] = {}

    def _set(self, key: str, value: Any) -> "Builder": ...
    def _push(self, key: str, value: Any) -> "Builder": ...
    def _merge(self, additional: dict[str, Any]) -> "Builder": ...
    def build(self) -> dict[str, Any]: ...
```

### SSRequest HTTP Client

```python
# satusehat_integration/ss_request.py
import asyncio
from dataclasses import dataclass
from typing import Any, Optional

@dataclass
class SSConfig:
    max_retries: int = 5
    timeout: int = 30  # seconds
    verify_ssl: bool = True

class SSRequest:
    def __init__(self, oauth2: OAuth2Client, config: Optional[SSConfig] = None) -> None: ...

    async def get(self, resource_path: str, id: str = "", params: dict[str, str] | None = None) -> SSResponse: ...
    async def post(self, resource_path: str, payload: dict[str, Any]) -> SSResponse: ...
    async def put(self, resource_path: str, payload: dict[str, Any]) -> SSResponse: ...
    async def delete(self, resource_path: str) -> SSResponse: ...
```

### SSResponse Wrapper

```python
# satusehat_integration/ss_response.py
class SSResponse:
    def is_success(self) -> bool: ...
    def is_error(self) -> bool: ...
    def get_http_code(self) -> int: ...
    def get_body(self) -> dict[str, Any]: ...
    def get_resource_id(self) -> str | None: ...
    def get_error_messages(self) -> list[str]: ...
```

---

## OAuth & Auth

| Feature | Status | Notes |
|---------|--------|-------|
| OAuth2 auto token management | ✅ | Token resolved on every request |
| KYC SATUSEHAT Centang Biru | ✅ | Via `KYC` class |
| Token persistence (database) | ✅ | Stored in DB, refreshed on expiry |
| Auto token refresh | ✅ | On 401 response, handled by SSRequest |

---

## FHIR Resources — 38 resources

All 38 resources supported via PayloadBuilder (fluent API).

### Vital Signs (Observation)

- Blood Pressure (Systolic/Diastolic) — LOINC `85354-9`
- Heart Rate — LOINC `8867-4`
- Temperature — LOINC `8310-5`
- SpO2 — LOINC `2708-6`
- Respiratory Rate — LOINC `9279-1`

---

## Terminology

| Feature | Status | Notes |
|---------|--------|-------|
| ICD-10 (Diagnosis) | ✅ | 18,547 codes via seeder |
| ICD-9CM (Procedure) | 🔲 | — |
| KFA v2 API | ✅ | Via `KFA` class |
| LOINC (Lab & Radiology) | 🔲 | — |
| SNOMED-CT | 🔲 | — |
| Kode Wilayah Indonesia | ✅ | 91,592 entries via seeder |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 4.11.0 | 2026-08-29 | feat: 112 FHIR R4 builders (50 SATUSEHAT + 62 FHIR R4) |
| 1.0.0 | 2026-08-29 | Initial release: DataType (32 classes), SSRequest, SSResponse, PayloadBuilder (38 classes) |
