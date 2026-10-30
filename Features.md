# Features

## FHIR R4 Resource Coverage

**141 kelas PayloadBuilder** (139 resource FHIR R4 + 2 NON-FHIR khusus SATUSEHAT). Daftar otoritatif per kelas: [PayloadBuilder](PayloadBuilder) — dibangkitkan dari `src/Builder/`. Kelompok di bawah adalah pandangan per kategori:

| Category | Resources |
|----------|-----------|
| Patient Administration | `Patient`, `Practitioner`, `PractitionerRole`, `Organization`, `Location`, `RelatedPerson`, `Group`, `Person` |
| Encounters & Care | `Encounter`, `EpisodeOfCare`, `CarePlan`, `CareTeam`, `ClinicalImpression` |
| Clinical | `Observation`, `Condition`, `Procedure`, `DiagnosticReport`, `FamilyMemberHistory`, `RiskAssessment`, `AllergyIntolerance`, `AdverseEvent` |
| Medication | `Medication`, `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense` |
| Immunization | `Immunization`, `ImmunizationEvaluation`, `ImmunizationRecommendation` |
| Diagnostic | `Specimen`, `ImagingStudy`, `MolecularSequence`, `Media`, `ImagingManifest`, `ImagingSelection` |
| Document | `Composition`, `DocumentReference`, `ListResource` |
| Workflow | `Task`, `ServiceRequest`, `RequestGroup`, `Appointment`, `AppointmentResponse`, `Schedule`, `Slot` |
| Financial | `Account`, `Coverage`, `CoverageEligibilityRequest`, `CoverageEligibilityResponse`, `Claim`, `ClaimResponse`, `Invoice`, `ChargeItem`, `ChargeItemDefinition`, `ChargeItemResponse`, `PaymentNotice`, `PaymentReconciliation` |
| Audit & Security | `AuditEvent`, `Consent`, `Provenance`, `VerificationResult` |
| Terminology | `Library`, `ConceptMap`, `NamingSystem`, `CodeSystem`, `ValueSet`, `SearchParameter` |
| Definition | `PlanDefinition`, `ActivityDefinition`, `Questionnaire`, `Measure`, `MeasureReport` |
| Research | `ResearchSubject`, `ResearchDefinition`, `ResearchElementDefinition`, `Evidence`, `EvidenceVariable`, `EffectEvidenceSynthesis`, `RiskEvidenceSynthesis`, `ExampleScenario`, `GenomicStudy` |
| Substances | `Substance`, `SubstanceSpecification`, `SubstanceNucleicAcid`, `SubstanceProtein`, `SubstancePolymer`, `SubstanceSourceMaterial` |
| Other | `Device`, `DeviceDefinition`, `DeviceRequest`, `DeviceUseStatement`, `Flag`, `Goal`, `NutritionOrder`, `Subscription`, `SupplyDelivery`, `SupplyRequest`, `QuestionnaireResponse`, `Linkage`, `Bundle`, `Binary`, `Basic`, `BiologicallyDerivedProduct`, `BodyStructure`, `Communication`, `CommunicationRequest`, `Contract`, `EnrollmentRequest`, `EventDefinition`, `GuidanceResponse`, `MessageDefinition`, `MessageHeader`, `OperationOutcome`, `VisionPrescription`, `TestScript`, `TestReport` |

---

## DataType Classes (32 total)

Atomic FHIR R4 value objects with recursive `toArray()` serialization:

### Core Types
| Class | Description |
|-------|-------------|
| `Identifier` | System + value identifier (e.g. NIK, passport) |
| `HumanName` | Patient/provider name with family, given, prefix, suffix |
| `Address` | Physical address with line, city, district, state, postalCode, country |
| `ContactPoint` | Phone, email, fax with use and system |
| `Reference` | Reference to another FHIR resource |
| `Period` | Date range with start/end |
| `Coding` | Single code from a terminology system |
| `CodeableConcept` | Multi-coding concept with optional text |
| `Narrative` | Human-readable text (XHTML div) |
| `Attachment` | Content attachment (data, contentType, url, size, hash, title) |

### Quantity Types
| Class | Description |
|-------|-------------|
| `Quantity` | Number with unit, system, and code |
| `SimpleQuantity` | Quantity constrained to a single value/unit |
| `Range` | Low/high quantity range |
| `Ratio` | Numerator/denominator ratio |
| `Age` | Age in a unit |
| `Count` | Count with UCUM unit code |
| `Distance` | Distance with UCUM unit code |
| `Duration` | Duration with UCUM unit code |
| `Money` | Monetary amount with currency |

### Structured Types
| Class | Description |
|-------|-------------|
| `Annotation` | Text note with author/time |
| `Timing` | Event scheduling with repeat |
| `TimingRepeat` | Repeat pattern (frequency, period, dayOfWeek, timeOfDay) |
| `Dosage` | Medication dosage instruction |
| `DosageDoseAndRate` | Dose quantity and rate |
| `Extension` | FHIR extension wrapper |

### Utility Types
| Class | Description |
|-------|-------------|
| `Signature` | Digital signature |
| `RelatedArtifact` | Related resources (citation, citation, documentation) |
| `Expression` | FHIRPath expression |
| `TriggerDefinition` | Event trigger definition |
| `DataRequirement` | Data requirements for a module |
| `ParameterDefinition` | Parameter definition |

---

## SSRequest Features

| Feature | Description |
|---------|-------------|
| OAuth2 Auto | Automatic token acquisition and refresh on 401 |
| Retry Logic | Exponential backoff on 429/5xx, max retries configurable |
| Timeout | Configurable HTTP timeout (default 30s) |
| Custom Headers | Add custom headers to all requests |
| SSL Verification | Configurable SSL verify |
| Transaction Logging | Every request logged to `satusehat_log` table |
| FHIRPath PATCH | `patchFhirPath()` for FHIRPath-based partial updates |
| JSON Patch | `patch()` for JSON Patch (RFC 6902) partial updates |

---

## SSResponse Features

| Method | Description |
|--------|-------------|
| `isSuccess()` | True for 2xx responses |
| `isError()` | True for non-2xx responses |
| `getHttpCode()` | Raw HTTP status code |
| `getBody()` | Parsed JSON response body as array |
| `getContent()` | Raw response string |
| `getResourceId()` | Extracts resource ID from response |
| `getErrorMessages()` | Extracts `OperationOutcome` issue messages |

---

## Queue + Worker Features

| Feature | Description |
|---------|-------------|
| SQLite-backed | Durable queue without Redis |
| Retry with DLQ | Failed jobs retry up to N attempts, then DLQ |
| Rate Limiting | 300 RPM configurable |
| Batch Processing | Process up to N jobs per run |
| Worker Commands | `ss:enqueue`, `ss:worker`, `ss:stats`, `ss:dead-letters`, `ss:requeue` |

---

## Validation Error Mapping

`SSValidationError` maps 558+ SATUSEHAT rule numbers to human-readable messages with:
- FHIR path (e.g. `Condition.code`)
- Expected terminology systems
- Indonesian-language descriptions
- Fix hints

```php
use Satusehat\Integration\SSResponse\SSValidationError;

$validator = SSValidationError::fromResponse($resp);
foreach ($validator->getParsedIssues() as $issue) {
    echo "Rule {$issue['rule_number']}: {$issue['description']}\n";
    echo "  Path: {$issue['path']}\n";
    echo "  Expected: {$issue['terminology']}\n";
}
```

---

## Terminology Support

| Resource | Description |
|----------|-------------|
| ICD-10 | Disease diagnosis codes |
| Kode Wilayah Indonesia | Indonesian administrative region codes |
| KFA v2 | KFA (Kamus Farmasi dan Alat Kesehatan) drug codes |
| SNOMED CT | Clinical terminology |
| LOINC | Laboratory and clinical observation codes |
| UCUM | Units of measure codes |
| HL7 Terminology | HL7-defined code systems |

---

## Builder Pattern

All PayloadBuilder classes support:
- **Fluent API** — chain method calls
- **DataType injection** — accept typed DataType objects
- **`build()`** — returns clean FHIR JSON array
- **`json()`** — alias for `build()`, JSON-serializable
- **Null-safe** — `build()` strips null/empty values automatically
- **Nested support** — deeply nested FHIR structures supported
