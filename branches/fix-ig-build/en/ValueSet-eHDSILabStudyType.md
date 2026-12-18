# eHDSI Laboratory Study Types - EU Common Terminologies v0.4.0

## ValueSet: eHDSI Laboratory Study Types 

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
  "id" : "eHDSILabStudyType",
  "url" : "http://terminology.ehdsi.eu/ValueSet/eHDSILabStudyType",
  "identifier" : [{
    "system" : "urn:ietf:rfc:3986",
    "value" : "urn:oid:1.3.6.1.4.1.12559.11.10.1.3.1.42.66"
  }],
  "version" : "8.0.1",
  "name" : "eHDSILabStudyType",
  "title" : "eHDSI Laboratory Study Types",
  "status" : "draft",
  "date" : "2026-12-18T17:20:27+00:00",
  "publisher" : "HL7 Europe",
  "contact" : [{
    "name" : "HL7 Europe",
    "telecom" : [{
      "system" : "url",
      "value" : "http://hl7europe.org"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "http://loinc.org",
      "concept" : [{
        "code" : "18722-9"
      },
      {
        "code" : "26436-6"
      },
      {
        "code" : "18719-5"
      },
      {
        "code" : "18725-2"
      },
      {
        "code" : "18723-7"
      },
      {
        "code" : "18728-6"
      },
      {
        "code" : "18717-9"
      }]
    }]
  }
}

```
