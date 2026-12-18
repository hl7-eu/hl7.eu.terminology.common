# Laboratory Order - EU Common Terminologies v0.4.0

## ValueSet: Laboratory Order 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

-------

 [Description of the above table(s)](http://build.fhir.org/ig/FHIR/ig-guidance/readingIgs.html#terminology). 



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "lab-orderCodes-eu-lab",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 2
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
    "valueCode" : "trial-use"
  }],
  "url" : "http://hl7europe.org/fhir/terminology/common/ValueSet/lab-orderCodes-eu-lab",
  "version" : "0.4.0",
  "name" : "LabOrderCodesEuVs",
  "title" : "Laboratory Order",
  "status" : "draft",
  "experimental" : false,
  "date" : "2026-12-18T17:20:27+00:00",
  "publisher" : "HL7 Europe",
  "contact" : [{
    "name" : "HL7 Europe",
    "telecom" : [{
      "system" : "url",
      "value" : "http://hl7europe.org"
    }]
  }],
  "description" : "List of LOINC Laboratory codes of type 'Order' or 'Both. This value set is built upon the IPS value set 'Results Laboratory Observation - IPS'",
  "copyright" : "This material contains content from LOINC (http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the license at http://loinc.org/license. LOINC® is a registered United States trademark of Regenstrief Institute, Inc",
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "filter" : [{
        "property" : "ORDER_OBS",
        "op" : "=",
        "value" : "Order"
      }],
      "valueSet" : ["http://hl7.org/fhir/uv/ips/ValueSet/results-laboratory-observations-uv-ips"]
    },
    {
      "system" : "http://loinc.org",
      "filter" : [{
        "property" : "ORDER_OBS",
        "op" : "=",
        "value" : "Both"
      }],
      "valueSet" : ["http://hl7.org/fhir/uv/ips/ValueSet/results-laboratory-observations-uv-ips"]
    }]
  }
}

```
