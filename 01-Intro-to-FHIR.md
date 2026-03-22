- [Resources](#resources)
- [The FHIR Manifesto](#the-fhir-manifesto)
  - [Implementer Focus](#implementer-focus)
  - [Common Scenarios](#common-scenarios)
  - [FHIR is OPEN!](#fhir-is-open)
  - [FHIR is EASY to adopt](#fhir-is-easy-to-adopt)
- [Parts of FHIR](#parts-of-fhir)
  - [Resources](#resources-1)
  - [Primitive Data Types](#primitive-data-types)
  - [General Purpose Data Types (composite)](#general-purpose-data-types-composite)
  - [Data Model - Resources](#data-model---resources)
  - [FHIR encoding formats](#fhir-encoding-formats)
  - [FHIR encodings — examples](#fhir-encodings--examples)
  - [Model Concepts](#model-concepts)
    - [Identifiers](#identifiers)
    - [Codes](#codes)
    - [Extensions](#extensions)
  - [Resource URLs](#resource-urls)
  - [Webs of Resources](#webs-of-resources)
    - [Relative links](#relative-links)
    - [Absolute links](#absolute-links)
    - [Bundle resources](#bundle-resources)
  - [FHIR Releases](#fhir-releases)
  - [FHIR is based on REST API](#fhir-is-based-on-rest-api)
    - [General](#general)
    - [FHIR Search](#fhir-search)
    - [`string`](#string)
    - [`token`](#token)
    - [`date`](#date)
    - [URI](#uri)
    - [Reference](#reference)
    - [Reference chaining](#reference-chaining)
- [Implementation Guide](#implementation-guide)
    - [Argonaut Project](#argonaut-project)
    - [Carin Alliance](#carin-alliance)
    - [Gravity Project](#gravity-project)
    - [International Patient Summary (IPS) IG](#international-patient-summary-ips-ig)


# Intro to FHIR [YouTube](https://www.youtube.com/watch?v=YbQcJj1GqH0) <!-- omit in toc -->

James Agnew

HL7 FHIR

HL is a standard development organization, and FHIR is one of their standards alongside HL7 v2, HL7 v3, CDA, etc.

FHIR = Fast Healthcare Interoperability Resources

"Fast" = Fast to adopt, Fast to implement, Fast to learn.

"Resources" = same meaning as in HTTP specification, i.e. a thing that can be accessed via a URL (addressable resources).

---

FHIR is a free and open standard for health interoperability, based on modern approaches.
1. A robust and flexible data model for describing health and administrative data.
2. A RESTful API for interacting with that data using either JSON or XML.
3. A set of open source tools to implement and test FHIR applications.
4. A collection of FHIR Servers around the world that can be used for testing and development.
   1. EHRs, Govs, Universities, Vendors, etc.
5. A vibrant community of implementers working together.

## Resources

[https://chat.fhir.org/](https://chat.fhir.org/)

## The FHIR Manifesto

### Implementer Focus

The spec targets at developers and implementers, not clinicians.

Every detail of the specification is tested at connectathon events.

### Common Scenarios

FHIR places a heavy emphasis on 80:20 rule

(Subjective)
- 80% - specification covers only what is needed by 80% of systems worldwide.
- 20% - FHIR is easy to extend for your use cases.

### FHIR is OPEN!

FHIR is free to use and free to contribute to
- Specification is licensed under Creative Commons CC0.
- Many tools are open source (MIT / Apache licenses).
- Many tutorials are free.

### FHIR is EASY to adopt

- Being easy to learn is critical to the success of FHIR.
- Many organizations have adopted FHIR in weeks.

## Parts of FHIR

- Data Model
- RESTful API
- Open Source Tools
- FHIR Servers
- Community

### Resources

- [~150 resources (entity types)](https://hl7.org/fhir/resourcelist.html)
- Resource ~= data model for some specific purpose, e.g.
  - [Patient](https://www.hl7.org/fhir/elementdefinition-definitions.html#ElementDefinition.isSummary)
  - Observation
  - Encounter
  - DiagnosticReport
  - MedicationPrescription

### Primitive Data Types

| type     | example                       |                                              |
| -------- | ----------------------------- | -------------------------------------------- |
| string   | Patient is awake              |                                              |
| boolean  | true                          |                                              |
| decimal  | 12.345000                     |                                              |
| integer  | 500                           |                                              |
| uri      | https://snomed.info/src       |                                              |
| base64   | 64rwr39o9h=                   |                                              |
| date     | 2016-02-19                    |                                              |
| dateTime | 2016-02-19T15:33:13-05:00     | human time, variable precision               |
| instant  | 2016-02-19T15:33:13.099-05:00 | system times, seconds/milliseconds precision |

Dates and date times are in ISO8601.
Time zone offset is MANDATORY.

### General Purpose Data Types (composite)

- Element
  - CodeableConcept
  - Signature
  - Coding
  - Timing
  - Ratio
  - Period
  - Range
  - Attachment
  - Identifier
  - HumanName
  - Annotation
  - Address
  - SampledData
  - ContactPoint
  - Quantity
    - Age
    - Distance
    - SimpleQuantity
    - Duration
    - Count
    - Money
    - ...
  - ...

 [Human Name](https://hl7.org/fhir/datatypes.html#HumanName)

Cardinality:
- 0..* = zero or more
- 0..1 = zero or one
- ...

### Data Model - Resources

Resource:
- Metadata
  - Resource ID
  - Resource Version
  - Tags
  - Profiles
- Extensions
  - Anything that doesn't fit into "80% rule"
- Narrative (HTML-encoded)
  - Human-readable version of the content. Is optional but encouraged. CDA has taught us that this is important for adoption.
- Body
  - Raw structured data

### FHIR encoding formats

- JSON - the most popular format with modern APIs.
- XML - still popular with great tools available.
- RDF/Turtle - only generally used in some research contexts.

### FHIR encodings — examples

❗ While most HTML is allowed in narrative (xHTML), there are exceptions, e.g. scripting and styling are not allowed.

```json
{
  "resourceType": "Observation",
  "id": "287",
  "meta": {
    "versionId": "1"
  },
  "extension": [
    {
      "url": "http://example.org/fhir/readings#context",
      "valueCode": "BREAKFAST"
    }
  ],
  "text": {
    "div": "<div>Breakfast fasting glucose of <b>11.2 mg/dl</b></div>",
  },
  "status": "final",
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "41604-0",
        "display": "Fasting glucose [Mass/volume] in Capillary blood by Glucometer"
      }
    ] 
  },
  "subject": {
    "reference": "Patient/1"
  },
}
```

```xml
<Observation>
  <id value="287"/>
  <meta>
    <versionId value="1"/>
  </meta>
  <extension url="http://example.org/fhir/readings#context">
    <valueCode value="BREAKFAST"/>
  </extension>
  <text>
    <div xmlns="http://www.w3.org/1999/xhtml">Breakfast fasting glucose of <b>11.2 mg/dl</b></div>
  </text>
  <status value="final"/>
  <code>
    <coding>
      <system value="http://loinc.org"/>
      <code value="41604-0"/>
      <display value="Fasting glucose [Mass/volume] in Capillary blood by Glucometer"/>
    </coding>
  </code>
  <subject>
    <reference value="Patient/1"/>
  </subject>
```

### Model Concepts

- Identifiers
- Codes
- Extensions

#### Identifiers

Identifiers in FHIR have two important parts:
- System is a URI indicating the kind of identifier.
- Value is the actual identifier value.

```json
{
  "system": "http://ehealthontario.ca/NamingSystem/ca-on-patient-hcn",
  "value": "12345"
}
```

#### Codes

- In health we often draw values from a set of allowable codes (e.g. LOINC and local code systems).
- Code in FHIR have two important parts:
  - System is a URI indicating the kind of code.
  - Code is the actual code value.
  - Display is the human readable version of the code, and is optional.

```json
{
  "system": "http://loinc.org",
  "code": "718-7",
  "display": "Hemoglobin [Mass/volume] in Blood"
}
```

#### Extensions

- Extensions are the way we include our "20%.
- An extension is really just a simple key-value pair.
  - Key is URL.
  - Value is any FHIR datatype, or more extensions.

```json
"extension": [
  {
    "url": "http://hl7.org/fhir/StructureDefinition/patient-birthTime",
    "valueDateTime": "1930-01-01T00:00:00+08:00"
  }
]
```

```json
"extension": [
  {
    "url": "http://hl7.org/fhir/us/core/StructureDefinition/us-core-race",
    "extension": [
      {
        "url": "ombCategory",
        "valueCoding": {
          "system": "urn:oid:2.16.840.1.113883.6.238",
          "code": "2106-3",
          "display": "White"
        }
      },
      {
        "url": "detailed",
        "valueCoding": {
          "system": "urn:oid:2.16.840.1.113883.6.238",
          "code": "1586-7",
          "display": "Shoshone"
        }
      }
    ]
  }
]
```

### Resource URLs

http://hapi.fhir.org/baseR4/Patient/example

```json
{
  "resourceType": "Patient",   // e.g. first part after `baseR4`
  "id": "example",             // e.g. second part after `baseR4`
  "meta": {
    "versionId": "10"
  },
  "name": [
    {
      "family": "Smith",
      "given": [
        "John"
      ]
    }
  ],
}
```

### Webs of Resources

Resources can reference each other using URLs.

e.g. `subject` in `Observation` references a `Patient` resource.

#### Relative links

Often, relative links are used to reference resources on the same server.

e.g. On `http://acme.com/DiagnosticReport/123`, the `Observation` resource might reference `Patient/456` which resolves to `http://acme.com/Patient/456`, and `Practitioner/789` which resolves to `http://acme.com/Practitioner/789`.

#### Absolute links

Absolute links are allowed via fully qualified URLs, e.g. `http://non-acme.com/Patient/456`.

#### Bundle resources

Bundle resources can be used to group resources together, and allow for intra-bundle references using `urn:uuid` URLs.

e.g. bundle resource for patient search results may have Metadata and list of patients.

### FHIR Releases

FHIR was 9 years old in 2020.

| Release Name | Version Number | Description                                                                |
| ------------ | -------------- | -------------------------------------------------------------------------- |
| DSTU1        | 0.0.82         | Released in 2014, never widely adopted.                                    |
| DSTU2        | 1.0.2          | Released in 2015, widely used in USA.                                      |
| R3           | 3.0.2          | Released in 2017, widely used in Europe.                                   |
| R4           | 4.0.1          | Released in 2018, most projects use this version. Specified is new US Regs |
| R5           | ❓❓❓            | ❓❓❓                                                                        |

DSTU = Draft Standard for Trial Use

### FHIR is based on REST API

#### General

Learn more:
- http://hl7.org/fhir/http.html
- http://hl7.org/fhir/search.html

```sh
# Verb     Base url                    Type    Id      Body
  GET      http://hapi.fhir.org/baseR4/Patient/123
  POST     http://hapi.fhir.org/baseR4/Patient      +  FHIR Resource
  PUT      http://hapi.fhir.org/baseR4/Patient/123  +  FHIR Resource    # ❗ UpSert
  DELETE   http://hapi.fhir.org/baseR4/Patient/123                      # ❗ Soft ("logical") delete
```

#### FHIR Search

- ❗CASE SENSITIVE ❗
- ❗Search params are optional for implementation by the server, but if implemented, they MUST be supported for all resources.❗

```sh
  GET     http://hapi.fhir.org/baseR4/Patient
  GET     http://hapi.fhir.org/baseR4/Patient?name=Smith
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=gt1970
```

![where to find search params in docs](image.png)

There's a thing called "expression" that is actually a path to the element in the resource, e.g. `Patient.name` or `Observation.code.coding`.

There're also types associated with the search parameters, but they are not the same as FHIR data types.
They explain the semantics of them.

#### `string`

Left matching and case insensitive by default.

String search parameters support modifiers, e.g. `:exact` and `:contains`.

```sh
  GET     http://hapi.fhir.org/baseR4/Patient?name=smith
  GET     http://hapi.fhir.org/baseR4/Patient?name:exact=Smith
  GET     http://hapi.fhir.org/baseR4/Patient?name:contains=mit
```

#### `token`

Used with `identifier`, `code`, `Coding`, etc.

```sh
  GET     http://hapi.fhir.org/baseR4/Observation?code=718-7
  GET     http://hapi.fhir.org/baseR4/Observation?code=http://loinc.org|718-7

  GET     http://hapi.fhir.org/baseR4/Patient?identifier=http://foo|1234
  GET     http://hapi.fhir.org/baseR4/Patient?identifier=1234
  GET     http://hapi.fhir.org/baseR4/Patient?identifier=http://foo|
```

#### `date`

Dates are inclusive ranges.

```sh
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=2020
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=2020-10-10
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=gt2020
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=ge2020
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=lt2000-01-01
  GET     http://hapi.fhir.org/baseR4/Patient?birthdate=le2000-01-01T12:12:00Z
```
#### URI

```sh
  GET     http://hapi.fhir.org/baseR4/CodeSystem?url=http://mycodesystem.org/1234
```

#### Reference

```sh
  GET     http://hapi.fhir.org/baseR4/Observation?subject=Patient/123
  GET     http://hapi.fhir.org/baseR4/Observation?subject=http://hapi.fhir.org/baseR4/Patient/123
```

#### Reference chaining

```sh
  GET     http://hapi.fhir.org/baseR4/Observation?subject:Patient.name=Smith
#                                                 ^       ^      ^^^^^ 
#
```

## Implementation Guide

FHIR specification is expected to be a base platform for interoperability.

It's not specific enough to truly be "plug and play" for real world use cases.
- Almost nothing is mandatory.
- Different vocabularies and code systems are used in different places.
- Workflows are different everywhere.

As a result, FHIR is extremely loose and flexible.
But it's very difficult in terms of interoperability.

IG = Implementation Guide

Mini-specification that constraints FHIR spec for a specific use.

- Simplifier / Forge
- Trifolia
- FHIR IG Publisher

#### Argonaut Project

- Collaboration between 50+ organizations to develop a FHIR Implementation Guid for EMR App APIs.
- Outcome has been the US Code Implementation Guide.
- US Core is now being used as the basis for various national EHR IGs.

#### Carin Alliance

Carin = Creating Access to Real-time Information Now through Consumer-Directed Exchange

Carin Alliance is building a set of technical and policy frameworks to enable "Consumer Directed Exchange" of data.

"Blue Button" IG

#### Gravity Project

Gravity Project is building a framework for the meaningful incorporation and extraction of Social Determinants of Health (SDOH) data into EHRs.

#### International Patient Summary (IPS) IG

Project that aims to create a meaningful summary of individual's health that can be exchanged across political borders.

![IPS](image-1.png)
