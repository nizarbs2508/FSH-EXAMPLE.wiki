## Extensions complexes  
  
Extension: RadiationDoseDelivered  
Id:        radiation-dose-delivered  
Title:     "Radiotherapy Dose Delivered"  
Description: "Dose delivered to a body structure divided into a number of fractional doses. This extension is used on Procedure resource."  
* insert ExtensionContext(Procedure)  
* extension contains  
    bodyStructure 1..1 MS and  
    totalDoseDelivered 0..1 MS and  
    fractionsDelivered 0..1 MS  
* extension[bodyStructure].value[x] only Reference(BodyStructure)  
* extension[totalDoseDelivered].value[x] only Quantity  
* extension[totalDoseDelivered].valueQuantity = UCUM#cGy  
* extension[fractionsDelivered].value[x] only unsignedInt 
    
// Definitions of in-line extensions  
* insert DocumentExtension (  
    bodyStructure,  
    "Volume in the body where radiation was delivered",  
    "A BodyStructure resource representing the body structure treated\, for example\, Chest Wall Lymph Nodes.")  
  
* insert DocumentExtension (  
    totalDoseDelivered,    
    "Total Radiation Dose Delivered",  
    "The total amount of radiation delivered to this volume within the scope of this dose delivery.")  
  
* insert DocumentExtension (  
    fractionsDelivered,  
    "Number of Fractions Delivered",  
    "The number of fractions delivered to this volume.")  

// This rule set limits the application of an extension to the given path  
RuleSet: ExtensionContext(path)  
* ^context[+].type = #element  
* ^context[=].expression = "{path}"  
  
// The strings defined for short and definition should not be quoted, and any comma must be escaped with a backslash.  
RuleSet: DocumentExtension(path, short, definition)  
* extension[{path}] ^short = {short}  
* extension[{path}] ^definition = {definition}  
  
Alias: UCUM = http://unitsofmeasure.org  
  
## Extensions simple  
  
Extension: Laterality  
Description: "Body side of a body location."  
* value[x] only CodeableConcept  
* value[x] from http://hl7.org/fhir/ValueSet/bodysite-laterality (required)  
  
Extension: TherapySessionsCompleted  
Id:        therapy-sessions-completed  
Title:     "Therapy Sessions Completed"  
Description: "The number of sessions of some therapy."  
// Limit the context to Procedures -- Also see Rule Sets for a context-setting rule set  
* ^context[+].type = #element  
* ^context[=].expression = "Procedure"  
* value[x] only unsignedInt  // 0 or more  
  
Extension: RelatedCondition  
Id:        related-condition  
Title:    "Condition related to the current resource"  
Description: "The resource has an unspecified relationship with a Condition."  
* value[x] only Reference(Condition)   
  
## PS: Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Syst%C3%A8mes-codes)
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Instance)
 
  