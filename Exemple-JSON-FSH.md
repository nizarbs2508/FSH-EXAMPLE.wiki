## FSH

|Instance: example|
|:----|
|InstanceOf: Patient|
|Usage: #example|
|* identifier.use = #usual|
|* identifier.type = http://terminology.hl7.org/CodeSystem/v2-0203#MR|
|* identifier.system = "urn:oid:1.2.36.146.595.217.0.1"|
|* identifier.value = "12345"|
|* identifier.period.start = "2001-05-06"|
|* identifier.assigner.display = "Acme Healthcare"|
|* active = true|
|* name[0].use = #official|
|* name[=].family = "Chalmers"|
|* name[=].given[0] = "Peter"|
|* name[=].given[+] = "James"|
|* name[+].use = #usual|
|* name[=].given = "Jim"|
|* name[+].use = #maiden|
|* name[=].family = "Windsor"|
|* name[=].given[0] = "Peter"|
|* name[=].given[+] = "James"|
|* name[=].period.end = "2002"|
|* telecom[0].use = #home|
|* telecom[+].system = #phone|
|* telecom[=].value = "(03) 5555 6473"|
|* telecom[=].use = #work|
|* telecom[=].rank = 1|
|* telecom[+].system = #phone|
|* telecom[=].value = "(03) 3410 5613"|
|* telecom[=].use = #mobile|
|* telecom[=].rank = 2|
|* telecom[+].system = #phone|
|* telecom[=].value = "(03) 5555 8834"|
|* telecom[=].use = #old|
|* telecom[=].period.end = "2014"|
|* gender = #male|
|* birthDate = "1974-12-25"|
|* birthDate.extension.url = "http://hl7.org/fhir/StructureDefinition/patient-birthTime"|
|* birthDate.extension.valueDateTime = "1974-12-25T14:35:45-05:00"|
|* deceasedBoolean = false|
|* address.use = #home|
|* address.type = #both|
|* address.text = "534 Erewhon St PeasantVille| Rainbow| Vic  3999"|
|* address.line = "534 Erewhon St"|
|* address.city = "PleasantVille"|
|* address.district = "Rainbow"|
|* address.state = "Vic"|
|* address.postalCode = "3999"|
|* address.period.start = "1974-12-25"|
|* contact.relationship = http://terminology.hl7.org/CodeSystem/v2-0131#N|
|* contact.name.family = "du Marché"|
|* contact.name.family.extension.url = "http://hl7.org/fhir/StructureDefinition/humanname-own-prefix"|
|* contact.name.family.extension.valueString = "VV"|
|* contact.name.given = "Bénédicte"|
|* contact.telecom.system = #phone|
|* contact.telecom.value = "+33 (237) 998327"|
|* contact.address.use = #home|
|* contact.address.type = #both|
|* contact.address.line = "534 Erewhon St"|
|* contact.address.city = "PleasantVille"|
|* contact.address.district = "Rainbow"|
|* contact.address.state = "Vic"|
|* contact.address.postalCode = "3999"|
|* contact.address.period.start = "1974-12-25"|
|* contact.gender = #female|
|* contact.period.start = "2012"|
|* managingOrganization = Reference(Organization/1)|  
  
## JSON  
  
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|resourceType|id|text| |identifier| | | | | | |active|name| | | |telecom| | | | |gender|birthDate|_birthDate| |deceasedBoolean|address| | | | | | | | |contact| | | | | | | | | | | | | | | | | |managingOrganization|
| | |status|div|use|type| |system|value|period|assigner| |use|family|given|period|use|system|value|rank|period| | |extension| | |use|type|text|line|city|district|state|postalCode|period|relationship| |name| | | |telecom| |address| | | | | | | |gender|period|reference|
| | | | | |coding| | | |start|display| | | | |end| | | | |end| | |url|valueDateTime| | | | | | | | | |start|coding| |family|_family| |given|system|value|use|type|line|city|district|state|postalCode|period| |start| |
| | | | | |system|code| | | | | | | | | | | | | | | | | | | | | | | | | | | | |system|code| |extension| | | | | | | | | | | |start| | | |
| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |url|valueString| | | | | | | | | | | | | | |
|Patient|example|generated|&lt;div xmlns="http://www.w3.org/1999/xhtml"&gt;&lt;p style="border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;"&gt;&lt;b&gt;Jim &lt;/b&gt; male, DoB: 1974-12-25 ( Medical record number: 12345 (use: USUAL, period: 2001-05-06 --&gt; (ongoing)))&lt;/p&gt;&lt;hr/&gt;&lt;table class="grid"&gt;&lt;tr&gt;&lt;td style="background-color: #f3f5da" title="Record is active"&gt;Active:&lt;/td&gt;&lt;td&gt;true&lt;/td&gt;&lt;td style="background-color: #f3f5da" title="Known status of Patient"&gt;Deceased:&lt;/td&gt;&lt;td colspan="3"&gt;false&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td style="background-color: #f3f5da" title="Alternate names (see the one above)"&gt;Alt Names:&lt;/td&gt;&lt;td colspan="3"&gt;&lt;ul&gt;&lt;li&gt;Peter James Chalmers (OFFICIAL)&lt;/li&gt;&lt;li&gt;Peter James Windsor (MAIDEN)&lt;/li&gt;&lt;/ul&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td style="background-color: #f3f5da" title="Ways to contact the Patient"&gt;Contact Details:&lt;/td&gt;&lt;td colspan="3"&gt;&lt;ul&gt;&lt;li&gt;-unknown-(HOME)&lt;/li&gt;&lt;li&gt;ph: (03) 5555 6473(WORK)&lt;/li&gt;&lt;li&gt;ph: (03) 3410 5613(MOBILE)&lt;/li&gt;&lt;li&gt;ph: (03) 5555 8834(OLD)&lt;/li&gt;&lt;li&gt;534 Erewhon St PeasantVille, Rainbow, Vic  3999(HOME)&lt;/li&gt;&lt;/ul&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td style="background-color: #f3f5da" title="Nominated Contact: Next-of-Kin"&gt;Next-of-Kin:&lt;/td&gt;&lt;td colspan="3"&gt;&lt;ul&gt;&lt;li&gt;Bénédicte du Marché  (female)&lt;/li&gt;&lt;li&gt;534 Erewhon St PleasantVille Vic 3999 (HOME)&lt;/li&gt;&lt;li&gt;&lt;a href="tel:+33(237)998327"&gt;+33 (237) 998327&lt;/a&gt;&lt;/li&gt;&lt;li&gt;Valid Period: 2012 --&gt; (ongoing)&lt;/li&gt;&lt;/ul&gt;&lt;/td&gt;&lt;/tr&gt;&lt;tr&gt;&lt;td style="background-color: #f3f5da" title="Patient Links"&gt;Links:&lt;/td&gt;&lt;td colspan="3"&gt;&lt;ul&gt;&lt;li&gt;Managing Organization: &lt;a href="organization-example-gastro.html"&gt;Organization/1&lt;/a&gt; "Gastroenterology"&lt;/li&gt;&lt;/ul&gt;&lt;/td&gt;&lt;/tr&gt;&lt;/table&gt;&lt;/div&gt;|usual|http://terminology.hl7.org/CodeSystem/v2-0203|MR|urn:oid:1.2.36.146.595.217.0.1|12345|2001-05-06|Acme Healthcare|TRUE|official|Chalmers|Peter| |home| | | | |male|1974-12-25|http://hl7.org/fhir/StructureDefinition/patient-birthTime|1974-12-25T14:35:45-05:00|FALSE|home|both|534 Erewhon St PeasantVille, Rainbow, Vic  3999|534 Erewhon St|PleasantVille|Rainbow|Vic|3999|1974-12-25|http://terminology.hl7.org/CodeSystem/v2-0131|N|du Marché|http://hl7.org/fhir/StructureDefinition/humanname-own-prefix|VV|Bénédicte|phone|+33 (237) 998327|home|both|534 Erewhon St|PleasantVille|Rainbow|Vic|3999|1974-12-25|female|2012|Organization/1|
| | | | | | | | | | | | | | |James| |work|phone|(03) 5555 6473|1| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| | | | | | | | | | | | |usual| |Jim| |mobile|phone|(03) 3410 5613|2| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| | | | | | | | | | | | |maiden|Windsor|Peter|2002|old|phone|(03) 5555 8834| |2014| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| | | | | | | | | | | | | | |James| | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
