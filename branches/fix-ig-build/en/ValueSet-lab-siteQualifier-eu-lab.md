# Body Structure Qualifier - EU Common Terminologies v0.4.0

## ValueSet: Body Structure Qualifier 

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
  "id" : "lab-siteQualifier-eu-lab",
  "extension" : [{
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-fmm",
    "valueInteger" : 2
  },
  {
    "url" : "http://hl7.org/fhir/StructureDefinition/structuredefinition-standards-status",
    "valueCode" : "trial-use"
  }],
  "url" : "http://hl7europe.org/fhir/terminology/common/ValueSet/lab-siteQualifier-eu-lab",
  "version" : "0.4.0",
  "name" : "LabSiteQualifierEuVs",
  "title" : "Body Structure Qualifier",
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
  "description" : "Body Structure site qualifier. It indicates the body site qualifier from which a laboratory specimen is collected. (based on SNOMED CT)",
  "copyright" : "This value set includes content from SNOMED CT, which is copyright © 2002+ International Health Terminology Standards Development Organisation (IHTSDO), and distributed by agreement between IHTSDO and HL7. Implementer use of SNOMED CT is not covered by this agreement",
  "compose" : {
    "include" : [{
      "system" : "http://snomed.info/sct",
      "concept" : [{
        "code" : "7771000",
        "display" : "Left"
      },
      {
        "code" : "24028007",
        "display" : "Right"
      },
      {
        "code" : "51440002",
        "display" : "Bilateral"
      },
      {
        "code" : "46053002",
        "display" : "Distal"
      },
      {
        "code" : "255554000",
        "display" : "Dorsal"
      },
      {
        "code" : "261183002",
        "display" : "Upper"
      },
      {
        "code" : "261122009",
        "display" : "Lower"
      },
      {
        "code" : "255561001",
        "display" : "Medial"
      },
      {
        "code" : "49370004",
        "display" : "Lateral"
      },
      {
        "code" : "264217000",
        "display" : "Superior"
      },
      {
        "code" : "261089000",
        "display" : "Inferior"
      },
      {
        "code" : "255551008",
        "display" : "Posterior"
      },
      {
        "code" : "351726001",
        "display" : "Below"
      },
      {
        "code" : "352730000",
        "display" : "Above"
      },
      {
        "code" : "40415009",
        "display" : "Proximal (qualifier value)"
      },
      {
        "code" : "255549009",
        "display" : "Anterior (qualifier value)"
      },
      {
        "code" : "26283006",
        "display" : "Superficial (qualifier value)"
      },
      {
        "code" : "795002",
        "display" : "Deep (qualifier value)"
      },
      {
        "code" : "57195005",
        "display" : "Basal (qualifier value)"
      },
      {
        "code" : "3583002",
        "display" : "Caudal (qualifier value)"
      },
      {
        "code" : "66787007",
        "display" : "Cephalic (qualifier value)"
      },
      {
        "code" : "255481003",
        "display" : "Left upper quadrant (qualifier value)"
      },
      {
        "code" : "255497008",
        "display" : "Right upper quadrant (qualifier value)"
      },
      {
        "code" : "255480002",
        "display" : "Left lower quadrant (qualifier value)"
      },
      {
        "code" : "255495000",
        "display" : "Right lower quadrant (qualifier value)"
      }]
    }]
  }
}

```
