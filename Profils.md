## Profil abstrait  
Profile:     ExampleAbstractPatientProfile  
Id:          example-abstract-patient-profile  
Parent:      Patient  
Title:       "Example Abstract Patient Profile"  
Description: "Example of an abstract profile of Patient"  
* ^abstract = true // For more information see http://www.hl7.org/fhir/structuredefinition-definitions.html#StructureDefinition.abstract  
* name 1..* // Require at least one value inside the `name` element  
* name and name.given and name.family MS // Mark elements as MustSupport  
* deceased[x] 1..1  
  
Profile:     ExampleLivingPatientProfile  
Id:          example-living-patient-profile  
Parent:      ExampleAbstractPatientProfile  
Title:       "Example Living Patient Patient Profile"  
Description: "Example of a profile for living patients inheriting from ExampleAbstractPatientProfile"  
* deceased[x] only boolean  
* deceasedBoolean = false  
  
Profile:     ExampleDeceasedPatientProfile  
Id:          example-deceased-patient-profile  
Parent:      ExampleAbstractPatientProfile  
Title:       "Example Deceased Patient Patient Profile"  
Description: "Example of a profile for deceased patients inheriting from ExampleAbstractPatientProfile"  
* deceased[x] only dateTime  
  
## Profil  
Profile:     ExamplePatientProfile  
Id:          example-patient-profile  
Parent:      Patient  
Title:       "Example Patient Profile"  
Description: "Example of a profile of Patient"  

// Require at least one value inside the `name` element  
* name 1..*  
  
// Mark elements as MustSupport  
* name and name.given and name.family MS  
  
* name ^short = "Official name (i.e., legal name) of patient"  
* name ^definition = "Official name (i.e., legal name) of the patient, corresponding to `official` in [this value set](https://www.hl7.org/fhir/valueset-name-use.html)."  
  
* birthDate ^comment = "If exact date of birth is partially or completely unknown, Implementers SHALL populate this element with the date of birth information listed on the patient's government-issued identification."  
  
* gender 0..0  
  
* maritalStatus from http://hl7.org/fhir/ValueSet/marital-status (required)  
  
* deceased[x] only dateTime  
  
## Propriétés partagées avec des ensembles de règles  
RuleSet: CommonPatientConstraints  
  
* name 1..*  
  
* name and name.given and name.family MS  
  
* deceased[x] 1..1  
  
// The profiles below will inherit the constraints from the above parent abstract profile  
  
Profile:     ExampleLivingPatientProfile  
Id:          example-living-patient-profile  
Parent:      Patient  
Title:       "Example Living Patient Patient Profile"  
Description: "Example of a profile for living patients sharing common constraints using a FSH Rule Set"  
  
* insert CommonPatientConstraints  
* deceased[x] only boolean  
* deceasedBoolean = false  
  
Profile:     ExampleDeceasedPatientProfile  
Id:          example-deceased-patient-profile  
Parent:      Patient  
Title:       "Example Deceased Patient Patient Profile"  
Description: "Example of a profile for deceased patients sharing common constraints using a FSH Rule Set"  
  
* insert CommonPatientConstraints  
* deceased[x] only dateTime  
  
## PS: Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Invariants)
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Ensembles-de-r%C3%A8gles-(Rule-Sets))