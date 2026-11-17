# PayloadBuilder

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

Namespace `Satusehat\Integration\Builder`. One builder per resource, 141 in total.

### Base class

```php
abstract class Builder
{
    protected array $data = [];

    protected function set(string $key, mixed $value): void
    protected function push(string $key, mixed $value): void   // appends to a 0..* element
    protected function merge(array $arr): void
    public function build(): array
}
```

`set()` writes a field, `push()` appends to a repeating field, `merge()` folds an array in, and
`build()` returns the payload with empty values removed.

### Conventions

- **Fluent setters.** Every `set*` / `add*` returns `$this`, so calls chain.
- **Empty values are dropped.** `null`, `''`, and empty arrays never reach the payload — which is why a
  required field can be missing from a payload that looked complete in code.
- **Data types are objects.** `Identifier`, `HumanName`, `CodeableConcept`, `Reference`, `Quantity`,
  `Period`, … live in `src/DataType/` (33 classes) and are converted on `build()`.
- **No validation in the builder.** The server decides; `SSValidationError` reads the verdict, and
  `Conformance\R4ElementGuard` catches unknown top-level elements before the request.
- **Seven builders target names that do not exist in FHIR R4.** They are marked `not in R4` in the index
  and carry `@deprecated`; a FHIR R4 server rejects those payloads.

---

## Bahasa Indonesia

Namespace `Satusehat\Integration\Builder`. Satu builder per resource, total 141.

### Kelas dasar

```php
abstract class Builder
{
    protected array $data = [];

    protected function set(string $key, mixed $value): void
    protected function push(string $key, mixed $value): void   // menambah ke elemen 0..*
    protected function merge(array $arr): void
    public function build(): array
}
```

`set()` menulis satu field, `push()` menambah ke field berulang, `merge()` melipat array, dan `build()`
mengembalikan payload dengan nilai kosong dibuang.

### Kebiasaan yang berlaku

- **Setter fluent.** Setiap `set*` / `add*` mengembalikan `$this`, jadi bisa dirangkai.
- **Nilai kosong dibuang.** `null`, `''`, dan array kosong tidak pernah sampai ke payload — karena itu
  field wajib bisa hilang dari payload yang terlihat lengkap di kode.
- **Tipe data berupa objek.** `Identifier`, `HumanName`, `CodeableConcept`, `Reference`, `Quantity`,
  `Period`, dan seterusnya ada di `src/DataType/` (33 kelas) dan dikonversi saat `build()`.
- **Tanpa validasi di builder.** Server yang memutuskan; `SSValidationError` membaca putusannya, dan
  `Conformance\R4ElementGuard` menangkap elemen tingkat atas yang tidak dikenal sebelum permintaan.
- **Tujuh builder menyasar nama yang tidak ada di FHIR R4.** Bertanda `not in R4` di indeks dan membawa
  `@deprecated`; server FHIR R4 akan menolak payload tersebut.

---

## Builder index

<!-- GENERATED:builder-index:start -->
**141 PayloadBuilder classes** — 134 FHIR R4 resources + 7 NON-FHIR builders specific to SATUSEHAT (BillingStatus, ChargeItemResponse, GenomicStudy, ImagingManifest, ImagingSelection, PurificationDecision, ResourceGuide).

The index below is generated from `src/Builder/` by `docs/scripts/build-wiki-builder-index.php` — do not edit by hand.

| # | Resource | Class | Key methods | FHIR spec |
|---|----------|-------|-------------|-----------|
| 1 | Account | PayloadBuilderAccount | setStatus(), setType(), setName(), addSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/account.html) |
| 2 | ActivityDefinition | PayloadBuilderActivityDefinition | setId(), addIdentifier(), setStatus(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/activity-definition.html) |
| 3 | AdverseEvent | PayloadBuilderAdverseEvent | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/adverse-event.html) |
| 4 | AllergyIntolerance | PayloadBuilderAllergyIntolerance | addIdentifier(), setClinicalStatus(), setVerificationStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/allergy-intolerance.html) |
| 5 | Appointment | PayloadBuilderAppointment | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/appointment.html) |
| 6 | AppointmentResponse | PayloadBuilderAppointmentResponse | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/appointment-response.html) |
| 7 | AuditEvent | PayloadBuilderAuditEvent | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/audit-event.html) |
| 8 | Basic | PayloadBuilderBasic | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/basic.html) |
| 9 | BillingStatus | PayloadBuilderBillingStatus | setId(), addIdentifier(), setStatus(), setInsurer() | **not in R4** |
| 10 | Binary | PayloadBuilderBinary | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/binary.html) |
| 11 | BiologicallyDerivedProduct | PayloadBuilderBiologicallyDerivedProduct | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/biologically-derived-product.html) |
| 12 | BodyStructure | PayloadBuilderBodyStructure | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/body-structure.html) |
| 13 | Bundle | PayloadBuilderBundle | setId(), setType(), setTimestamp(), setTotal() | [HL7 FHIR](https://hl7.org/fhir/R4/bundle.html) |
| 14 | CapabilityStatement | PayloadBuilderCapabilityStatement | setId(), addIdentifier(), setStatus(), setDate() | [HL7 FHIR](https://hl7.org/fhir/R4/capability-statement.html) |
| 15 | CarePlan | PayloadBuilderCarePlan | setId(), addIdentifier(), setStatus(), setIntent() | [HL7 FHIR](https://hl7.org/fhir/R4/care-plan.html) |
| 16 | CareTeam | PayloadBuilderCareTeam | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/care-team.html) |
| 17 | CatalogEntry | PayloadBuilderCatalogEntry | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/catalog-entry.html) |
| 18 | ChargeItem | PayloadBuilderChargeItem | setId(), addIdentifier(), setStatus(), setPartOf() | [HL7 FHIR](https://hl7.org/fhir/R4/charge-item.html) |
| 19 | ChargeItemDefinition | PayloadBuilderChargeItemDefinition | setId(), addIdentifier(), setUrl(), setVersion() | [HL7 FHIR](https://hl7.org/fhir/R4/charge-item-definition.html) |
| 20 | ChargeItemResponse | PayloadBuilderChargeItemResponse | setId(), addIdentifier(), setStatus(), setChargeItem() | **not in R4** |
| 21 | Claim | PayloadBuilderClaim | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/claim.html) |
| 22 | ClaimResponse | PayloadBuilderClaimResponse | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/claim-response.html) |
| 23 | ClinicalImpression | PayloadBuilderClinicalImpression | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/clinical-impression.html) |
| 24 | Communication | PayloadBuilderCommunication | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/communication.html) |
| 25 | CommunicationRequest | PayloadBuilderCommunicationRequest | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/communication-request.html) |
| 26 | Composition | PayloadBuilderComposition | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/composition.html) |
| 27 | Condition | PayloadBuilderCondition | setId(), addIdentifier(), setClinicalStatus(), setVerificationStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/condition.html) |
| 28 | Consent | PayloadBuilderConsent | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/consent.html) |
| 29 | Contract | PayloadBuilderContract | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/contract.html) |
| 30 | Coverage | PayloadBuilderCoverage | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/coverage.html) |
| 31 | CoverageEligibilityRequest | PayloadBuilderCoverageEligibilityRequest | setId(), addIdentifier(), setStatus(), setPriority() | [HL7 FHIR](https://hl7.org/fhir/R4/coverage-eligibility-request.html) |
| 32 | CoverageEligibilityResponse | PayloadBuilderCoverageEligibilityResponse | setId(), addIdentifier(), setStatus(), setPurpose() | [HL7 FHIR](https://hl7.org/fhir/R4/coverage-eligibility-response.html) |
| 33 | DetectedIssue | PayloadBuilderDetectedIssue | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/detected-issue.html) |
| 34 | Device | PayloadBuilderDevice | setId(), addIdentifier(), setStatus(), setManufacturer() | [HL7 FHIR](https://hl7.org/fhir/R4/device.html) |
| 35 | DeviceDefinition | PayloadBuilderDeviceDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/device-definition.html) |
| 36 | DeviceMetric | PayloadBuilderDeviceMetric | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/device-metric.html) |
| 37 | DeviceRequest | PayloadBuilderDeviceRequest | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/device-request.html) |
| 38 | DeviceUseStatement | PayloadBuilderDeviceUseStatement | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/device-use-statement.html) |
| 39 | DiagnosticReport | PayloadBuilderDiagnosticReport | setId(), addIdentifier(), setStatus(), addCategory() | [HL7 FHIR](https://hl7.org/fhir/R4/diagnostic-report.html) |
| 40 | DocumentManifest | PayloadBuilderDocumentManifest | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/document-manifest.html) |
| 41 | DocumentReference | PayloadBuilderDocumentReference | setId(), addIdentifier(), setMasterIdentifier(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/document-reference.html) |
| 42 | EffectEvidenceSynthesis | PayloadBuilderEffectEvidenceSynthesis | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/effect-evidence-synthesis.html) |
| 43 | Encounter | PayloadBuilderEncounter | setId(), addIdentifier(), setStatus(), setClass() | [HL7 FHIR](https://hl7.org/fhir/R4/encounter.html) |
| 44 | Endpoint | PayloadBuilderEndpoint | setId(), addIdentifier(), setStatus(), setConnectionType() | [HL7 FHIR](https://hl7.org/fhir/R4/endpoint.html) |
| 45 | EnrollmentRequest | PayloadBuilderEnrollmentRequest | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/enrollment-request.html) |
| 46 | EnrollmentResponse | PayloadBuilderEnrollmentResponse | setId(), addIdentifier(), setStatus(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/enrollment-response.html) |
| 47 | EpisodeOfCare | PayloadBuilderEpisodeOfCare | setId(), addIdentifier(), setStatus(), addStatusHistory() | [HL7 FHIR](https://hl7.org/fhir/R4/episode-of-care.html) |
| 48 | EventDefinition | PayloadBuilderEventDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/event-definition.html) |
| 49 | Evidence | PayloadBuilderEvidence | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/evidence.html) |
| 50 | EvidenceVariable | PayloadBuilderEvidenceVariable | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/evidence-variable.html) |
| 51 | ExampleScenario | PayloadBuilderExampleScenario | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/example-scenario.html) |
| 52 | ExplanationOfBenefit | PayloadBuilderExplanationOfBenefit | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/explanation-of-benefit.html) |
| 53 | FamilyMemberHistory | PayloadBuilderFamilyMemberHistory | setId(), addIdentifier(), setInstantiatesCanonical(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/family-member-history.html) |
| 54 | Flag | PayloadBuilderFlag | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/flag.html) |
| 55 | GenomicStudy | PayloadBuilderGenomicStudy | setMetaProfile(), setId(), addIdentifier(), setStatus() | **not in R4** |
| 56 | Goal | PayloadBuilderGoal | setId(), addIdentifier(), setLifecycleStatus(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/goal.html) |
| 57 | Group | PayloadBuilderGroup | setMetaProfile(), setId(), addIdentifier(), setActive() | [HL7 FHIR](https://hl7.org/fhir/R4/group.html) |
| 58 | GuidanceResponse | PayloadBuilderGuidanceResponse | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/guidance-response.html) |
| 59 | HealthcareService | PayloadBuilderHealthcareService | setId(), addIdentifier(), setStatus(), setName() | [HL7 FHIR](https://hl7.org/fhir/R4/healthcare-service.html) |
| 60 | ImagingManifest | PayloadBuilderImagingManifest | setId(), addIdentifier(), setStatus(), setCode() | **not in R4** |
| 61 | ImagingSelection | PayloadBuilderImagingSelection | setId(), addIdentifier(), setStatus(), setCode() | **not in R4** |
| 62 | ImagingStudy | PayloadBuilderImagingStudy | setId(), addIdentifier(), setStatus(), addModality() | [HL7 FHIR](https://hl7.org/fhir/R4/imaging-study.html) |
| 63 | Immunization | PayloadBuilderImmunization | setMetaProfile(), setId(), addIdentifier(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/immunization.html) |
| 64 | ImmunizationEvaluation | PayloadBuilderImmunizationEvaluation | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/immunization-evaluation.html) |
| 65 | ImmunizationRecommendation | PayloadBuilderImmunizationRecommendation | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/immunization-recommendation.html) |
| 66 | InsurancePlan | PayloadBuilderInsurancePlan | setId(), addIdentifier(), setStatus(), setName() | [HL7 FHIR](https://hl7.org/fhir/R4/insurance-plan.html) |
| 67 | Invoice | PayloadBuilderInvoice | setId(), addIdentifier(), setStatus(), setCancelledReason() | [HL7 FHIR](https://hl7.org/fhir/R4/invoice.html) |
| 68 | Library | PayloadBuilderLibrary | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/library.html) |
| 69 | Linkage | PayloadBuilderLinkage | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/linkage.html) |
| 70 | ListResource | PayloadBuilderListResource | setId(), addIdentifier(), setStatus(), setMode() | [HL7 FHIR](https://hl7.org/fhir/R4/list-resource.html) |
| 71 | Location | PayloadBuilderLocation | setId(), addIdentifier(), setStatus(), setOperationalStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/location.html) |
| 72 | Measure | PayloadBuilderMeasure | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/measure.html) |
| 73 | MeasureReport | PayloadBuilderMeasureReport | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/measure-report.html) |
| 74 | Media | PayloadBuilderMedia | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/media.html) |
| 75 | Medication | PayloadBuilderMedication | setId(), addIdentifier(), setCode(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/medication.html) |
| 76 | MedicationAdministration | PayloadBuilderMedicationAdministration | setId(), addIdentifier(), setStatus(), setMedicationReference() | [HL7 FHIR](https://hl7.org/fhir/R4/medication-administration.html) |
| 77 | MedicationDispense | PayloadBuilderMedicationDispense | setId(), addIdentifier(), setStatus(), setMedicationReference() | [HL7 FHIR](https://hl7.org/fhir/R4/medication-dispense.html) |
| 78 | MedicationKnowledge | PayloadBuilderMedicationKnowledge | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/medication-knowledge.html) |
| 79 | MedicationRequest | PayloadBuilderMedicationRequest | setId(), addIdentifier(), setStatus(), setIntent() | [HL7 FHIR](https://hl7.org/fhir/R4/medication-request.html) |
| 80 | MedicationStatement | PayloadBuilderMedicationStatement | setId(), addIdentifier(), setStatus(), addStatusReason() | [HL7 FHIR](https://hl7.org/fhir/R4/medication-statement.html) |
| 81 | MedicinalProduct | PayloadBuilderMedicinalProduct | setId(), addIdentifier(), setStatus(), setName() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product.html) |
| 82 | MedicinalProductAuthorization | PayloadBuilderMedicinalProductAuthorization | setId(), addIdentifier(), setStatus(), setCountry() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-authorization.html) |
| 83 | MedicinalProductContraindication | PayloadBuilderMedicinalProductContraindication | setId(), addIdentifier(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-contraindication.html) |
| 84 | MedicinalProductIndication | PayloadBuilderMedicinalProductIndication | setId(), addIdentifier(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-indication.html) |
| 85 | MedicinalProductIngredient | PayloadBuilderMedicinalProductIngredient | setId(), addIdentifier(), setStatus(), setRole() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-ingredient.html) |
| 86 | MedicinalProductInteraction | PayloadBuilderMedicinalProductInteraction | setId(), addIdentifier(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-interaction.html) |
| 87 | MedicinalProductManufactured | PayloadBuilderMedicinalProductManufactured | setId(), addIdentifier(), setStatus(), setQuantity() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-manufactured.html) |
| 88 | MedicinalProductPackaged | PayloadBuilderMedicinalProductPackaged | setId(), addIdentifier(), setStatus(), setPackageItem() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-packaged.html) |
| 89 | MedicinalProductPharmaceutical | PayloadBuilderMedicinalProductPharmaceutical | setId(), addIdentifier(), setStatus(), setRoute() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-pharmaceutical.html) |
| 90 | MedicinalProductUndesirableEffect | PayloadBuilderMedicinalProductUndesirableEffect | setId(), addIdentifier(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/medicinal-product-undesirable-effect.html) |
| 91 | MessageDefinition | PayloadBuilderMessageDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/message-definition.html) |
| 92 | MessageHeader | PayloadBuilderMessageHeader | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/message-header.html) |
| 93 | MolecularSequence | PayloadBuilderMolecularSequence | setId(), setText(), setType(), setCoordinateSystem() | [HL7 FHIR](https://hl7.org/fhir/R4/molecular-sequence.html) |
| 94 | NutritionOrder | PayloadBuilderNutritionOrder | setId(), addIdentifier(), setStatus(), setIntent() | [HL7 FHIR](https://hl7.org/fhir/R4/nutrition-order.html) |
| 95 | Observation | PayloadBuilderObservation | setId(), addIdentifier(), setStatus(), addCategory() | [HL7 FHIR](https://hl7.org/fhir/R4/observation.html) |
| 96 | ObservationDefinition | PayloadBuilderObservationDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/observation-definition.html) |
| 97 | OperationOutcome | PayloadBuilderOperationOutcome | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/operation-outcome.html) |
| 98 | Organization | PayloadBuilderOrganization | setId(), addIdentifier(), setActive(), setName() | [HL7 FHIR](https://hl7.org/fhir/R4/organization.html) |
| 99 | OrganizationAffiliation | PayloadBuilderOrganizationAffiliation | setId(), addIdentifier(), setStatus(), setOrganization() | [HL7 FHIR](https://hl7.org/fhir/R4/organization-affiliation.html) |
| 100 | Patient | PayloadBuilderPatient | setMetaProfile(), setId(), addIdentifier(), setActive() | [HL7 FHIR](https://hl7.org/fhir/R4/patient.html) |
| 101 | PaymentNotice | PayloadBuilderPaymentNotice | setId(), addIdentifier(), setStatus(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/payment-notice.html) |
| 102 | PaymentReconciliation | PayloadBuilderPaymentReconciliation | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/payment-reconciliation.html) |
| 103 | Person | PayloadBuilderPerson | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/person.html) |
| 104 | PlanDefinition | PayloadBuilderPlanDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/plan-definition.html) |
| 105 | Practitioner | PayloadBuilderPractitioner | setId(), addIdentifier(), setActive(), addName() | [HL7 FHIR](https://hl7.org/fhir/R4/practitioner.html) |
| 106 | PractitionerRole | PayloadBuilderPractitionerRole | setId(), addIdentifier(), setActive(), setPractitioner() | [HL7 FHIR](https://hl7.org/fhir/R4/practitioner-role.html) |
| 107 | Procedure | PayloadBuilderProcedure | setId(), addIdentifier(), setStatus(), setCategory() | [HL7 FHIR](https://hl7.org/fhir/R4/procedure.html) |
| 108 | Provenance | PayloadBuilderProvenance | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/provenance.html) |
| 109 | PurificationDecision | PayloadBuilderPurificationDecision | setId(), addIdentifier(), setStatus(), setInsurer() | **not in R4** |
| 110 | Questionnaire | PayloadBuilderQuestionnaire | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaire.html) |
| 111 | QuestionnaireResponse | PayloadBuilderQuestionnaireResponse | setId(), setStatus(), setQuestionnaire(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaire-response.html) |
| 112 | RelatedPerson | PayloadBuilderRelatedPerson | setId(), addIdentifier(), setActive(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/related-person.html) |
| 113 | RequestGroup | PayloadBuilderRequestGroup | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/request-group.html) |
| 114 | ResearchDefinition | PayloadBuilderResearchDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/research-definition.html) |
| 115 | ResearchElementDefinition | PayloadBuilderResearchElementDefinition | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/research-element-definition.html) |
| 116 | ResearchStudy | PayloadBuilderResearchStudy | setId(), addIdentifier(), setStatus(), setTitle() | [HL7 FHIR](https://hl7.org/fhir/R4/research-study.html) |
| 117 | ResearchSubject | PayloadBuilderResearchSubject | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/research-subject.html) |
| 118 | ResourceGuide | PayloadBuilderResourceGuide | setId(), addIdentifier(), setStatus(), setName() | **not in R4** |
| 119 | RiskAssessment | PayloadBuilderRiskAssessment | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/risk-assessment.html) |
| 120 | RiskEvidenceSynthesis | PayloadBuilderRiskEvidenceSynthesis | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/risk-evidence-synthesis.html) |
| 121 | Schedule | PayloadBuilderSchedule | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/schedule.html) |
| 122 | SearchParameter | PayloadBuilderSearchParameter | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/search-parameter.html) |
| 123 | ServiceRequest | PayloadBuilderServiceRequest | setId(), addIdentifier(), setRequisition(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/service-request.html) |
| 124 | Slot | PayloadBuilderSlot | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/slot.html) |
| 125 | Specimen | PayloadBuilderSpecimen | setId(), setStatus(), setType(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/specimen.html) |
| 126 | SpecimenDefinition | PayloadBuilderSpecimenDefinition | setId(), addIdentifier(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/specimen-definition.html) |
| 127 | Subscription | PayloadBuilderSubscription | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/subscription.html) |
| 128 | Substance | PayloadBuilderSubstance | setId(), setStatus(), setCode(), setText() | [HL7 FHIR](https://hl7.org/fhir/R4/substance.html) |
| 129 | SubstanceNucleicAcid | PayloadBuilderSubstanceNucleicAcid | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-nucleic-acid.html) |
| 130 | SubstancePolymer | PayloadBuilderSubstancePolymer | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-polymer.html) |
| 131 | SubstanceProtein | PayloadBuilderSubstanceProtein | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-protein.html) |
| 132 | SubstanceReferenceInformation | PayloadBuilderSubstanceReferenceInformation | setId(), addIdentifier(), setStatus(), setComment() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-reference-information.html) |
| 133 | SubstanceSourceMaterial | PayloadBuilderSubstanceSourceMaterial | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-source-material.html) |
| 134 | SubstanceSpecification | PayloadBuilderSubstanceSpecification | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/substance-specification.html) |
| 135 | SupplyDelivery | PayloadBuilderSupplyDelivery | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/supply-delivery.html) |
| 136 | SupplyRequest | PayloadBuilderSupplyRequest | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/supply-request.html) |
| 137 | Task | PayloadBuilderTask | setId(), addIdentifier(), setInstantiatesCanonical(), setInstantiatesUri() | [HL7 FHIR](https://hl7.org/fhir/R4/task.html) |
| 138 | TestReport | PayloadBuilderTestReport | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/test-report.html) |
| 139 | TestScript | PayloadBuilderTestScript | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/test-script.html) |
| 140 | VerificationResult | PayloadBuilderVerificationResult | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/verification-result.html) |
| 141 | VisionPrescription | PayloadBuilderVisionPrescription | setId(), addIdentifier(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/vision-prescription.html) |
<!-- GENERATED:builder-index:end -->
