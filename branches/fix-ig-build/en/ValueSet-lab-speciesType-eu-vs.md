# Types of species - EU Common Terminologies v0.4.0

## ValueSet: Types of species 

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
  "id" : "lab-speciesType-eu-vs",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 1
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
    "valueCode" : "draft"
  }],
  "url" : "http://hl7europe.org/fhir/terminology/common/ValueSet/lab-speciesType-eu-vs",
  "version" : "0.4.0",
  "name" : "LabSpeciesTypesEuVs",
  "title" : "Types of species",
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
  "description" : "Types of animal species for non-human subjects",
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "125097000",
        "display" : "Domestic goat"
      },
      {
        "code" : "125099002",
        "display" : "Sheep"
      },
      {
        "code" : "34618005",
        "display" : "Cow"
      },
      {
        "code" : "425134008",
        "display" : "Turkey"
      },
      {
        "code" : "47290002",
        "display" : "Chicken"
      },
      {
        "code" : "15778005",
        "display" : "Anser"
      },
      {
        "code" : "396620009",
        "display" : "Duck"
      },
      {
        "code" : "35354009",
        "display" : "Horse"
      },
      {
        "code" : "85626006",
        "display" : "Donkey"
      },
      {
        "code" : "132950000",
        "display" : "Mule"
      },
      {
        "code" : "448771007",
        "display" : "Domestic dog"
      },
      {
        "code" : "448169003",
        "display" : "Domestic cat"
      }]
    }]
  }
}

```
