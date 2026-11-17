# PayloadBuilder

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

One builder per resource — 141 in total, named `<Resource>Builder` in `src/builder/`.

```python
from src.builder import PatientBuilder
from src.datatype.datatypes import Identifier, HumanName

patient = (
    PatientBuilder()
    .add_identifier(Identifier(system="https://fhir.kemkes.go.id/id/nik", value="3312345678901234", use="official"))
    .add_name(HumanName(family="Sitorus", given=["John"], use="official"))
    .set_gender("male")
    .set_birth_date("1990-08-15")
    .set_active(True)
    .build()
)
```

### Conventions

- **Python naming**: methods are `snake_case` (`set_status`, `add_identifier`), the class is
  `PascalCase`.
- **Setters return `self`**, so calls chain; `build()` returns a plain `dict`.
- **Empty values are dropped** — `None` and `""` never reach the payload, which is why a required field can
  be missing from a payload that looked complete in code.
- **Data types are objects** from `src.datatype.datatypes` (33 classes); `build()` converts them through
  `to_array()`.
- **No validation.** The builder never rejects input; the server decides, and `SSValidationError` reads the
  answer.
- **Three builders do not extend `BaseBuilder`** (`BillingStatusBuilder`, `EndpointBuilder`,
  `PurificationDecisionBuilder`) — they carry their own `set`/`push` helpers. Same surface, different
  parent; keep that in mind when relying on `isinstance`.
- **Seven builders target names that do not exist in FHIR R4** and are marked `not in R4` below; a FHIR R4
  server rejects those payloads.

---

## Bahasa Indonesia

Satu builder per resource — total 141, dinamai `<Resource>Builder` di `src/builder/`.

```python
from src.builder import PatientBuilder
from src.datatype.datatypes import Identifier, HumanName

patient = (
    PatientBuilder()
    .add_identifier(Identifier(system="https://fhir.kemkes.go.id/id/nik", value="3312345678901234", use="official"))
    .add_name(HumanName(family="Sitorus", given=["John"], use="official"))
    .set_gender("male")
    .set_birth_date("1990-08-15")
    .set_active(True)
    .build()
)
```

### Kebiasaan yang berlaku

- **Penamaan Python**: metode `snake_case` (`set_status`, `add_identifier`), kelas `PascalCase`.
- **Setter mengembalikan `self`**, jadi bisa dirangkai; `build()` mengembalikan `dict` biasa.
- **Nilai kosong dibuang** — `None` dan `""` tidak pernah sampai ke payload, karena itu field wajib bisa
  hilang dari payload yang terlihat lengkap di kode.
- **Tipe data berupa objek** dari `src.datatype.datatypes` (33 kelas); `build()` mengonversinya lewat
  `to_array()`.
- **Tanpa validasi.** Builder tidak pernah menolak input; server yang memutuskan, dan `SSValidationError`
  membaca jawabannya.
- **Tiga builder tidak mewarisi `BaseBuilder`** (`BillingStatusBuilder`, `EndpointBuilder`,
  `PurificationDecisionBuilder`) — ketiganya membawa `set`/`push` sendiri. Permukaan sama, induk berbeda;
  ingat itu saat mengandalkan `isinstance`.
- **Tujuh builder menyasar nama yang tidak ada di FHIR R4** dan bertanda `not in R4` di bawah; server FHIR
  R4 akan menolak payload tersebut.

---

## Builder index

| # | Resource | Builder | Sample methods | Spec |
|---|---|---|---|---|
| 1 | Account | `AccountBuilder` | set_id(), set_status(), set_type() | [R4](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | `ActivityDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/activitydefinition.html) |
| 3 | AdverseEvent | `AdverseEventBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/adverseevent.html) |
| 4 | AllergyIntolerance | `AllergyIntoleranceBuilder` | add_identifier(), set_clinical_status(), set_verification_status() | [R4](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 5 | Appointment | `AppointmentBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | `AppointmentResponseBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 7 | AuditEvent | `AuditEventBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/auditevent.html) |
| 8 | Basic | `BasicBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | `BillingStatusBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 10 | Binary | `BinaryBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | `BiologicallyDerivedProductBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 12 | BodyStructure | `BodyStructureBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/bodystructure.html) |
| 13 | Bundle | `BundleBuilder` | set_type(), set_timestamp(), set_total() | [R4](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | `CapabilityStatementBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/capabilitystatement.html) |
| 15 | CarePlan | `CarePlanBuilder` | set_id(), set_status(), set_intent() | [R4](https://hl7.org/fhir/R4/careplan.html) |
| 16 | CareTeam | `CareTeamBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/careteam.html) |
| 17 | CatalogEntry | `CatalogEntryBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/catalogentry.html) |
| 18 | ChargeItem | `ChargeItemBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/chargeitem.html) |
| 19 | ChargeItemDefinition | `ChargeItemDefinitionBuilder` | set_id(), add_identifier(), set_url() | [R4](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 20 | ChargeItemResponse | `ChargeItemResponseBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 21 | Claim | `ClaimBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | `ClaimResponseBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/claimresponse.html) |
| 23 | ClinicalImpression | `ClinicalImpressionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 24 | Communication | `CommunicationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | `CommunicationRequestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/communicationrequest.html) |
| 26 | Composition | `CompositionBuilder` | set_id(), set_status(), set_type() | [R4](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | `ConditionBuilder` | set_id(), add_identifier(), set_clinical_status() | [R4](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | `ConsentBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | `ContractBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | `CoverageBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | `CoverageEligibilityRequestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 32 | CoverageEligibilityResponse | `CoverageEligibilityResponseBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 33 | DetectedIssue | `DetectedIssueBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/detectedissue.html) |
| 34 | Device | `DeviceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | `DeviceDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/devicedefinition.html) |
| 36 | DeviceMetric | `DeviceMetricBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/devicemetric.html) |
| 37 | DeviceRequest | `DeviceRequestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/devicerequest.html) |
| 38 | DeviceUseStatement | `DeviceUseStatementBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 39 | DiagnosticReport | `DiagnosticReportBuilder` | add_identifier(), set_status(), add_category() | [R4](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 40 | DocumentManifest | `DocumentManifestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/documentmanifest.html) |
| 41 | DocumentReference | `DocumentReferenceBuilder` | set_id(), set_status(), set_doc_status() | [R4](https://hl7.org/fhir/R4/documentreference.html) |
| 42 | EffectEvidenceSynthesis | `EffectEvidenceSynthesisBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 43 | Encounter | `EncounterBuilder` | add_identifier(), set_status(), set_class() | [R4](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | `EndpointBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | `EnrollmentRequestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 46 | EnrollmentResponse | `EnrollmentResponseBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/enrollmentresponse.html) |
| 47 | EpisodeOfCare | `EpisodeOfCareBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/episodeofcare.html) |
| 48 | EventDefinition | `EventDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/eventdefinition.html) |
| 49 | Evidence | `EvidenceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | `EvidenceVariableBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/evidencevariable.html) |
| 51 | ExampleScenario | `ExampleScenarioBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/examplescenario.html) |
| 52 | ExplanationOfBenefit | `ExplanationOfBenefitBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/explanationofbenefit.html) |
| 53 | FamilyMemberHistory | `FamilyMemberHistoryBuilder` | set_id(), add_identifier(), set_instantiates_canonical() | [R4](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 54 | Flag | `FlagBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | `GenomicStudyBuilder` | set_meta_profile(), set_id(), add_identifier() | **not in R4** |
| 56 | Goal | `GoalBuilder` | set_id(), add_identifier(), set_lifecycle_status() | [R4](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | `GroupBuilder` | set_meta_profile(), set_id(), add_identifier() | [R4](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | `GuidanceResponseBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 59 | HealthcareService | `HealthcareServiceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/healthcareservice.html) |
| 60 | ImagingManifest | `ImagingManifestBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 61 | ImagingSelection | `ImagingSelectionBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 62 | ImagingStudy | `ImagingStudyBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/imagingstudy.html) |
| 63 | Immunization | `ImmunizationBuilder` | set_id(), add_identifier(), set_meta_profile() | [R4](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | `ImmunizationEvaluationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 65 | ImmunizationRecommendation | `ImmunizationRecommendationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 66 | InsurancePlan | `InsurancePlanBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/insuranceplan.html) |
| 67 | Invoice | `InvoiceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | `LibraryBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | `LinkageBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/linkage.html) |
| 70 | List | `ListResourceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/list.html) |
| 71 | Location | `LocationBuilder` | add_identifier(), set_status(), set_name() | [R4](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | `MeasureBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | `MeasureReportBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/measurereport.html) |
| 74 | Media | `MediaBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | `MedicationBuilder` | set_meta_profile(), set_id(), add_identifier() | [R4](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | `MedicationAdministrationBuilder` | set_id(), add_identifier(), set_medication_reference() | [R4](https://hl7.org/fhir/R4/medicationadministration.html) |
| 77 | MedicationDispense | `MedicationDispenseBuilder` | set_id(), add_identifier(), set_medication_reference() | [R4](https://hl7.org/fhir/R4/medicationdispense.html) |
| 78 | MedicationKnowledge | `MedicationKnowledgeBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicationknowledge.html) |
| 79 | MedicationRequest | `MedicationRequestBuilder` | set_id(), add_identifier(), add_category() | [R4](https://hl7.org/fhir/R4/medicationrequest.html) |
| 80 | MedicationStatement | `MedicationStatementBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicationstatement.html) |
| 81 | MedicinalProduct | `MedicinalProductBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproduct.html) |
| 82 | MedicinalProductAuthorization | `MedicinalProductAuthorizationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductauthorization.html) |
| 83 | MedicinalProductContraindication | `MedicinalProductContraindicationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductcontraindication.html) |
| 84 | MedicinalProductIndication | `MedicinalProductIndicationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductindication.html) |
| 85 | MedicinalProductIngredient | `MedicinalProductIngredientBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductingredient.html) |
| 86 | MedicinalProductInteraction | `MedicinalProductInteractionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductinteraction.html) |
| 87 | MedicinalProductManufactured | `MedicinalProductManufacturedBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductmanufactured.html) |
| 88 | MedicinalProductPackaged | `MedicinalProductPackagedBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductpackaged.html) |
| 89 | MedicinalProductPharmaceutical | `MedicinalProductPharmaceuticalBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductpharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | `MedicinalProductUndesirableEffectBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/medicinalproductundesirableeffect.html) |
| 91 | MessageDefinition | `MessageDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/messagedefinition.html) |
| 92 | MessageHeader | `MessageHeaderBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/messageheader.html) |
| 93 | MolecularSequence | `MolecularSequenceBuilder` | set_id(), set_type(), set_coordinate_system() | [R4](https://hl7.org/fhir/R4/molecularsequence.html) |
| 94 | NutritionOrder | `NutritionOrderBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/nutritionorder.html) |
| 95 | Observation | `ObservationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | `ObservationDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/observationdefinition.html) |
| 97 | OperationOutcome | `OperationOutcomeBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/operationoutcome.html) |
| 98 | Organization | `OrganizationBuilder` | add_identifier(), set_name(), add_alias() | [R4](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | `OrganizationAffiliationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/organizationaffiliation.html) |
| 100 | Patient | `PatientBuilder` | add_identifier(), add_name(), add_telecom() | [R4](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | `PaymentNoticeBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/paymentnotice.html) |
| 102 | PaymentReconciliation | `PaymentReconciliationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 103 | Person | `PersonBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | `PlanDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/plandefinition.html) |
| 105 | Practitioner | `PractitionerBuilder` | add_identifier(), add_name(), add_telecom() | [R4](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | `PractitionerRoleBuilder` | set_id(), add_identifier(), set_active() | [R4](https://hl7.org/fhir/R4/practitionerrole.html) |
| 107 | Procedure | `ProcedureBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | `ProvenanceBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | `PurificationDecisionBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 110 | Questionnaire | `QuestionnaireBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | `QuestionnaireResponseBuilder` | set_id(), set_status(), set_questionnaire() | [R4](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 112 | RelatedPerson | `RelatedPersonBuilder` | set_id(), add_identifier(), set_active() | [R4](https://hl7.org/fhir/R4/relatedperson.html) |
| 113 | RequestGroup | `RequestGroupBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/requestgroup.html) |
| 114 | ResearchDefinition | `ResearchDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/researchdefinition.html) |
| 115 | ResearchElementDefinition | `ResearchElementDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 116 | ResearchStudy | `ResearchStudyBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/researchstudy.html) |
| 117 | ResearchSubject | `ResearchSubjectBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/researchsubject.html) |
| 118 | ResourceGuide | `ResourceGuideBuilder` | set_id(), add_identifier(), set_status() | **not in R4** |
| 119 | RiskAssessment | `RiskAssessmentBuilder` | set_id(), set_status(), set_subject() | [R4](https://hl7.org/fhir/R4/riskassessment.html) |
| 120 | RiskEvidenceSynthesis | `RiskEvidenceSynthesisBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 121 | Schedule | `ScheduleBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | `SearchParameterBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/searchparameter.html) |
| 123 | ServiceRequest | `ServiceRequestBuilder` | set_id(), add_identifier(), set_requisition() | [R4](https://hl7.org/fhir/R4/servicerequest.html) |
| 124 | Slot | `SlotBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | `SpecimenBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | `SpecimenDefinitionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/specimendefinition.html) |
| 127 | Subscription | `SubscriptionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | `SubstanceBuilder` | set_id(), set_status(), set_code() | [R4](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | `SubstanceNucleicAcidBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 130 | SubstancePolymer | `SubstancePolymerBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substancepolymer.html) |
| 131 | SubstanceProtein | `SubstanceProteinBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substanceprotein.html) |
| 132 | SubstanceReferenceInformation | `SubstanceReferenceInformationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substancereferenceinformation.html) |
| 133 | SubstanceSourceMaterial | `SubstanceSourceMaterialBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 134 | SubstanceSpecification | `SubstanceSpecificationBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/substancespecification.html) |
| 135 | SupplyDelivery | `SupplyDeliveryBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/supplydelivery.html) |
| 136 | SupplyRequest | `SupplyRequestBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/supplyrequest.html) |
| 137 | Task | `TaskBuilder` | set_id(), add_identifier(), set_instantiates_canonical() | [R4](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | `TestReportBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/testreport.html) |
| 139 | TestScript | `TestScriptBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/testscript.html) |
| 140 | VerificationResult | `VerificationResultBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/verificationresult.html) |
| 141 | VisionPrescription | `VisionPrescriptionBuilder` | set_id(), add_identifier(), set_status() | [R4](https://hl7.org/fhir/R4/visionprescription.html) |
