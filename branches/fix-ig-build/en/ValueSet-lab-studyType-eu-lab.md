# Laboratory Study Types - EU Common Terminologies v0.4.0

## ValueSet: Laboratory Study Types 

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
  "id" : "lab-studyType-eu-lab",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 2
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
    "valueCode" : "trial-use"
  }],
  "url" : "http://hl7europe.org/fhir/terminology/common/ValueSet/lab-studyType-eu-lab",
  "version" : "0.4.0",
  "name" : "LabStudyTypesEuVs",
  "title" : "Laboratory Study Types",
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
  "description" : "Laboratory Study Types\nNotes:\nNote 1:26436-6 (Laboratory studies) enables issuing a report putting together observations from multiple specialties (disciplines) in the same text block, allowing delivery of a global interpretation comment at the end of the text block that will be rendered at the end of the report.\nNote 2:Mycology and parasitology, as well as bacteriology, are part of the 18725-2 (Microbiology studies (set)) studies.\nNote 3:Virology MAY be included in 18725-2 (MICROBIOLOGY STUDIES) or 18727-8 (SEROLOGY STUDIES) or split between both study types, depending upon the Content Creator Actor’s choice.",
  "copyright" : "This material contains content from LOINC (http://loinc.org). LOINC is copyright © 1995-2020, Regenstrief Institute, Inc. and the Logical Observation Identifiers Names and Codes (LOINC) Committee and is available at no cost under the license at http://loinc.org/license. LOINC® is a registered United States trademark of Regenstrief Institute, Inc",
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "concept" : [{
        "code" : "18717-9",
        "display" : "Blood bank studies (set)"
      },
      {
        "code" : "18719-5",
        "display" : "Chemistry studies (set)"
      },
      {
        "code" : "18722-9",
        "display" : "Fertility studies (set)"
      },
      {
        "code" : "18723-7",
        "display" : "Hematology studies (set)"
      },
      {
        "code" : "18725-2",
        "display" : "Microbiology studies (set)"
      },
      {
        "code" : "18728-6",
        "display" : "Toxicology studies (set)"
      },
      {
        "code" : "26436-6",
        "display" : "Laboratory studies (set)"
      }]
    }]
  }
}

```
