# Laboratory Code: example - EU Common Terminologies v0.4.0

## CodeSystem: Laboratory Code: example (Experimental) 

This Code system is referenced in the definition of the following value sets:

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "lab-localCs-eu-lab",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
    "valueCode" : "informative"
  }],
  "url" : "http://example.org/lab-codes",
  "version" : "0.4.0",
  "name" : "LaboratoryLocalCS",
  "title" : "Laboratory Code: example",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-18T17:20:27+00:00",
  "publisher" : "HL7 Europe",
  "contact" : [{
    "name" : "HL7 Europe",
    "telecom" : [{
      "system" : "url",
      "value" : "http://hl7europe.org"
    }]
  }],
  "description" : "List of local coded concepts used for supporting the examples defined in this guide.",
  "caseSensitive" : false,
  "content" : "complete",
  "count" : 6,
  "concept" : [{
    "code" : "3002989",
    "display" : "Hepatitis Panel, Acute with Reflex to HBsAg Confirmation and Reflex to HCV by Quantitative NAAT"
  },
  {
    "code" : "0020089",
    "display" : "Hepatitis B Surface Antigen"
  },
  {
    "code" : "0020092",
    "display" : "Hepatitis B Core Antibody, IgM"
  },
  {
    "code" : "0020093",
    "display" : "Hepatitis A Antibody, IgM"
  },
  {
    "code" : "3003128",
    "display" : "Hepatitis C Antibody by CIA Interp"
  },
  {
    "code" : "2002404",
    "display" : "Hepatitis C Antibody by CIA Index"
  }]
}

```
