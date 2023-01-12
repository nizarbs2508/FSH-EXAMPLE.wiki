# Exclure les codes uniques  
  
Alias: SCT = http://snomed.info/sct  
  
ValueSet: HandednessVS  
Id: handedness-vs  
Title: "Handedness Value Set"  
Description: "Indicates the dominant hand."  
\* ^copyright = "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement"  
// Note the "concept is-a" filter is specific to SNOMED CT  
// A list of filters is given here: https://www.hl7.org/fhir/valueset-filter-operator.html  
// To find what filters are supported by a particular code system, go to that code system's page (see https://www.hl7.org/fhir/terminologies-systems.html)  
\* include codes from system SCT where concept is-a #64940007 "Handedness finding (finding)"  
\* exclude SCT#709880000 "Unknown handedness (finding)"  
  
# Inclure le système de code complet  
ValueSet: SequenceVariantVS  
Id: hgvs-vs  
Title: "Human Genome Variation Society Sequence Variant Nomenclature Value Set"  
Description: "HGVS nomenclature is used to report and exchange information regarding variants found in DNA, RNA, and protein sequences."  
// The "include" in this rule is optional  
// http://varnomen.hgvs.org can be replaced with an alias  
\* include codes from system http://varnomen.hgvs.org  
  
// Value set illustrating various include rules  
ValueSet: SurgicalProcedureVS  
Id: surgical-procedure-vs  
Title: "Surgical Procedure Value Set"  
Description: "Includes surgical procedure codes from SNOMED CT, ICD-10-PCS and CPT."  
\* include codes from system http://www.ama-assn.org/go/cpt  
\* include codes from system http://www.cms.gov/Medicare/Coding/ICD10  
\* include codes from system http://snomed.info/sct where concept is-a #387713003 "Surgical procedure (procedure)"   
  
# Inclure l'ensemble de valeurs  
ValueSet: PrimaryAndSecondaryCancerDisorderVS  
Id: primary-and-secondard-cancer-disorder-vs  
Title: "Cancer Disorder Value Set"  
Description:   "A value set containing both primary and secondary tumor types."  
\* include codes from valueset PrimaryCancerDisorderVS  
\* include codes from valueset SecondaryCancerDisorderVS  
  
# Inclure les règles  
// @Name: Include Rules  
// @Description: Value set illustrating various include rules  
ValueSet: SurgicalProcedureVS  
Id: surgical-procedure-vs  
Title: "Surgical Procedure Value Set"  
Description: "Includes surgical procedure codes from SNOMED CT, ICD-10-PCS and CPT."  
\* include codes from system http://snomed.info/sct where concept is-a #387713003 "Surgical procedure (procedure)"  
\* include codes from system http://www.ama-assn.org/go/cpt  
\* include codes from system http://www.cms.gov/Medicare/Coding/ICD10  
  
# Inclure des codes uniques  
// @Name: Include Single Codes  
// @Description: Value set with explicit codes  
Alias: SCT = http://snomed.info/sct  
  
ValueSet: HandednessVS  
Id: handedness-vs  
Title: "Handedness Value Set"  
Description: "Indicates the dominant hand."  
\* ^copyright = "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development   Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement"  
\* SCT#87683000  "Left handed (finding)"  
\* SCT#46669005  "Right handed (finding)"  
\* SCT#23088002  "Ambidextrous (finding)"    
  
# Filtrage LOINC  
// @Name: LOINC Filtering  
// @Description: Value set example filtering on LOINC Part (LP) codes  
Alias:  LNC = http://loinc.org  
  
ValueSet: PSATestVS  
Id: psa-test-vs  
Title: "Tumor Marker Test Value Set"  
Description:  "Codes representing tests for prostate specific antigen."  
\* ^copyright = "This material contains content from LOINC (http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the license at http://loinc.org/license. LOINC® is a registered United States trademark of Regenstrief Institute, Inc"  
// LOINC Part (LP) codes are found in https://loinc.org/download/loinc-part-file/  
\* include codes from system LNC where ancestor = "LP186220-2"  
\* include codes from system LNC where ancestor = "LP270129-2"  
\* include codes from system LNC where ancestor = "LP420658-9"   
  
# Filtrage SNOMED  
// @Name: SNOMED Filtering  
// @Description: Value set with includes and excludes  
Alias: SCT = http://snomed.info/sct  
  
ValueSet: HandednessVS  
Id: handedness-vs  
Title: "Handedness Value Set"  
Description: "Indicates the dominant hand."  
\* ^copyright = "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement"  
// Note the "concept is-a" filter is specific to SNOMED CT  
// Note also that "concept is-a" will include #64940007 in the value set. If you want to only include its descendents, use "concept descendent-of" instead.  
// A list of filters is given here: https://www.hl7.org/fhir/valueset-filter-operator.html  
// To find what filters are supported by a particular code system, go to that code system's page (see https://www.hl7.org/fhir/terminologies-systems.html)  
\* include codes from system SCT where concept is-a #64940007 "Handedness finding (finding)"  
\* exclude SCT#709880000 "Unknown handedness (finding)"  
  
## PS : Il faut remplacer le point devant chaque attribut par *  
  
[![precedent.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/left.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Regles-(Rules))
[![suivant.png](https://github.com/nizarbs2508/FSH-EXAMPLE/blob/main/images/right.png)](https://github.com/nizarbs2508/FSH-EXAMPLE/wiki/Exemple-JSON-FSH)