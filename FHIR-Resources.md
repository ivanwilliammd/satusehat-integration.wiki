# FHIR Resources

Semua resource FHIR R4 yang dibangun paket ini. **Angka otoritatif: 141 kelas PayloadBuilder
(139 FHIR R4 + 2 NON-FHIR khusus SATUSEHAT)** — daftar per kelas di [PayloadBuilder](PayloadBuilder),
dibangkitkan dari `src/Builder/` oleh `docs/scripts/build-wiki-builder-index.php`.

Dua kelompok di bawah (50 + 62 = 112) adalah himpunan yang dikurasi untuk keperluan SATUSEHAT.
Selisihnya terhadap 141 (yaitu 29 kelas) dapat dibaca langsung dengan membandingkan dua kelompok ini
terhadap indeks di [PayloadBuilder](PayloadBuilder) — selisih itu nyata (mis. `CatalogEntry`,
`InsurancePlan`, `MedicinalProduct*`, `SpecimenDefinition`, `ObservationDefinition`, `ResearchStudy`,
`CapabilityStatement`), dan tidak lagi perlu ditebak karena indeksnya dibangkitkan dari kode.

---

## SATUSEHAT Core (50)
Patient, Practitioner, Organization, Location, Endpoint, AllergyIntolerance, CarePlan, ChargeItem, ChargeItemDefinition, ChargeItemResponse, Claim, ClaimResponse, ClinicalImpression, Composition, Condition, Coverage, CoverageEligibilityRequest, CoverageEligibilityResponse, Device, DiagnosticReport, DocumentReference, Encounter, EpisodeOfCare, FamilyMemberHistory, GenomicStudy, Goal, Group, ImagingStudy, Immunization, Invoice, Medication, MedicationAdministration, MedicationDispense, MedicationRequest, MedicationStatement, MolecularSequence, NutritionOrder, Observation, Patient, PaymentNotice, PaymentReconciliation, Practitioner, PractitionerRole, Procedure, QuestionnaireResponse, RelatedPerson, RiskAssessment, ServiceRequest, Specimen, Substance, Task

## Additional FHIR R4 (62)
AdverseEvent, Appointment, AppointmentResponse, AuditEvent, Basic, Binary, BiologicallyDerivedProduct, BodyStructure, CareTeam, Communication, CommunicationRequest, Consent, Contract, DetectedIssue, DeviceDefinition, DeviceRequest, DeviceUseStatement, EffectEvidenceSynthesis, EnrollmentRequest, EventDefinition, Evidence, EvidenceVariable, ExampleScenario, Flag, GuidanceResponse, ImagingManifest, ImagingSelection, ImmunizationEvaluation, ImmunizationRecommendation, Library, Linkage, List, Measure, MeasureReport, Media, MessageDefinition, MessageHeader, OperationOutcome, Person, PlanDefinition, Provenance, Questionnaire, RequestGroup, ResearchDefinition, ResearchElementDefinition, ResearchSubject, RiskEvidenceSynthesis, Schedule, SearchParameter, Slot, Subscription, SubstanceNucleicAcid, SubstancePolymer, SubstanceProtein, SubstanceSourceMaterial, SubstanceSpecification, SupplyDelivery, SupplyRequest, TestReport, TestScript, VerificationResult, VisionPrescription
