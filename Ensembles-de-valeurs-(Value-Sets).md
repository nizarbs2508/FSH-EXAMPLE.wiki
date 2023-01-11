# Exclure les codes uniques  
  
Alias: SCT = http://snomed.info/sct  
  
ValueSet: HandednessVS  
Id: handedness-vs  
Title: "Handedness Value Set"  
Description: "Indicates the dominant hand."  
* ^copyright = "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement"  
// Note the "concept is-a" filter is specific to SNOMED CT  
// A list of filters is given here: https://www.hl7.org/fhir/valueset-filter-operator.html  
// To find what filters are supported by a particular code system, go to that code system's page (see https://www.hl7.org/fhir/terminologies-systems.html)  
* include codes from system SCT where concept is-a #64940007 "Handedness finding (finding)"  
* exclude SCT#709880000 "Unknown handedness (finding)"  
  
# Inclure le système de code complet  
ValueSet: SequenceVariantVS  
Id: hgvs-vs  
Title: "Human Genome Variation Society Sequence Variant Nomenclature Value Set"  
Description: "HGVS nomenclature is used to report and exchange information regarding variants found in DNA, RNA, and protein sequences."  
// The "include" in this rule is optional  
// http://varnomen.hgvs.org can be replaced with an alias  
* include codes from system http://varnomen.hgvs.org  
  
// Value set illustrating various include rules  
ValueSet: SurgicalProcedureVS  
Id: surgical-procedure-vs  
Title: "Surgical Procedure Value Set"  
Description: "Includes surgical procedure codes from SNOMED CT, ICD-10-PCS and CPT."  
* include codes from system http://www.ama-assn.org/go/cpt  
* include codes from system http://www.cms.gov/Medicare/Coding/ICD10  
* include codes from system http://snomed.info/sct where concept is-a #387713003 "Surgical procedure (procedure)"   
  
# Inclure l'ensemble de valeurs  
ValueSet: PrimaryAndSecondaryCancerDisorderVS  
Id: primary-and-secondard-cancer-disorder-vs  
Title: "Cancer Disorder Value Set"  
Description:   "A value set containing both primary and secondary tumor types."  
* include codes from valueset PrimaryCancerDisorderVS  
* include codes from valueset SecondaryCancerDisorderVS  
  
