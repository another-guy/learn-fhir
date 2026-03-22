# FHIR Learning Plan for EHR Integration Engineers

> **Goal:** Go from "I used FHIR once but forgot most of it" to solid working proficiency in ~6 weeks  
> **Time commitment:** ~5–7 hours/week  
> **Tailored for:** Full-stack developer (TypeScript/Node.js/C#) joining an EHR integration team

---

## How This Plan Is Structured

Think of FHIR like learning a new language for an API you already understand. You know REST, JSON, OAuth — FHIR just adds a healthcare-specific vocabulary and grammar on top. The plan is layered:

1. **Weeks 1–2:** Rebuild the mental model (what FHIR is, why it exists, core resources)
2. **Weeks 3–4:** Go hands-on (spin up a FHIR server, query it, write code)
3. **Weeks 5–6:** Specialize for your role (SMART on FHIR, EHR-specific APIs, profiling)
4. **Ongoing:** Deepen + optionally certify

---

## Week 1 — The Big Picture & Core Concepts

**Goal:** Understand what FHIR is, why it replaced older standards, and how its data model works.

### Watch First (2–3 hours)

| Resource                                                                      | Why It's Good                                                                                                                                                 | Link                                                                             |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ✅ **James Agnew — "Intro to FHIR"** (YouTube, ~1hr)                           | The single most recommended FHIR intro for developers. James is the creator of HAPI FHIR (the most widely used open-source FHIR server). Technical, no fluff. | [youtube.com/watch?v=YbQcJj1GqH0](https://www.youtube.com/watch?v=YbQcJj1GqH0)   |
| **Georgia Tech — "Health Informatics on FHIR"** (Coursera/edX, Module 2 only) | Free. Gives you the *why* — the US regulatory landscape (21st Century Cures Act, ONC mandates) that makes FHIR non-optional. Useful context for your work.    | [classcentral.com/course/fhir-476](https://www.classcentral.com/course/fhir-476) |

### Read (2–3 hours)

| Resource                             | What to Focus On                                                                                                                                                                                                                                                                                  |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FHIR R4 Specification — Overview** | Read the "Summary" and "Developer's Introduction" pages. Think of the FHIR spec as the MDN docs for healthcare APIs. You don't memorize it — you learn to navigate it.                                                                                                                            |
|                                      | [hl7.org/fhir/overview.html](https://www.hl7.org/fhir/overview.html)                                                                                                                                                                                                                              |
|                                      | [hl7.org/fhir/overview-dev.html](https://www.hl7.org/fhir/overview-dev.html)                                                                                                                                                                                                                      |
| **FHIR Resource List**               | Scan the full list. You don't need to know them all — focus on the "big 10" that you'll encounter constantly in EHR integrations: `Patient`, `Practitioner`, `Organization`, `Encounter`, `Condition`, `Observation`, `MedicationRequest`, `AllergyIntolerance`, `Procedure`, `DiagnosticReport`. |
|                                      | [hl7.org/fhir/resourcelist.html](https://www.hl7.org/fhir/resourcelist.html)                                                                                                                                                                                                                      |

### Key Concepts to Nail This Week

- **Resources** = the "models" of FHIR. Like database tables, but standardized across all healthcare systems. Each resource has a defined JSON/XML structure.
- **References** = how resources link to each other (think foreign keys). A `Condition` references a `Patient`, an `Encounter` references a `Practitioner`, etc.
- **Bundles** = a container that holds multiple resources (like a response envelope). Two key types: `searchset` (query results) and `transaction` (batch writes).
- **Data Types** = FHIR has its own type system (CodeableConcept, HumanName, Address, Period, etc.). Understanding these is like understanding TypeScript's built-in utility types — you'll use them everywhere.
- **REST paradigm** = FHIR maps directly to standard REST: `GET /Patient/123`, `POST /Patient`, `PUT /Patient/123`, `DELETE /Patient/123`. If you know REST, you know 60% of FHIR interactions already.

---

## Week 2 — Search, Terminology & Data Exchange Patterns

**Goal:** Understand how to query FHIR servers and how medical coding systems work.

### Watch / Course (3–4 hours)

| Resource                                                      | Details                                                                                                                                                                             |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Udemy — "HL7 FHIR Mastery: A Course for Newbies and Pros"** | ~$15–20 on sale. Built by a developer, for developers. Focuses on navigating the spec efficiently and covers search in depth. The best structured Udemy option for your background. |
|                                                               | [udemy.com/course/hl7-fhir-mastery...](https://www.udemy.com/course/hl7-fhir-mastery-a-course-for-newbies-and-pros/)                                                                |

### Read (2–3 hours)

| Topic           | Resource                                                                                                                                                                                                                |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **FHIR Search** | The search mechanism is FHIR's superpower and its most complex area. Read the spec page and Darren Devitt's 19-query tutorial from DevDays 2025.                                                                        |
|                 | [hl7.org/fhir/search.html](https://www.hl7.org/fhir/search.html)                                                                                                                                                        |
|                 | [darrendevitt.com/devdays-search-tutorial](https://darrendevitt.com/devdays-search-tutorial/)                                                                                                                           |
| **Terminology** | Understand `CodeableConcept`, and the major code systems: SNOMED CT, LOINC, ICD-10, RxNorm, CPT. You don't need to memorize codes — just know which system is used for what (diagnoses, labs, medications, procedures). |
|                 | [hl7.org/fhir/terminologies.html](https://www.hl7.org/fhir/terminologies.html)                                                                                                                                          |
| **US Core**     | The US Core Implementation Guide defines the *minimum* data any US EHR must expose via FHIR. This is the contract your integrations will actually target.                                                               |
|                 | [hl7.org/fhir/us/core/](https://www.hl7.org/fhir/us/core/)                                                                                                                                                              |

### Key Concepts to Nail This Week

- **Search parameters** = query string params on GET requests. `GET /Patient?name=Smith&birthdate=1990-01-01`. Chaining: `GET /Observation?patient.name=Smith`. Includes: `GET /Patient?_include=Patient:general-practitioner`.
- **_revinclude / _include** = FHIR's version of SQL JOINs. Essential for pulling related resources in one call.
- **Paging** = FHIR uses link-based pagination (like GitHub's API). The Bundle contains `next`/`previous` links.
- **CodeableConcept** = the most important data type. It's like a tagged union — a code from a standard system (e.g., SNOMED) plus a human-readable display text. Almost every clinical data point uses this.

---

## Week 3 — Hands-On: Spin Up a FHIR Server & Query It

**Goal:** Get your hands dirty. No amount of reading replaces actually sending requests to a FHIR server.

### Setup (~2 hours)

Follow the "7 Steps to FHIR for Developers" guide by Darren Devitt — it's the most efficient developer-oriented walkthrough:

1. **Spin up HAPI FHIR server locally** via Docker:
   ```bash
   docker run -p 8080:8080 hapiproject/hapi:latest
   ```
   HAPI is the gold-standard open-source FHIR server (Java-based, but you just run the container). Your server will be at `http://localhost:8080/fhir/`.

2. **Use Postman (or Insomnia/HTTPie)** to POST a Patient Bundle. Darren provides sample data.

3. **Load synthetic patient data** — Use Synthea-generated bundles (1,000 realistic patients with full medical histories):
   - [darrendevitt.com/fhir-patient-test-data](https://darrendevitt.com/fhir-patient-test-data/)
   - Or generate your own: [github.com/synthetichealth/synthea](https://github.com/synthetichealth/synthea)

4. **Explore with Vanya** — A FHIR resource browser (like a DB client but for FHIR):
   - [vanyalabs.com](https://vanyalabs.com)

Full guide: [darrendevitt.com/7-steps-to-fhir-for-developers-2](https://darrendevitt.com/7-steps-to-fhir-for-developers-2/)

### Practice Exercises (~3 hours)

Using Postman or curl against your local HAPI server:

1. Create a Patient resource (POST)
2. Search for patients by name, birthdate, identifier
3. Create an Observation linked to that patient
4. Use `_include` to fetch a Patient and all their Conditions in one call
5. Use `_revinclude` to fetch a Patient and all Observations pointing to them
6. Create a Transaction Bundle that creates a Patient + Encounter + Condition atomically
7. Try chained search: find all Observations where the patient's name is "Smith"

### Alternative: Public FHIR Sandboxes (no Docker needed)

| Sandbox           | URL                                                  |
| ----------------- | ---------------------------------------------------- |
| HAPI FHIR Public  | [hapi.fhir.org](https://hapi.fhir.org/)              |
| SMART Health IT   | [r4.smarthealthit.org](https://r4.smarthealthit.org) |
| Google Cloud FHIR | See Google's Open Health Stack docs                  |

---

## Week 4 — Code It: FHIR Client Libraries in TypeScript/Node.js

**Goal:** Move from Postman to actual code. Build a small integration.

### Libraries to Know

| Library              | Use Case                                                                                           | Link                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **fhirclient** (npm) | The official SMART on FHIR JS/TS client. Works in browser and Node.js. Handles OAuth launch flow.  | [npmjs.com/package/fhirclient](https://www.npmjs.com/package/fhirclient)               |
| **@types/fhir**      | TypeScript type definitions for FHIR R4 resources. Gives you autocomplete for every resource type. | `npm install @types/fhir`                                                              |
| **fhir-kit-client**  | A lightweight alternative FHIR client for Node.js. Simpler API if you don't need SMART launch.     | [github.com/Vermonster/fhir-kit-client](https://github.com/Vermonster/fhir-kit-client) |

### Mini-Project (~4 hours)

Build a small Node.js/TypeScript app that:

1. Connects to your local HAPI FHIR server (or a public sandbox)
2. Searches for all patients with a given condition (e.g., diabetes — SNOMED code 73211009)
3. For each patient, fetches their recent lab observations (e.g., HbA1c — LOINC code 4548-4)
4. Outputs a simple report (console or JSON file)

This exercise forces you to use search, references, chaining, CodeableConcept parsing, and Bundle navigation — all the fundamentals.

### Read

| Resource                            | Why                                                                                                           |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **SMART on FHIR JS Client Docs**    | Official docs with browser and Node.js examples, including TypeScript + React examples.                       |
|                                     | [docs.smarthealthit.org/client-js](http://docs.smarthealthit.org/client-js/)                                  |
| **FHIR SDKs list by Darren Devitt** | Overview of SDKs across languages (JS, C#, Python, Java).                                                     |
|                                     | [darrendevitt.com/fhir-sdks-c-java-python-php-etc](https://darrendevitt.com/fhir-sdks-c-java-python-php-etc/) |

---

## Week 5 — SMART on FHIR & EHR Launch Flows

**Goal:** Understand how apps integrate with actual EHR systems (Epic, Cerner/Oracle Health, etc.).

### The Analogy

SMART on FHIR is to EHRs what OAuth + OpenID Connect is to "Sign in with Google." It's a standardized way for third-party apps to:
- Launch from *inside* an EHR (like an embedded iframe)
- Authenticate via the EHR's identity provider
- Get scoped access to a patient's data

There are two launch modes:
- **EHR Launch** — the EHR opens your app and passes context (which patient, which practitioner)
- **Standalone Launch** — your app opens independently and the user logs in via the EHR

### Watch / Read (3–4 hours)

| Resource                    | Details                                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------------------- |
| **SMART App Launch IG**     | The actual specification. Read "App Launch Framework" section.                                          |
|                             | [hl7.org/fhir/smart-app-launch](https://www.hl7.org/fhir/smart-app-launch/)                             |
| **SMART on FHIR Tutorials** | Official browser-based and Node.js tutorials from smarthealthit.org.                                    |
|                             | [docs.smarthealthit.org/tutorials/javascript](https://docs.smarthealthit.org/tutorials/javascript/)     |
| **Cerner SMART Tutorial**   | Step-by-step guide to building and registering a SMART app with Oracle Health (Cerner).                 |
|                             | [engineering.cerner.com/smart-on-fhir-tutorial](https://engineering.cerner.com/smart-on-fhir-tutorial/) |

### Hands-On (~2 hours)

1. Use the **SMART App Launcher** to simulate an EHR launch without needing a real EHR:
   - [launch.smarthealthit.org](https://launch.smarthealthit.org/)
2. Build a minimal SMART app (even just a single HTML page) that:
   - Handles the OAuth redirect flow
   - Reads the current patient's name and conditions
   - Displays them on screen

### Key Concepts

- **Scopes** = what data your app can access. Examples: `patient/Observation.read`, `user/Patient.read`, `launch/patient`.
- **FHIR Capability Statement** = the "OpenAPI spec" of a FHIR server. Tells you what resources and operations the server supports. `GET /metadata`.
- **Backend Services** = server-to-server auth using signed JWTs (no user interaction). Critical for batch integrations and data pipelines.

---

## Week 6 — Profiling, Implementation Guides & Real-World Patterns

**Goal:** Understand how FHIR gets customized for specific use cases, and learn patterns you'll encounter on your team.

### Read (3–4 hours)

| Topic                              | Resource                                                                                                                                                                            |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Profiling**                      | Profiles constrain base FHIR resources for specific use cases. Like TypeScript interfaces extending a base type — you narrow what's required, what's allowed, and what's forbidden. |
|                                    | [hl7.org/fhir/profiling.html](https://www.hl7.org/fhir/profiling.html)                                                                                                              |
| **US Core IG (deeper dive)**       | Now read it more carefully — pay attention to required fields (`MustSupport`), search parameters each server must implement, and the Capability Statement requirements.             |
|                                    | [hl7.org/fhir/us/core/](https://www.hl7.org/fhir/us/core/)                                                                                                                          |
| **Da Vinci Implementation Guides** | If your work involves value-based care or payer-provider data exchange, Da Vinci IGs are likely relevant. Skim the overview.                                                        |
|                                    | [hl7.org/fhir/us/davinci-alerts](http://hl7.org/fhir/us/davinci-alerts/)                                                                                                            |
| **Bulk Data Access**               | For large-scale data export (e.g., nightly dumps of patient panels). Uses an async pattern with polling.                                                                            |
|                                    | [hl7.org/fhir/uv/bulkdata](https://hl7.org/fhir/uv/bulkdata/)                                                                                                                       |

### Real-World Integration Patterns

These are the patterns you'll encounter most on an EHR integration team:

1. **CDS Hooks** — Clinical Decision Support hooks that fire inside an EHR workflow (e.g., alert when prescribing a drug interaction). [cds-hooks.hl7.org](https://cds-hooks.hl7.org/)
2. **Subscriptions** — FHIR R4B/R5 event-driven notifications (like webhooks). When a new lab result arrives, your service gets notified.
3. **Operations** — Custom endpoints beyond CRUD. Example: `$everything` on a Patient returns their complete record. `$validate` checks a resource against a profile.
4. **Contained Resources** — Resources embedded inside other resources (like inline objects vs. referenced IDs). Know when to use them vs. standalone references.

---

## Ongoing — Deepen & Optionally Certify

### Optional Certification

The **HL7 FHIR Foundational Implementer** certification is the industry-recognized credential. It replaced the older R4 Proficiency exam in 2024.

| Detail                   | Info                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| Format                   | 75 multiple-choice questions, 2 hours                                                                                                 |
| Passing score            | 70%                                                                                                                                   |
| Cost                     | ~$500–$3,000 depending on path                                                                                                        |
| Recommended prep         | 6 months of FHIR experience + HL7's Exam Prep course                                                                                  |
| Exam Prep Course         | Starts March 5, 2026 — [hl7.org/training/fhir-foundational-prep.cfm](https://www.hl7.org/training/fhir-foundational-prep.cfm)         |
| FHIR Fundamentals Course | 4-week workshop, starts March 26, 2026 — [hl7.org/training/fhir-fundamentals.cfm](https://www.hl7.org/training/fhir-fundamentals.cfm) |

> **Worth it?** If your employer pays, absolutely. The HL7 FHIR Fundamentals course (4 weeks, instructor-led, ~$500–800) is widely considered the best structured course and feeds directly into the certification. Multiple certification holders specifically recommend it as the highest-ROI preparation.

### Community & Continued Learning

| Resource                         | Link                                                                                          |
| -------------------------------- | --------------------------------------------------------------------------------------------- |
| **FHIR Chat (Zulip)**            | The main community forum. Incredibly active, actual spec authors answer questions.            | [chat.fhir.org](https://chat.fhir.org/)                        |
| **HL7 FHIR Connectathons**       | Hackathon-style events held 3x/year. Great for hands-on practice.                             | [hl7.org/events](https://www.hl7.org/events/)                  |
| **FHIR DevDays**                 | The premier FHIR conference. Past recordings on YouTube.                                      | [devdays.com](https://www.devdays.com/)                        |
| **Brian K. Fung — OpenClinTech** | YouTube channel from a Verily engineer who passed both FHIR certs. Free concept walkthroughs. | [YouTube: OpenClinTech](https://www.youtube.com/@OpenClinTech) |
| **r/healthIT**                   | Reddit community for healthcare IT professionals.                                             | [reddit.com/r/healthIT](https://www.reddit.com/r/healthIT/)    |

### Paid Courses — Worth-It Tier List

| Course                                     | Cost      | Verdict                                                                                                                 |
| ------------------------------------------ | --------- | ----------------------------------------------------------------------------------------------------------------------- |
| **HL7 FHIR Fundamentals** (hl7.org)        | ~$500–800 | **Best ROI.** 4-week instructor-led, hands-on, counts toward certification. Ask your employer to cover it.              |
| **Firely FHIR Training** (fire.ly)         | ~$1,600   | Great if you need .NET SDK skills or deep profiling knowledge. 50% hands-on exercises.                                  |
| **Udemy — HL7 FHIR Mastery**               | ~$15–20   | Best budget option. Developer-oriented, well-structured for self-study.                                                 |
| **Smile Digital Health — FHIR Essentials** | Free      | 14 modules, self-directed. Made by the HAPI FHIR maintainers. Good supplement.                                          |
| **Medblocks FHIR Bootcamp**                | Paid      | 10-week cohort, builds 5 real apps including SMART on Epic/Cerner. Worth considering for structured project-based path. |

### Azure-Specific Resource

Since you work with Azure, Microsoft has a free learning module on the **Azure Health Data Services FHIR service**:

- [learn.microsoft.com — Work with health data and the FHIR service](https://learn.microsoft.com/en-us/training/modules/health-data-fast-healthcare-interoperability-resources/)

---

## Quick Reference — Essential Bookmarks

| What                      | URL                                                                              |
| ------------------------- | -------------------------------------------------------------------------------- |
| FHIR R4 Spec (your bible) | [hl7.org/fhir/](https://www.hl7.org/fhir/)                                       |
| Resource Index            | [hl7.org/fhir/resourcelist.html](https://www.hl7.org/fhir/resourcelist.html)     |
| Search Spec               | [hl7.org/fhir/search.html](https://www.hl7.org/fhir/search.html)                 |
| US Core IG                | [hl7.org/fhir/us/core/](https://www.hl7.org/fhir/us/core/)                       |
| SMART App Launch          | [hl7.org/fhir/smart-app-launch/](https://www.hl7.org/fhir/smart-app-launch/)     |
| SMART JS Client           | [docs.smarthealthit.org/client-js/](http://docs.smarthealthit.org/client-js/)    |
| HAPI FHIR Server          | [hapifhir.io](https://hapifhir.io/)                                              |
| Public Test Server        | [hapi.fhir.org](https://hapi.fhir.org/)                                          |
| SMART Launcher            | [launch.smarthealthit.org](https://launch.smarthealthit.org/)                    |
| FHIR Chat                 | [chat.fhir.org](https://chat.fhir.org/)                                          |
| Synthea (test data)       | [github.com/synthetichealth/synthea](https://github.com/synthetichealth/synthea) |

---

*Plan created March 2026. Check hl7.org for the latest course schedules and certification info.*
