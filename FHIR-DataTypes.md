# FHIR DataTypes

Package: `satusehat_integration`

All DataTypes are Python classes with `to_array()` method returning FHIR JSON (nil values excluded).

---

## Identity & Person

### Identifier
```python
from satusehat_integration.datatype.datatypes import (
    Identifier, CodeableConcept, Period, Reference
)

identifier = Identifier(
    system='http://sys-ids.kemkes.go.id/nik',
    value='3312345678901234',
    use='official',
    type=CodeableConcept(text='NIK'),
    period=Period(start='2020-01-01T00:00:00+00:00'),
    assigner=Reference(reference='Organization/123'),
)
# to_array(): {"system":"...","value":"3312345678901234","use":"official","type":{"coding":[],"text":"NIK"},"period":{"start":"2020-01-01T00:00:00+00:00"},"assigner":{"reference":"Organization/123"}}
```

### HumanName
```python
from satusehat_integration.datatype.datatypes import HumanName

name = HumanName(
    use='official',
    family='Doe',
    given=['John', 'Michael'],
    prefix=['Dr.'],
    suffix=['SpPD'],
)
# to_array(): {"use":"official","family":"Doe","given":["John","Michael"],"prefix":["Dr."],"suffix":["SpPD"]}
```

### Address
```python
from satusehat_integration.datatype.datatypes import Address

address = Address(
    use='home',
    type='physical',
    line=['Jl. Sudirman No. 123'],
    city='Jakarta',
    district='Menteng',
    postal_code='10310',
    country='ID',
)
```

### ContactPoint
```python
from satusehat_integration.datatype.datatypes import ContactPoint

phone = ContactPoint(
    system='phone',
    value='+6281234567890',
    use='mobile',
)
```

---

## Coding & Concept

### Coding
```python
from satusehat_integration.datatype.datatypes import Coding

gender = Coding(
    system='http://hl7.org/fhir/administrative-gender',
    code='male',
    display='Male',
)
```

### CodeableConcept
```python
from satusehat_integration.datatype.datatypes import CodeableConcept, Coding

# Constructor with Coding
gender = CodeableConcept(
    coding=Coding(
        system='http://hl7.org/fhir/administrative-gender',
        code='male',
        display='Male',
    ),
    text='Male',
)

# Fluent multiple codings
condition_code = (
    CodeableConcept()
    .add_coding(Coding(
        system='http://terminology.kemkes.go.id/CodeSystem/clinical-term',
        code='A00.1',
        display='Cholera due to Vibrio cholerae',
    ))
    .add_coding(Coding(
        system='http://hl7.org/fhir/sid/icd-10',
        code='A00.1',
        display='Cholera due to Vibrio cholerae',
    ))
    .set_text('A00.1 - Cholera')
)
```

---

## Medical / Clinical

### Quantity
```python
from satusehat_integration.datatype.datatypes import Quantity

quantity = Quantity(
    value=120.5,
    comparator='>=',
    unit='mmHg',
    system='http://unitsofmeasure.org',
    code='mm[Hg]',
)
```

### Range, Ratio, Annotation
```python
from satusehat_integration.datatype.datatypes import Range, Quantity, Ratio, Annotation

range = Range(
    low=Quantity(value=90, unit='mmHg'),
    high=Quantity(value=140, unit='mmHg'),
)

ratio = Ratio(
    numerator=Quantity(value=1, unit='tab'),
    denominator=Quantity(value=1, unit='day'),
)

note = Annotation(
    author_string='Dr. Smith',
    text='Patient shows improvement',
    time='2024-01-15T10:30:00+00:00',
)
```

---

## Temporal

### Period
```python
from satusehat_integration.datatype.datatypes import Period

period = Period(
    start='2024-01-01T00:00:00+00:00',
    end='2024-12-31T23:59:59+00:00',
)
```

---

## Document / Content

### Narrative
```python
from satusehat_integration.datatype.datatypes import Narrative

narrative = Narrative(
    status='generated',
    div='<div xmlns="http://www.w3.org/1999/xhtml"><p>Patient in stable condition.</p></div>',
)
```

### Attachment
```python
from satusehat_integration.datatype.datatypes import Attachment
import base64

attachment = Attachment(
    content_type='application/pdf',
    language='id-ID',
    data=base64.b64encode(pdf_content).decode(),
    title='Lab Results',
    creation='2024-01-15T10:00:00+00:00',
)
```

---

## Reference & Infrastructure

### Reference
```python
from satusehat_integration.datatype.datatypes import Reference

ref = Reference(
    reference='Patient/abc-123-uuid',
    display='John Doe',
)
# to_array(): {"reference":"Patient/abc-123-uuid","display":"John Doe"}
```

### Extension
```python
from satusehat_integration.datatype.datatypes import Extension

ext = Extension(
    url='http://hl7.org/fhir/StructureDefinition/patient-nationality',
    value_string='Indonesia',
)
```

### Money
```python
from satusehat_integration.datatype.datatypes import Money

amount = Money(value=150000.00, currency='IDR')
# to_array(): {"value":150000.00,"currency":"IDR"}
```

---

## All 32 DataType Classes

| # | Class | Description |
|---|-------|-------------|
| 1 | `DataType` | Abstract base; to_array(), nil filtering |
| 2 | `Identifier` | Identifier with system/value |
| 3 | `HumanName` | Person name |
| 4 | `Address` | FHIR Address |
| 5 | `ContactPoint` | Phone/email/fax |
| 6 | `CodeableConcept` | Coding array + text |
| 7 | `Coding` | system, code, display |
| 8 | `Reference` | Reference to another resource |
| 9 | `Period` | Start/end time period |
| 10 | `Quantity` | Numeric value with unit |
| 11 | `SimpleQuantity` | UCUM-constrained Quantity |
| 12 | `Range` | Low/high range |
| 13 | `Ratio` | Numerator/denominator |
| 14 | `Age` | Age quantity |
| 15 | `Duration` | Duration quantity |
| 16 | `Distance` | Distance quantity |
| 17 | `Count` | Count quantity |
| 18 | `Money` | Monetary amount |
| 19 | `Narrative` | XHTML narrative |
| 20 | `Annotation` | Clinical annotation |
| 21 | `Attachment` | Content attachment |
| 22 | `Signature` | Digital signature |
| 23 | `Dosage` | Medication dosage instructions |
| 24 | `DosageDoseAndRate` | Dosage dose and rate |
| 25 | `Timing` | Event timing schedule |
| 26 | `TimingRepeat` | Repeat timing pattern |
| 27 | `Extension` | FHIR extension wrapper |
| 28 | `RelatedArtifact` | Related resource artifact |
| 29 | `Expression` | Clinical expression |
| 30 | `TriggerDefinition` | Event trigger |
| 31 | `ParameterDefinition` | Parameter definition |
| 32 | `DataRequirement` | Data requirements for queries |
