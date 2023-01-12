# contains  
## Slicing  
### Élément d'identification Slicing  
  
Profile: LaboratoryResultWithMultipleIdentfiers  
Parent: Observation  
// Slice on the value of the identifier type code  
* identifier ^slicing.discriminator.type = #value  
* identifier ^slicing.discriminator.path = "type.coding.code"  
* identifier ^slicing.rules = #open  
* identifier contains  
    AccessionIdentifier 0..1 MS and  
    FillerOrderNumber 0..1 MS and  
    PlacerOrderNumber 0..1 MS  
* identifier[AccessionIdentifier].type = IDTYPE#ACSN  
* identifier[FillerOrderNumber].type = IDTYPE#FILL  
* identifier[PlacerOrderNumber].type = IDTYPE#PLAC  
  
Alias:   IDTYPE = http://terminology.hl7.org/CodeSystem/v2-0203  
  
# Flags  
## Prendre en charge les déclarations  
rofile: MyObservation
Parent: Observation
// on various paths
* subject MS
* component and extension MS
* status and focus and effective[x] MS
// In a contains rule
* extension contains RelatedConditionExtension named relatedCondition 0..1 MS
* extension[relatedCondition] and extension[relatedCondition].valueReference MS
// combined with cardinality
* category 1..1 MS

Extension: RelatedConditionExtension
Id: related-condition-extension  
Description: "Example extension for must-support declarations."  
* value[x] only Reference(Condition)   
  
##  Prendre en charge sur la ressource ou le profil  
// Require the user to implement the Person resource  
Profile: MustImplementThisResource  
Parent: Person  
* . MS  
  
// Require the user to implement this Medication Profile  
Profile: MustImplementThisProfile  
Parent: Medication  
* . MS  
* code from http://www.nlm.nih.gov/research/umls/rxnorm (required)  
  
## Prendre en charge sur la ressource référencée sélectionnée  
Profile: ObservationPerformerMustSupport  
Parent: Observation  
* insert MustSupportOnReference(performer, 0)  
* insert MustSupportOnReference(performer, 4)  
  
RuleSet: MustSupportOnReference(path, refIndex)  
* {path} ^type[0].targetProfile[{refIndex}].extension[0].url = "http://hl7.org/fhir/StructureDefinition/elementdefinition-type-must-support"  
* {path} ^type[0].targetProfile[{refIndex}].extension[0].valueBoolean = true  
    
## PS : Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Ensembles-de-regles-(Rule-Sets))
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Ensembles-de-valeurs-(Value-Sets))