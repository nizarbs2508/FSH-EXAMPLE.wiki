# Paramétrage  
## CapabilityStatement Rules  
  
Alias: $exp = http://hl7.org/fhir/StructureDefinition/capabilitystatement-expectation  
  
RuleSet: SupportResource (resource, expectation)  
\* rest.resource[+].type = #{resource}  
\* rest.resource[=].extension[0].url = $exp  
\* rest.resource[=].extension[0].valueCode = {expectation}  
  
RuleSet: SupportProfile (profile, expectation)  
// This rule set must follow a SupportResource rule set, and applies to that resource.  
\* rest.resource[=].supportedProfile[+] = "{profile}"  
\* rest.resource[=].supportedProfile[=].extension[0].url = $exp  
\* rest.resource[=].supportedProfile[=].extension[0].valueCode = {expectation}  
  
RuleSet: SupportInteraction (interaction, expectation)  
// This rule set must follow a SupportResource rule set, and applies to that resource.  
\* rest.resource[=].interaction[+].code = {interaction}  
\* rest.resource[=].interaction[=].extension[0].url = $exp  
\* rest.resource[=].interaction[=].extension[0].valueCode = {expectation}  
  
RuleSet: SupportSearchParam (name, canonical, type, expectation)  
// This rule set must follow a SupportResource rule set, and applies to that resource.  
\* rest.resource[=].searchParam[+].name = "{name}"  
\* rest.resource[=].searchParam[=].definition = "{canonical}"  
\* rest.resource[=].searchParam[=].type = {type}  
\* rest.resource[=].searchParam[=].extension[0].url = $exp  
\* rest.resource[=].searchParam[=].extension[0].valueCode = {expectation}  
  
Instance: ExampleCapabilityStatement  
InstanceOf: CapabilityStatement  
Title: "Create a Capability Statement using RuleSets"  
Usage: #definition  
\* name = "Example Capability Statement"  
\* rest.mode = #server  
\* status = #draft  
\* date = "2020-05-07"  
\* kind = #requirements  
\* fhirVersion = #4.0.1  
\* format = #json  
  
// Measure requirements  
\* insert SupportResource(Measure, #SHALL)  
\* insert SupportProfile(http://hl7.org/fhir/StructureDefinition/shareablemeasure, #SHALL)  
\* insert SupportInteraction(#read, #SHALL)  
\* insert SupportInteraction(#search-type, #SHALL)  
\* insert SupportSearchParam(_id, http://hl7.org/fhir/SearchParameter/Resource-id, #token, #SHALL)  
\* insert SupportSearchParam(_lastUpdated, http://hl7.org/fhir/SearchParameter/Resource-lastUpdated, #date, #SHALL)  
\* insert SupportSearchParam(name, http://hl7.org/fhir/SearchParameter/Location-name, #string, #SHALL)  
  
// MeasureReport requirements  
\* insert SupportResource(MeasureReport, #SHALL)  
\* insert SupportInteraction(#read, #SHALL)  
\* insert SupportInteraction(#search-type, #SHALL)  
\* insert SupportSearchParam(_id, http://hl7.org/fhir/SearchParameter/Resource-id, #token, #SHALL)  
\* insert SupportSearchParam(_lastUpdated, http://hl7.org/fhir/SearchParameter/Resource-lastUpdated, #date, #SHALL)  
\* insert SupportSearchParam(date, http://hl7.org/fhir/SearchParameter/MeasureReport-date, #date, #SHALL)  
\* insert SupportSearchParam(subject, http://hl7.org/fhir/SearchParameter/MeasureReport-subject, #reference, #SHALL)  
\* insert SupportSearchParam(code, http://hl7.org/fhir/us/saner/SearchParameter/SearchParameter-code, #token, #SHOULD)  
  
## Création d'un composant Observation  
  
RuleSet: CreateComponent(sliceName, min, max, code, short, definition)  
\* component contains {sliceName} {min}..{max} MS  
\* component[{sliceName}].code = {code}  
\* component[{sliceName}] ^short = {short}  
\* component[{sliceName}] ^definition = {definition}  
  
Alias:   LNC = http://loinc.org  
  
Profile: TumorSize  
Parent:  Observation  
Id:      tumor-size  
Title:   "Tumor Size"  
Description:  "Records the dimensions of a tumor"  
\* insert ObservationComponentSlicingRules  
// Require 1 dimension; up to two additional dimensions are optional  
\* insert CreateComponent(maxDimension, 1, 1, LNC#33728-7, "Maximum dimension of tumor", "The longest tumor dimension")   
\* insert CreateComponent(otherDimension, 0, 2, LNC#33729-5, "Other tumor dimension", "Additional tumor dimensions should be ordered from largest to smallest")  
  
// Slice the component element on the component.code element  
RuleSet: ObservationComponentSlicingRules  
\* component ^slicing.discriminator.type = #pattern  
\* component ^slicing.discriminator.path = "code"  
\* component ^slicing.rules = #open  
\* component ^slicing.description = "Slice based on the component.code pattern"   
  
## Définir le contexte d'extension    
// The path is either the name of a resource or path to an element (see examples below)  
RuleSet: ExtensionContext(path)  
\* ^context[+].type = #element  
\* ^context[=].expression = "{path}"  
  
// The extension can be applied to MedicationRequests, MedicationAdministrations, and Procedures  
Extension: TreatmentIntent  
Id:        treatment-intent  
Title:    "Treatment Intent"  
Description: "The purpose of a medication or procedure."  
\* insert ExtensionContext(MedicationRequest)  
\* insert ExtensionContext(MedicationAdministration)  
\* insert ExtensionContext(Procedure)  
\* value[x] only CodeableConcept  
\* value[x] from TreatmentIntentVS (required)  
  
// The extension can be applied to bodySite element within Specimens, Procedures, Conditions, and Observations  
Extension: BodySiteLocationQualifier  
Id:        body-site-location-qualifier  
Title:     "Body Site Location Qualifier"  
Description: "Qualifier to refine an body location. These include qualifiers for laterality, relative location, directionality, number, and plane."  
\* insert ExtensionContext(Specimen.collection.bodySite)  
\* insert ExtensionContext(Procedure.bodySite)  
\* insert ExtensionContext(Condition.bodySite)  
\* insert ExtensionContext(Observation.bodySite)  
\* value[x] only CodeableConcept  
\* value[x] from http://hl7.org/fhir/ValueSet/bodystructure-relative-location (preferred)  
  
// Extra stuff used in example    
ValueSet: TreatmentIntentVS  
Id:       treatment-intent-vs  
Title:    "Treatment Intent Value Set"  
Description: "The purpose of a treatment."  
\* ^copyright = "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development   Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement"  
\* SCT#373808002 "Curative - procedure intent"  
\* SCT#363676003 "Palliative - procedure intent"  
\* SCT#399707004 "Supportive - procedure intent"  
  
Alias: SCT = http://snomed.info/sct  
  
## Short and Definition  
// The strings defined for short and definition should not be quoted, and any comma must be escaped with a backslash.  
RuleSet: ShortAndDefinition(path, short, definition)  
\* {path} ^short = "{short}"  
\* {path} ^definition = "{definition}"  
  
RuleSet: NotUsed(path)  
\* {path} ^short = "Not used in this profile"  
\* {path} ^definition = "Not used in this profile"  
  
  
Profile:    CancerGeneticVariant  
Parent:     Observation  
Id:         cancer-genetic-variant  
Title:      "Cancer Genetic Variant"  
Description: "Records an alteration in the most common DNA nucleotide sequence."  
\* insert NotUsed(bodySite)  
\* insert NotUsed(referenceRange)  
\* insert NotUsed(hasMember)  
\* insert ShortAndDefinition(value[x], Whether the variant is present, The overall result of the genetic test; specifically\, whether a variant is present\, absent\, no call\, or indeterminant.)  
  
## Utilisation de l'indexation logicielle  
// @Name: Using Soft Indexing  
// @Description: Parameterized rule set using soft indexing  
RuleSet: Name(first, last)  
\* name[+].given = "{first}"  
\* name[=].family = "{last}"  
  
Instance: MrSmith  
InstanceOf: Patient  
// some rules  
\* insert Name(Robert, Smith)  
\* insert Name(Rob, Smith)  
\* insert Name(Bob, Smythe)  
  
# Simple  
## Règles de radiothérapie partagées  
// Rules applied to all types of radiotherapy procedures  
RuleSet: RadiotherapyProcedureCommonRules  
\* category 1..  
\* category = http://snomed.info/sct#108290001 // "Radiation oncology AND/OR radiotherapy (procedure)"  
\* performed[x] only Period  
\* category and status and subject and performed[x] MS  
  
// Note that this could also be achieved by defining an abstract parent profile, e.g., RadiotherapyProcedure, and then using that as a parent. There are pros and cons to each approach. Using the common rule set approach, the Differential View is easier to understand what changes have been made to a base resource, and obviously, one less profile. Also, multiple rule sets can be applied (whereas you can only have one parent profile). On the other hand, having a parent profile can make it easier for others to extend your IG.  
  
Profile: ExternalBeamRadiotherapyProcedure  
Parent: Procedure  
Id: external-beam-radiotherapy-procedure  
Description: "Procedures involving external radiation sources"  
\* insert RadiotherapyProcedureCommonRules  
  
Profile: BrachytherapyProcedure  
Parent: Procedure  
Id: brachytherapy-procedure  
Description: "Procedures involving implanted radiation sources or sources in body cavities"  
\* insert RadiotherapyProcedureCommonRules  
  
# Slicing  
## Regrouper le Slice sur le profil  
// Slice on profile when it is not possible to distinguish the resources in the sliced array by the value of a element, and cannot be distinguished by the resource type.  
RuleSet: BundleSliceOnProfile  
\* entry ^slicing.discriminator.type = #profile  
\* entry ^slicing.discriminator.path = "resource"  
\* entry ^slicing.rules = #open  
\* entry ^slicing.description = "Slicing based on the profile conformance of the sliced element"  
  
## Catégorie Slice  
RuleSet: CategorySlicingRules  
\* category ^slicing.discriminator.type = #pattern  
\* category ^slicing.discriminator.path = "$this"  
\* category ^slicing.rules = #open  
\* category ^slicing.description = "Slicing requires the given value but allows additional categories"  
  
Profile: KarnofskyPerformanceStatus  
Parent:  Observation  
Id:      karnofsky-performance-status  
Title:   "Karnofsky Performance Status"  
Description: "The Karnofsky Performance Status (KPS) is a tool used to measure a patient's functional status. The KPS score ranges from 0 to 100 in intervals of 10."  
// use the rule set defined above  
\* insert CategorySlicingRules  
// The category "survey" is required to conform to this profile  
\* category = http://terminology.hl7.org/CodeSystem/observation-category#survey  
\* code = LNC#89243-0 //"Karnofsky Performance Status score"  
\* value[x] only integer  
  
## Observation Component Slicing  
// Slice the component element on the component.code element  
RuleSet: ObservationComponentSlicingRules  
\* component ^slicing.discriminator.type = #pattern  
\* component ^slicing.discriminator.path = "code"  
\* component ^slicing.rules = #open  
\* component ^slicing.description = "Slice based on the component.code pattern"  
      
// Put the slicing rules rules into action  
Profile: TumorSize  
Parent:  Observation  
Id:      tumor-size  
Title:   "Tumor Size"  
Description:  "Records the dimensions of a tumor"  
\* insert ObservationComponentSlicingRules  
// Require 1 dimension; up to two additional dimensions are optional  
\* component contains maxDimension 1..1 MS and otherDimension 0..2 MS  
\* component[maxDimension].code = LNC#33728-7  
\* component[maxDimension] ^short = "Maximum dimension of tumor"  
\* component[maxDimension] ^definition = "The longest tumor dimension"  
\* component[otherDimension].code = LNC#33729-5  
\* component[otherDimension] ^short = "Other tumor dimension"  
\* component[otherDimension] ^definition = "Additional tumor dimensions should be ordered from largest to smallest"  
  
Alias:   LNC = http://loinc.org  
  
## Observation hasMember Slice on Code  
// Slice the hasMember element on the code element of the referenced resource. Use this pattern if the resources referenced by the hasMember array can be discriminated based on a single element's value, in this case Observation.code.  
RuleSet: ObservationHasMemberSliceOnCode  
\* hasMember ^slicing.discriminator.type = #pattern     
\* hasMember ^slicing.discriminator.path = "$this.resolve().code"  
\* hasMember ^slicing.rules = #open  
\* hasMember ^slicing.description = "Slice based on referenced resource's code attribute."  
  
Profile: StageGroup  
Id:      stage-group  
Parent:  Observation  
Title:   "Stage Group"  
Description: "The cancer stage group with related separate Observations representing the T Stage, N Stage, and M Stage."
\* insert ObservationHasMemberSliceOnCode  
\* hasMember only Reference(Observation)   
// Optionally specific profiles could be specified, or we could set ^slicing.rules = #closed. As written, other Observations are allowed.
\* hasMember contains  
    TumorStage 0..1 MS and  
    NodesStage 0..1 MS and  
    MetastasesStage 0..1 MS  
  
// Each of the T, N, and M stages must have a different code since they are all Observations and that is how they will be distinguished in an instance. In brief:  
Profile: TumorStage  
Parent: Observation  
\* code = LNC#21905-5 // Primary tumor.clinical [Class] Cancer  
  
Profile: NodesStage  
Parent: Observation  
\* code = LNC#21906-3 // Regional lymph nodes.clinical [Class] Cancer  
  
Profile: MetastasesStage  
Parent: Observation  
\* code = LNC#21907-1 // Distant metastases.clinical [Class] Cancer  
  
Alias:   LNC = http://loinc.org  
   
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Profils)
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Regles-(Rules))