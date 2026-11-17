# Features

**Bahasa / Language:** [English](#english) · [Bahasa Indonesia](#bahasa-indonesia)

---

## English

What the PHP package contains, measured from `src/`.

| component | count | location |
|---|---|---|
| PayloadBuilders | 141 (134 R4 + 7 non-R4 names) | `src/Builder/` |
| Parsers | 142 | `src/Parser/` |
| Data type classes | 33 | `src/DataType/` |
| Terminology classes | 24 | `src/Terminology/` |
| Queue classes | 8 | `src/Queue/` |
| R5 namespace | 142 builders + 34 datatypes | `src/R5/` |
| Facade classes | 50 | `src/FHIR/` |
| Tests | 1,933 (4,672 assertions) | `tests/` |

### Resources by area

Only resources that actually have a builder are listed. The authoritative per-class list is on the
[PayloadBuilder](PayloadBuilder) page, generated from `src/Builder/`.

| area | resources |
|---|---|
| Patient administration | `Patient`, `Practitioner`, `PractitionerRole`, `Organization`, `Location`, `RelatedPerson`, `Group`, `Person` |
| Encounters and care | `Encounter`, `EpisodeOfCare`, `CarePlan`, `CareTeam`, `ClinicalImpression` |
| Clinical | `Observation`, `Condition`, `Procedure`, `DiagnosticReport`, `FamilyMemberHistory`, `RiskAssessment`, `AllergyIntolerance`, `AdverseEvent` |
| Medication | `Medication`, `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense` |
| Immunization | `Immunization`, `ImmunizationEvaluation`, `ImmunizationRecommendation` |
| Diagnostics | `Specimen`, `ImagingStudy`, `MolecularSequence`, `Media`, `ImagingManifest`, `ImagingSelection` |
| Documents | `Composition`, `DocumentReference`, `ListResource` |
| Workflow | `Task`, `ServiceRequest`, `RequestGroup`, `Appointment`, `AppointmentResponse`, `Schedule`, `Slot` |
| Financial | `Account`, `Coverage`, `CoverageEligibilityRequest`, `CoverageEligibilityResponse`, `Claim`, `ClaimResponse`, `Invoice`, `ChargeItem`, `ChargeItemDefinition`, `PaymentNotice`, `PaymentReconciliation` |
| Audit and security | `AuditEvent`, `Consent`, `Provenance`, `VerificationResult` |
| Definitions | `Library`, `PlanDefinition`, `ActivityDefinition`, `Questionnaire`, `Measure`, `MeasureReport`, `SearchParameter` |
| Research | `ResearchSubject`, `ResearchDefinition`, `ResearchElementDefinition`, `Evidence`, `EvidenceVariable`, `EffectEvidenceSynthesis`, `RiskEvidenceSynthesis`, `ExampleScenario`, `GenomicStudy` |
| Substances | `Substance`, `SubstanceSpecification`, `SubstanceNucleicAcid`, `SubstanceProtein`, `SubstancePolymer`, `SubstanceSourceMaterial` |

`CodeSystem`, `ConceptMap`, `NamingSystem`, and `ValueSet` have **no builder**. They are terminology
artefacts an IG publishes, not resources a hospital submits; the package ships their content as data
(`data/`) instead.

### Data types

33 classes in `src/DataType/`: `Identifier`, `HumanName`, `Address`, `ContactPoint`, `Coding`,
`CodeableConcept`, `Reference`, `Period`, `Quantity` (+ `SimpleQuantity`, `Age`, `Distance`, `Duration`,
`Count`), `Range`, `Ratio`, `Annotation`, `Narrative`, `Attachment`, `Extension`, `Money`, `Signature`,
`Timing`, `Expression`, `DataRequirement`, `TriggerDefinition`, and the remaining primitives.

### Terminology

24 classes under `src/Terminology/`: LOINC, ICD-10, ICD-9-CM, KFA, KPTL (base, modifier, room, mapping),
CVX, UCUM, SNOMED CT, Kemkes clinical terminology, region codes, occupation, family relationship, a
resolver, `TerminologyClient`, plus `SatusehatRules` and `SatusehatNonStandard` for the SATUSEHAT rule set
and its non-standard identifiers and extensions.

### Conformance

`Conformance\R4ElementGuard` checks top-level elements against `data/r4_elements.json`, generated from the
official HL7 `profiles-resources.json` (148 resources). Opt-in through `SATUSEHAT_STRICT_R4=1`.

### Durable queue

Eight classes under `src/Queue/`: a SQLite-backed queue, a worker, a result object, and the interface the
worker consumes. Retries are classified rather than blind.

### R5 layer

`src/R5/` holds 142 builders and 34 datatypes, each a subclass of its canonical class. Using R5 means
changing one `use` line; no R5-specific difference is coded yet, and [Status-Parity](Status-Parity) states
that as a measured zero.

---

## Bahasa Indonesia

Isi paket PHP, diukur dari `src/`.

| komponen | jumlah | lokasi |
|---|---|---|
| PayloadBuilder | 141 (134 R4 + 7 nama non-R4) | `src/Builder/` |
| Parser | 142 | `src/Parser/` |
| Kelas tipe data | 33 | `src/DataType/` |
| Kelas terminologi | 24 | `src/Terminology/` |
| Kelas antrean | 8 | `src/Queue/` |
| Namespace R5 | 142 builder + 34 datatype | `src/R5/` |
| Kelas fasad | 50 | `src/FHIR/` |
| Uji | 1.933 (4.672 asersi) | `tests/` |

### Resource per bidang

Hanya resource yang benar-benar punya builder yang dicantumkan. Daftar otoritatif per kelas ada di
halaman [PayloadBuilder](PayloadBuilder), dibangkitkan dari `src/Builder/`.

| bidang | resource |
|---|---|
| Administrasi pasien | `Patient`, `Practitioner`, `PractitionerRole`, `Organization`, `Location`, `RelatedPerson`, `Group`, `Person` |
| Kunjungan dan asuhan | `Encounter`, `EpisodeOfCare`, `CarePlan`, `CareTeam`, `ClinicalImpression` |
| Klinis | `Observation`, `Condition`, `Procedure`, `DiagnosticReport`, `FamilyMemberHistory`, `RiskAssessment`, `AllergyIntolerance`, `AdverseEvent` |
| Obat | `Medication`, `MedicationRequest`, `MedicationStatement`, `MedicationAdministration`, `MedicationDispense` |
| Imunisasi | `Immunization`, `ImmunizationEvaluation`, `ImmunizationRecommendation` |
| Diagnostik | `Specimen`, `ImagingStudy`, `MolecularSequence`, `Media`, `ImagingManifest`, `ImagingSelection` |
| Dokumen | `Composition`, `DocumentReference`, `ListResource` |
| Alur kerja | `Task`, `ServiceRequest`, `RequestGroup`, `Appointment`, `AppointmentResponse`, `Schedule`, `Slot` |
| Keuangan | `Account`, `Coverage`, `CoverageEligibilityRequest`, `CoverageEligibilityResponse`, `Claim`, `ClaimResponse`, `Invoice`, `ChargeItem`, `ChargeItemDefinition`, `PaymentNotice`, `PaymentReconciliation` |
| Audit dan keamanan | `AuditEvent`, `Consent`, `Provenance`, `VerificationResult` |
| Definisi | `Library`, `PlanDefinition`, `ActivityDefinition`, `Questionnaire`, `Measure`, `MeasureReport`, `SearchParameter` |
| Riset | `ResearchSubject`, `ResearchDefinition`, `ResearchElementDefinition`, `Evidence`, `EvidenceVariable`, `EffectEvidenceSynthesis`, `RiskEvidenceSynthesis`, `ExampleScenario`, `GenomicStudy` |
| Zat | `Substance`, `SubstanceSpecification`, `SubstanceNucleicAcid`, `SubstanceProtein`, `SubstancePolymer`, `SubstanceSourceMaterial` |

`CodeSystem`, `ConceptMap`, `NamingSystem`, dan `ValueSet` **tidak punya builder**. Keempatnya artefak
terminologi yang diterbitkan IG, bukan resource yang dikirim rumah sakit; isinya dikirim paket ini sebagai
data (`data/`).

### Tipe data

33 kelas di `src/DataType/`: `Identifier`, `HumanName`, `Address`, `ContactPoint`, `Coding`,
`CodeableConcept`, `Reference`, `Period`, `Quantity` (+ `SimpleQuantity`, `Age`, `Distance`, `Duration`,
`Count`), `Range`, `Ratio`, `Annotation`, `Narrative`, `Attachment`, `Extension`, `Money`, `Signature`,
`Timing`, `Expression`, `DataRequirement`, `TriggerDefinition`, dan primitif lainnya.

### Terminologi

24 kelas di `src/Terminology/`: LOINC, ICD-10, ICD-9-CM, KFA, KPTL (base, modifier, kamar, pemetaan),
CVX, UCUM, SNOMED CT, terminologi klinis Kemkes, kode wilayah, okupasi, hubungan keluarga, resolver,
`TerminologyClient`, serta `SatusehatRules` dan `SatusehatNonStandard` untuk kumpulan aturan SATUSEHAT dan
identifier/extension non-standarnya.

### Konformansi

`Conformance\R4ElementGuard` memeriksa elemen tingkat atas terhadap `data/r4_elements.json` yang dihasilkan
dari `profiles-resources.json` HL7 resmi (148 resource). Opt-in lewat `SATUSEHAT_STRICT_R4=1`.

### Antrean tahan mati

Delapan kelas di `src/Queue/`: antrean berbasis SQLite, worker, objek hasil, dan antarmuka yang dikonsumsi
worker. Percobaan ulang digolongkan, bukan buta.

### Lapisan R5

`src/R5/` berisi 142 builder dan 34 datatype, masing-masing turunan kelas kanonnya. Memakai R5 berarti
mengganti satu baris `use`; belum ada perbedaan khusus R5 yang dikodekan, dan [Status-Parity](Status-Parity)
menyatakannya sebagai angka nol yang terukur.
