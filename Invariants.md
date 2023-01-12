## Format date Regex  
Invariant:   date-invariant  
Description: "All timestamps SHOULD be represented as Dates (YYYY-MM-DD only)."  
Expression:  "$this.toString().matches('^[0-9]{4}-[0-9]{2}-[0-9]{2}$')"  
Severity:    #warning  

## Élément requis OR  
Profile:  MedicationAdministrationWithReason  
Parent:   MedicationAdministration  
Id:       medication-administration-with-reason  
Title:    "Medication Administration With Reason Required"  
Description:    "The reason for this medication administration must be documented using a code or a reference, or both."  
* obeys reason-required  
* reasonCode and reasonReference MS  
  
Invariant:  reason-required  
Description: "Either reasonCode or reasonReference MUST be populated"  
Expression: "reasonCode.exists() or reasonReference.exists()"  
Severity:   #error  
  
## Élément requis XOR  
Invariant:   exactly-one-reason-required  
Description: "Either reasonCode or reasonReference MUST be populated, but not both."  
Expression: "(reasonCode.exists() or reasonReference.exists()) and (reasonCode.exists() and reasonReference.exists()).not()"  
Severity: #error  
  
Profile:  MedicationAdministrationExactlyOneReason  
Parent:   MedicationAdministration  
Id:       medication-administration-exactly-one-reason  
Title:    "Medication Administration With Required Reason"  
Description:    "The reason for this medication administration must be documented using a code or a reference, but not both."  
* obeys exactly-one-reason-required  
* reasonCode and reasonReference MS  
  
## Invariant : longueur de chaîne  
Invariant:   should-be-under-50-chars  
Description: "Length SHOULD be <50 for data minimization."  
Expression:  "$this.length() < 50')"  
Severity:    #warning  
  
## PS: Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Instance)
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Profils)