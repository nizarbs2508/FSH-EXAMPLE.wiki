{ "resourceType" : "Patient", "id" : "example", "text" : { "status" :
"generated", "div" : \"
```{=html}
<div xmlns=\"http://www.w3.org/1999/xhtml\">
```
```{=html}
<p style=\"border: 1px #661aff solid; background-color: #e6e6ff; padding: 10px;\"><b>Jim </b> male, DoB: 1974-12-25 ( Medical record number: 12345 (use: USUAL, period: 2001-05-06 --&gt; (ongoing)))</p>
```
```{=html}
<hr/>
```
```{=html}
<table class="\&quot;grid\&quot;">
```
```{=html}
<tr>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Record is active\">Active:</td>
```
```{=html}
<td>
```
true
```{=html}
</td>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Known status of Patient\">Deceased:</td>
```
```{=html}
<td colspan="\&quot;3\&quot;">
```
false
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Alternate names (see the one above)\">Alt Names:</td>
```
```{=html}
<td colspan="\&quot;3\&quot;">
```
```{=html}
<ul>
```
```{=html}
<li>
```
Peter James Chalmers (OFFICIAL)
```{=html}
</li>
```
```{=html}
<li>
```
Peter James Windsor (MAIDEN)
```{=html}
</li>
```
```{=html}
</ul>
```
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Ways to contact the Patient\">Contact Details:</td>
```
```{=html}
<td colspan="\&quot;3\&quot;">
```
```{=html}
<ul>
```
```{=html}
<li>
```
-unknown-(HOME)
```{=html}
</li>
```
```{=html}
<li>
```
ph: (03) 5555 6473(WORK)
```{=html}
</li>
```
```{=html}
<li>
```
ph: (03) 3410 5613(MOBILE)
```{=html}
</li>
```
```{=html}
<li>
```
ph: (03) 5555 8834(OLD)
```{=html}
</li>
```
```{=html}
<li>
```
534 Erewhon St PeasantVille, Rainbow, Vic 3999(HOME)
```{=html}
</li>
```
```{=html}
</ul>
```
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Nominated Contact: Next-of-Kin\">Next-of-Kin:</td>
```
```{=html}
<td colspan="\&quot;3\&quot;">
```
```{=html}
<ul>
```
```{=html}
<li>
```
Bénédicte du Marché (female)
```{=html}
</li>
```
```{=html}
<li>
```
534 Erewhon St PleasantVille Vic 3999 (HOME)
```{=html}
</li>
```
```{=html}
<li>
```
`<a href=\"tel:+33(237)998327\">`{=html}+33 (237) 998327`</a>`{=html}
```{=html}
</li>
```
```{=html}
<li>
```
Valid Period: 2012 --\> (ongoing)
```{=html}
</li>
```
```{=html}
</ul>
```
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
<tr>
```
```{=html}
<td style=\"background-color: #f3f5da\" title=\"Patient Links\">Links:</td>
```
```{=html}
<td colspan="\&quot;3\&quot;">
```
```{=html}
<ul>
```
```{=html}
<li>
```
Managing Organization:
`<a href=\"organization-example-gastro.html\">`{=html}Organization/1`</a>`{=html}
\"Gastroenterology\"
```{=html}
</li>
```
```{=html}
</ul>
```
```{=html}
</td>
```
```{=html}
</tr>
```
```{=html}
</table>
```
```{=html}
</div>
```
\" }, "identifier" : \[{ "use" : "usual", "type" : { "coding" : \[{
"system" : "http://terminology.hl7.org/CodeSystem/v2-0203", "code" :
"MR" }\] }, "system" : "urn:oid:1.2.36.146.595.217.0.1", "value" :
"12345", "period" : { "start" : "2001-05-06" }, "assigner" : { "display"
: "Acme Healthcare" } }\], "active" : true, "name" : \[{ "use" :
"official", "family" : "Chalmers", "given" : \["Peter", "James"\] }, {
"use" : "usual", "given" : \["Jim"\] }, { "use" : "maiden", "family" :
"Windsor", "given" : \["Peter", "James"\], "period" : { "end" : "2002" }
}\], "telecom" : \[{ "use" : "home" }, { "system" : "phone", "value" :
"(03) 5555 6473", "use" : "work", "rank" : 1 }, { "system" : "phone",
"value" : "(03) 3410 5613", "use" : "mobile", "rank" : 2 }, { "system" :
"phone", "value" : "(03) 5555 8834", "use" : "old", "period" : { "end" :
"2014" } }\], "gender" : "male", "birthDate" : "1974-12-25",
\"\_birthDate\" : { "extension" : \[{ "url" :
"http://hl7.org/fhir/StructureDefinition/patient-birthTime",
"valueDateTime" : "1974-12-25T14:35:45-05:00" }\] }, "deceasedBoolean" :
false, "address" : \[{ "use" : "home", "type" : "both", "text" : "534
Erewhon St PeasantVille, Rainbow, Vic 3999", "line" : \["534 Erewhon
St"\], "city" : "PleasantVille", "district" : "Rainbow", "state" :
"Vic", "postalCode" : "3999", "period" : { "start" : "1974-12-25" } }\],
"contact" : \[{ "relationship" : \[{ "coding" : \[{ "system" :
"http://terminology.hl7.org/CodeSystem/v2-0131", "code" : "N" }\] }\],
"name" : { "family" : "du Marché", \"\_family\" : { "extension" : \[{
"url" : "http://hl7.org/fhir/StructureDefinition/humanname-own-prefix",
"valueString" : "VV" }\] }, "given" : \["Bénédicte"\] }, "telecom" : \[{
"system" : "phone", "value" : "+33 (237) 998327" }\], "address" : {
"use" : "home", "type" : "both", "line" : \["534 Erewhon St"\], "city" :
"PleasantVille", "district" : "Rainbow", "state" : "Vic", "postalCode" :
"3999", "period" : { "start" : "1974-12-25" } }, "gender" : "female",
"period" : { "start" : "2012" } }\], "managingOrganization" : {
"reference" : "Organization/1" } }
