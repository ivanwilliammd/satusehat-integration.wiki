# PayloadBuilder

Namespace: `Satusehat\Integration\Builder`

Builder classes for constructing FHIR resource payloads with a fluent API.

---

## Base Class: Builder

```php
abstract class Builder
{
    protected array $data = [];
    protected function set(string $key, mixed $value): void
    protected function push(string $key, mixed $value): void
    protected function merge(array $arr): void
    public function build(): array
}
```

---

## All 112 PayloadBuilder Classes

| # | Resource | Class | Key Methods | FHIR Spec |
|---|----------|-------|-------------|-----------|
| 1 | Account | PayloadBuilderAccount | setStatus(), setType(), setName(), addSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/account.html) |
| 2 | AdverseEvent | PayloadBuilderAdverseEvent | setStatus(), setEventParticipant(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/adverseevent.html) |
| 3 | AllergyIntolerance | PayloadBuilderAllergyIntolerance | setClinicalStatus(), setCode(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/allergyintolerance.html) |
| 4 | Appointment | PayloadBuilderAppointment | setStatus(), setServiceType(), addParticipant() | [HL7 FHIR](https://hl7.org/fhir/R4/appointment.html) |
| 5 | AppointmentResponse | PayloadBuilderAppointmentResponse | setAppointment(), setParticipantStatus(), setActor() | [HL7 FHIR](https://hl7.org/fhir/R4/appointmentresponse.html) |
| 6 | AuditEvent | PayloadBuilderAuditEvent | setAction(), setRecorded(), addAgent() | [HL7 FHIR](https://hl7.org/fhir/R4/auditevent.html) |
| 7 | Basic | PayloadBuilderBasic | setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/basic.html) |
| 8 | Binary | PayloadBuilderBinary | setContentType(), setSecurityContext() | [HL7 FHIR](https://hl7.org/fhir/R4/binary.html) |
| 9 | BiologicallyDerivedProduct | PayloadBuilderBiologicallyDerivedProduct | setProductCode(), setStatus(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/biologicallyderivedproduct.html) |
| 10 | BodyStructure | PayloadBuilderBodyStructure | setLocation(), setMorphology(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/bodystructure.html) |
| 11 | Bundle | PayloadBuilderBundle | setType(), addEntry(), addPatientEntry() | [HL7 FHIR](https://hl7.org/fhir/R4/bundle.html) |
| 12 | CarePlan | PayloadBuilderCarePlan | setStatus(), setIntent(), setSubject(), addActivity() | [HL7 FHIR](https://hl7.org/fhir/R4/careplan.html) |
| 13 | CareTeam | PayloadBuilderCareTeam | setStatus(), setSubject(), addParticipant() | [HL7 FHIR](https://hl7.org/fhir/R4/careteam.html) |
| 14 | ChargeItem | PayloadBuilderChargeItem | setStatus(), setCode(), setSubject(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitem.html) |
| 15 | ChargeItemDefinition | PayloadBuilderChargeItemDefinition | setUrl(), setVersion(), setName(), setStatus(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitemdefinition.html) |
| 16 | ChargeItemResponse | PayloadBuilderChargeItemResponse | setStatus(), setChargeItem(), setRequest(), setOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/chargeitemresponse.html) |
| 17 | Claim | PayloadBuilderClaim | setStatus(), setType(), setUse(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/claim.html) |
| 18 | ClaimResponse | PayloadBuilderClaimResponse | setStatus(), setRequest(), setOutcome(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/claimresponse.html) |
| 19 | ClinicalImpression | PayloadBuilderClinicalImpression | setStatus(), setCode(), setSubject(), setAssessor() | [HL7 FHIR](https://hl7.org/fhir/R4/clinicalimpression.html) |
| 20 | Communication | PayloadBuilderCommunication | setStatus(), setSent(), addRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/communication.html) |
| 21 | CommunicationRequest | PayloadBuilderCommunicationRequest | setStatus(), setIntent(), addRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/communicationrequest.html) |
| 22 | Composition | PayloadBuilderComposition | setStatus(), setType(), setSubject(), addSection() | [HL7 FHIR](https://hl7.org/fhir/R4/composition.html) |
| 23 | Condition | PayloadBuilderCondition | setClinicalStatus(), setCode(), setSubject(), setEncounter() | [HL7 FHIR](https://hl7.org/fhir/R4/condition.html) |
| 24 | Consent | PayloadBuilderConsent | setStatus(), setScope(), setPatient() | [HL7 FHIR](https://hl7.org/fhir/R4/consent.html) |
| 25 | Contract | PayloadBuilderContract | setStatus(), setSubject(), setAuthority() | [HL7 FHIR](https://hl7.org/fhir/R4/contract.html) |
| 26 | Coverage | PayloadBuilderCoverage | setStatus(), setPolicyHolder(), setSubscriber() | [HL7 FHIR](https://hl7.org/fhir/R4/coverage.html) |
| 27 | CoverageEligibilityRequest | PayloadBuilderCoverageEligibilityRequest | setStatus(), setPurpose(), setPatient(), setServicedDate() | [HL7 FHIR](https://hl7.org/fhir/R4/coverageeligibilityrequest.html) |
| 28 | CoverageEligibilityResponse | PayloadBuilderCoverageEligibilityResponse | setStatus(), setPurpose(), setPatient(), setRequest() | [HL7 FHIR](https://hl7.org/fhir/R4/coverageeligibilityresponse.html) |
| 29 | DetectedIssue | PayloadBuilderDetectedIssue | setStatus(), setCode(), setPatient(), setImplication() | [HL7 FHIR](https://hl7.org/fhir/R4/detectedissue.html) |
| 30 | Device | PayloadBuilderDevice | setDeviceName(), setType(), setStatus(), setManufacturer() | [HL7 FHIR](https://hl7.org/fhir/R4/device.html) |
| 31 | DeviceDefinition | PayloadBuilderDeviceDefinition | setDeviceName(), setManufacturer(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/devicedefinition.html) |
| 32 | DeviceRequest | PayloadBuilderDeviceRequest | setStatus(), setIntent(), setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/devicerequest.html) |
| 33 | DeviceUseStatement | PayloadBuilderDeviceUseStatement | setStatus(), setDevice(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/deviceusestatement.html) |
| 34 | DiagnosticReport | PayloadBuilderDiagnosticReport | setStatus(), setCode(), setSubject(), addResult() | [HL7 FHIR](https://hl7.org/fhir/R4/diagnosticreport.html) |
| 35 | DocumentReference | PayloadBuilderDocumentReference | setStatus(), setType(), setSubject(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/documentreference.html) |
| 36 | EffectEvidenceSynthesis | PayloadBuilderEffectEvidenceSynthesis | setName(), setStatus(), setExposure() | [HL7 FHIR](https://hl7.org/fhir/R4/effectevidencesynthesis.html) |
| 37 | Encounter | PayloadBuilderEncounter | setStatus(), setClass(), setPatient(), addDiagnosis() | [HL7 FHIR](https://hl7.org/fhir/R4/encounter.html) |
| 38 | EnrollmentRequest | PayloadBuilderEnrollmentRequest | setStatus(), setBeneficiary(), setCoverage() | [HL7 FHIR](https://hl7.org/fhir/R4/enrollmentrequest.html) |
| 39 | EpisodeOfCare | PayloadBuilderEpisodeOfCare | setStatus(), setType(), setPatient(), setManagingOrganization() | [HL7 FHIR](https://hl7.org/fhir/R4/episodeofcare.html) |
| 40 | EventDefinition | PayloadBuilderEventDefinition | setUrl(), setName(), setStatus(), setPurpose() | [HL7 FHIR](https://hl7.org/fhir/R4/eventdefinition.html) |
| 41 | Evidence | PayloadBuilderEvidence | setStatus(), setTitle(), setExposureBackground() | [HL7 FHIR](https://hl7.org/fhir/R4/evidence.html) |
| 42 | EvidenceVariable | PayloadBuilderEvidenceVariable | setName(), setStatus(), setType(), setActualType() | [HL7 FHIR](https://hl7.org/fhir/R4/evidencevariable.html) |
| 43 | ExampleScenario | PayloadBuilderExampleScenario | setName(), setStatus(), addActor(), addInstance() | [HL7 FHIR](https://hl7.org/fhir/R4/examplescenario.html) |
| 44 | FamilyMemberHistory | PayloadBuilderFamilyMemberHistory | setStatus(), setPatient(), setRelationship(), setCode() | [HL7 FHIR](https://hl7.org/fhir/R4/familymemberhistory.html) |
| 45 | Flag | PayloadBuilderFlag | setStatus(), setCode(), setSubject(), setPeriod() | [HL7 FHIR](https://hl7.org/fhir/R4/flag.html) |
| 46 | GenomicStudy | PayloadBuilderGenomicStudy | setStatus(), setType(), setSubject(), addBasedOn() | [HL7 FHIR](https://hl7.org/fhir/R4/genomicstudy.html) |
| 47 | Goal | PayloadBuilderGoal | setLifecycleStatus(), setDescription(), setSubject(), addOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/goal.html) |
| 48 | Group | PayloadBuilderGroup | setType(), setActive(), setName(), addMemberEntity() | [HL7 FHIR](https://hl7.org/fhir/R4/group.html) |
| 49 | GuidanceResponse | PayloadBuilderGuidanceResponse | setIdentifier(), setModule(), setStatus(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/guidanceresponse.html) |
| 50 | ImagingManifest | PayloadBuilderImagingManifest | setStatus(), setPatient(), setAuthor() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingmanifest.html) |
| 51 | ImagingSelection | PayloadBuilderImagingSelection | setStatus(), setSubject(), setStudy(), addInstance() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingselection.html) |
| 52 | ImagingStudy | PayloadBuilderImagingStudy | setStatus(), setModality(), setSubject(), setStarted() | [HL7 FHIR](https://hl7.org/fhir/R4/imagingstudy.html) |
| 53 | Immunization | PayloadBuilderImmunization | setStatus(), setVaccineCode(), setPatient(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/immunization.html) |
| 54 | ImmunizationEvaluation | PayloadBuilderImmunizationEvaluation | setStatus(), setPatient(), setDate(), setDoseTarget() | [HL7 FHIR](https://hl7.org/fhir/R4/immunizationevaluation.html) |
| 55 | ImmunizationRecommendation | PayloadBuilderImmunizationRecommendation | setPatient(), setDate(), addRecommendation() | [HL7 FHIR](https://hl7.org/fhir/R4/immunizationrecommendation.html) |
| 56 | Invoice | PayloadBuilderInvoice | setStatus(), setType(), setDate(), setRecipient() | [HL7 FHIR](https://hl7.org/fhir/R4/invoice.html) |
| 57 | Library | PayloadBuilderLibrary | setUrl(), setName(), setStatus(), setType() | [HL7 FHIR](https://hl7.org/fhir/R4/library.html) |
| 58 | Linkage | PayloadBuilderLinkage | setAuthor(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/linkage.html) |
| 59 | List | PayloadBuilderListResource | setStatus(), setMode(), setCode(), addEntry() | [HL7 FHIR](https://hl7.org/fhir/R4/list.html) |
| 60 | Location | PayloadBuilderLocation | setStatus(), setName(), setMode(), setManagingOrganization() | [HL7 FHIR](https://hl7.org/fhir/R4/location.html) |
| 61 | Measure | PayloadBuilderMeasure | setUrl(), setName(), setStatus(), setType(), setScoring() | [HL7 FHIR](https://hl7.org/fhir/R4/measure.html) |
| 62 | MeasureReport | PayloadBuilderMeasureReport | setStatus(), setMeasure(), setPeriod(), addGroup() | [HL7 FHIR](https://hl7.org/fhir/R4/measurereport.html) |
| 63 | Media | PayloadBuilderMedia | setStatus(), setType(), setModality(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/media.html) |
| 64 | Medication | PayloadBuilderMedication | setCode(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/medication.html) |
| 65 | MedicationAdministration | PayloadBuilderMedicationAdministration | setStatus(), setMedication(), setSubject(), setEffectiveDateTime() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationadministration.html) |
| 66 | MedicationDispense | PayloadBuilderMedicationDispense | setStatus(), setMedication(), setSubject(), setWhenPrepared() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationdispense.html) |
| 67 | MedicationRequest | PayloadBuilderMedicationRequest | setStatus(), setIntent(), setMedication(), setSubject(), setDosageInstruction() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationrequest.html) |
| 68 | MedicationStatement | PayloadBuilderMedicationStatement | setStatus(), setMedication(), setSubject(), setEffectiveDateTime() | [HL7 FHIR](https://hl7.org/fhir/R4/medicationstatement.html) |
| 69 | MessageDefinition | PayloadBuilderMessageDefinition | setUrl(), setName(), setStatus(), setEventCoding() | [HL7 FHIR](https://hl7.org/fhir/R4/messagedefinition.html) |
| 70 | MessageHeader | PayloadBuilderMessageHeader | setEventCoding(), addDestination(), setSender() | [HL7 FHIR](https://hl7.org/fhir/R4/messageheader.html) |
| 71 | MolecularSequence | PayloadBuilderMolecularSequence | setType(), setSubject(), setCoordinate() | [HL7 FHIR](https://hl7.org/fhir/R4/molecularsequence.html) |
| 72 | NutritionOrder | PayloadBuilderNutritionOrder | setStatus(), setIntent(), setPatient(), setOrderer() | [HL7 FHIR](https://hl7.org/fhir/R4/nutritionorder.html) |
| 73 | Observation | PayloadBuilderObservation | setStatus(), setCode(), setSubject(), setValue(), addComponent() | [HL7 FHIR](https://hl7.org/fhir/R4/observation.html) |
| 74 | OperationOutcome | PayloadBuilderOperationOutcome | addIssue() | [HL7 FHIR](https://hl7.org/fhir/R4/operationoutcome.html) |
| 75 | Organization | PayloadBuilderOrganization | setName(), setType(), addAddress(), addTelecom() | [HL7 FHIR](https://hl7.org/fhir/R4/organization.html) |
| 76 | Patient | PayloadBuilderPatient | setNik(), setName(), setGender(), setBirthDate(), addAddress() | [HL7 FHIR](https://hl7.org/fhir/R4/patient.html) |
| 77 | PaymentNotice | PayloadBuilderPaymentNotice | setStatus(), setRequest(), setResponse(), setCreated() | [HL7 FHIR](https://hl7.org/fhir/R4/paymentnotice.html) |
| 78 | PaymentReconciliation | PayloadBuilderPaymentReconciliation | setStatus(), setCreated(), setPeriod(), setRequestor() | [HL7 FHIR](https://hl7.org/fhir/R4/paymentreconciliation.html) |
| 79 | Person | PayloadBuilderPerson | setName(), addIdentifier(), setBirthDate() | [HL7 FHIR](https://hl7.org/fhir/R4/person.html) |
| 80 | PlanDefinition | PayloadBuilderPlanDefinition | setUrl(), setName(), setStatus(), addAction() | [HL7 FHIR](https://hl7.org/fhir/R4/plandefinition.html) |
| 81 | Practitioner | PayloadBuilderPractitioner | setIdentifier(), setActive(), addName() | [HL7 FHIR](https://hl7.org/fhir/R4/practitioner.html) |
| 82 | PractitionerRole | PayloadBuilderPractitionerRole | setPractitioner(), setOrganization(), setStatus(), addSpecialty() | [HL7 FHIR](https://hl7.org/fhir/R4/practitionerrole.html) |
| 83 | Procedure | PayloadBuilderProcedure | setStatus(), setCode(), setSubject(), setEncounter(), setPerformed() | [HL7 FHIR](https://hl7.org/fhir/R4/procedure.html) |
| 84 | Provenance | PayloadBuilderProvenance | setActivity(), addAgent(), addEntity() | [HL7 FHIR](https://hl7.org/fhir/R4/provenance.html) |
| 85 | Questionnaire | PayloadBuilderQuestionnaire | setUrl(), setName(), setStatus(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaire.html) |
| 86 | QuestionnaireResponse | PayloadBuilderQuestionnaireResponse | setStatus(), setQuestionnaire(), setSubject(), addItem() | [HL7 FHIR](https://hl7.org/fhir/R4/questionnaireresponse.html) |
| 87 | RelatedPerson | PayloadBuilderRelatedPerson | setPatient(), setName(), setRelationship() | [HL7 FHIR](https://hl7.org/fhir/R4/relatedperson.html) |
| 88 | RequestGroup | PayloadBuilderRequestGroup | setStatus(), setIntent(), setSubject(), addAction() | [HL7 FHIR](https://hl7.org/fhir/R4/requestgroup.html) |
| 89 | ResearchDefinition | PayloadBuilderResearchDefinition | setName(), setStatus(), setExposure() | [HL7 FHIR](https://hl7.org/fhir/R4/researchdefinition.html) |
| 90 | ResearchElementDefinition | PayloadBuilderResearchElementDefinition | setName(), setType(), setStatus() | [HL7 FHIR](https://hl7.org/fhir/R4/researchelementdefinition.html) |
| 91 | ResearchSubject | PayloadBuilderResearchSubject | setStatus(), setStudy(), setIndividual() | [HL7 FHIR](https://hl7.org/fhir/R4/researchsubject.html) |
| 92 | RiskAssessment | PayloadBuilderRiskAssessment | setStatus(), setSubject(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/riskassessment.html) |
| 93 | RiskEvidenceSynthesis | PayloadBuilderRiskEvidenceSynthesis | setName(), setStatus(), setRiskOutcome() | [HL7 FHIR](https://hl7.org/fhir/R4/riskevidencesynthesis.html) |
| 94 | Schedule | PayloadBuilderSchedule | setActive(), setServiceCategory(), addActor() | [HL7 FHIR](https://hl7.org/fhir/R4/schedule.html) |
| 95 | SearchParameter | PayloadBuilderSearchParameter | setUrl(), setName(), setStatus(), setType(), setExpression() | [HL7 FHIR](https://hl7.org/fhir/R4/searchparameter.html) |
| 96 | ServiceRequest | PayloadBuilderServiceRequest | setStatus(), setIntent(), setCode(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/servicerequest.html) |
| 97 | Slot | PayloadBuilderSlot | setSchedule(), setStatus(), setStart(), setEnd() | [HL7 FHIR](https://hl7.org/fhir/R4/slot.html) |
| 98 | Specimen | PayloadBuilderSpecimen | setAccessionIdentifier(), setType(), setSubject() | [HL7 FHIR](https://hl7.org/fhir/R4/specimen.html) |
| 99 | Substance | PayloadBuilderSubstance | setStatus(), addCategory(), setCode(), setDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/substance.html) |
| 100 | SubstanceNucleicAcid | PayloadBuilderSubstanceNucleicAcid | setSequenceType(), addNucleotideFlour() | [HL7 FHIR](https://hl7.org/fhir/R4/substancenucleicacid.html) |
| 101 | SubstancePolymer | PayloadBuilderSubstancePolymer | setClass(), addMonomerSet() | [HL7 FHIR](https://hl7.org/fhir/R4/substancepolymer.html) |
| 102 | SubstanceProtein | PayloadBuilderSubstanceProtein | setSequenceType(), setFirstDisulfideBridge() | [HL7 FHIR](https://hl7.org/fhir/R4/substanceprotein.html) |
| 103 | SubstanceSourceMaterial | PayloadBuilderSubstanceSourceMaterial | setType(), setFamily(), setPartDescription() | [HL7 FHIR](https://hl7.org/fhir/R4/substancesourcematerial.html) |
| 104 | SubstanceSpecification | PayloadBuilderSubstanceSpecification | setName(), setType(), setMoiety() | [HL7 FHIR](https://hl7.org/fhir/R4/substancespecification.html) |
| 105 | Subscription | PayloadBuilderSubscription | setStatus(), setType(), setChannel() | [HL7 FHIR](https://hl7.org/fhir/R4/subscription.html) |
| 106 | SupplyDelivery | PayloadBuilderSupplyDelivery | setStatus(), setType(), setPatient(), setOccurrence() | [HL7 FHIR](https://hl7.org/fhir/R4/supplydelivery.html) |
| 107 | SupplyRequest | PayloadBuilderSupplyRequest | setStatus(), setItem(), setQuantity(), setRequester() | [HL7 FHIR](https://hl7.org/fhir/R4/supplyrequest.html) |
| 108 | Task | PayloadBuilderTask | setStatus(), setIntent(), setPriority(), setOwner() | [HL7 FHIR](https://hl7.org/fhir/R4/task.html) |
| 109 | TestReport | PayloadBuilderTestReport | setStatus(), setTestScript(), setResult() | [HL7 FHIR](https://hl7.org/fhir/R4/testreport.html) |
| 110 | TestScript | PayloadBuilderTestScript | setUrl(), setName(), setStatus(), addMetadata() | [HL7 FHIR](https://hl7.org/fhir/R4/testscript.html) |
| 111 | VerificationResult | PayloadBuilderVerificationResult | setStatus(), addAttestation() | [HL7 FHIR](https://hl7.org/fhir/R4/verificationresult.html) |
| 112 | VisionPrescription | PayloadBuilderVisionPrescription | setStatus(), setCreated(), setPatient(), addLensSpecification() | [HL7 FHIR](https://hl7.org/fhir/R4/visionprescription.html) |
