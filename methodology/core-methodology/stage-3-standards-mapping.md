---
title: Stage 3 — Standards & Ecosystem Mapping
description: How the Smart Cities SIG assesses which standards ecosystems can supply each semantic capability, and coordinates their contributions.
layout: doc
---

# {{ $doc.title }}

## Introduction

Stage 3 coordinates how the [semantic capabilities](/methodology/core-methodology/stage-2-semantic-capabilities.md) identified in Stage 2 may be realized across standards organizations, Smart Data Models ecosystems, and interoperability initiatives. The Digital Twin is the consumer of the methodology's output, not an ecosystem assessed here; its acceptance check is part of [Stage 4](/methodology/core-methodology/stage-4-smart-data-models-realization.md#checking-digital-twin-consumption).

At this stage, operational meaning has already been captured and the semantic capabilities are defined. The objective is not to force a single implementation model or define a centralized architecture, but to:
- assess which ecosystems can supply each capability,
- find candidate Smart Data Models and OMA objects for each Service Domain,
- record the gaps,
- and coordinate ecosystem contributions, leaving the decision on which ecosystem realizes each capability to Stage 4.

**Input:** the classified properties and their trustworthiness conditions from [Stage 2](/methodology/core-methodology/stage-2-semantic-capabilities.md), the entity types of the [Stage 1](/methodology/core-methodology/stage-1-operational-meaning.md#entity-sketch) entity sketch, and the municipality operational questions in each Service Profile.
**Output:** an ecosystem assessment report per ecosystem; [candidate](/methodology/glossary.md#candidate) Smart Data Models for the entity types; candidate OMA objects for the classified properties; the entity types for which no Smart Data Model fits; and the gaps found — the input to [Stage 4 — Smart Data Models Realization](/methodology/core-methodology/stage-4-smart-data-models-realization.md).

For the SIG's role and the methodology as a whole, see the [Methodology Overview](/methodology/core-methodology/methodology-overview.md).

---

# Purpose of Stage 3

Stage 3 exists to answer the following questions:

- Which ecosystem participants can contribute realization mechanisms?
- Which standards or interoperability assets already exist?
- What semantic gaps remain unresolved?
- Which Smart Data Models and OMA objects are candidates for the entity types and properties of each Service Domain?
- Can each ecosystem carry each capability consistently?
- How can semantic consistency be preserved across ecosystem contributions?

---

# Why Ecosystem Coordination Matters

A single municipality use case may involve IoT devices, operational platforms, semantic integration layers, Digital Twin systems, interoperability standards, and multiple organizational stakeholders. No single standards organization or ecosystem usually owns all these layers, so municipality operational meaning, semantic interoperability concerns, and ecosystem realization approaches have to be analyzed and aligned jointly.

---

# Ecosystem Collaboration Model

Different ecosystem participants contribute different forms of expertise. Only some of them are assessed with the Semantic Capability Assessment Framework; the others contribute without an assessment report.

| Participant | Example Contributions | Role in Stage 3 |
|---|---|---|
| Municipalities | Operational needs, pain points, service objectives | Source of operational meaning |
| OMA / LwM2M contributors | Device interoperability standards and objects | Assessed |
| Smart Data Model ecosystems | Semantic integration structures and practices | Assessed |
| FIWARE | Smart Data Model practices | Contributor |
| Universities | Semantic analysis and research support | Contributor |
| Vendors | Operational implementation realities | Contributor |
| Other SDOs and alliances | Domain-specific interoperability assets | Contributor; may be assessed later |

---

# Assessing Ecosystems

Each ecosystem is assessed with the [Semantic Capability Assessment Framework](/methodology/assessment-frameworks/semantic-capability-assessment.md) (SCAF), which asks the same questions of every ecosystem for every semantic capability. Each ecosystem's answers are recorded in its own assessment report, listed in the SCAF's [Ecosystem Assessments](/methodology/assessment-frameworks/semantic-capability-assessment.md#ecosystem-assessments) table.

```mermaid
%%{init: {'flowchart': {'curve': 'linear', 'htmlLabels': true, 'wrappingWidth': 220}}}%%
flowchart TD
    A["Stage 2<br/>Semantic Capabilities"] --> B["Semantic Capability<br/>Assessment Framework"]
    P["Service Profile<br/>Municipality Questions"] --> B
    B --> C["OMA LwM2M<br/>Assessment"]
    B --> D["Smart Data Models<br/>Assessment"]
    C --> E["Stage 4<br/>Smart Data Models Realization"]
    D --> E
```

Assessment activities typically include identifying compatible interoperability assets, identifying semantic gaps, evaluating contextual metadata requirements, identifying validation implications, and assessing interoperability consistency.

## Finding Candidate Models and Objects

For each Service Domain, the assessments also look for concrete candidates:
- **Smart Data Models** whose entity types correspond to the entity types in the Stage 1 [entity sketch](/methodology/core-methodology/stage-1-operational-meaning.md#entity-sketch). Properties a model defines but the municipality did not mention go back to Stage 1 as questions for the municipality; properties the municipality needs but no model defines are recorded as gaps. When no model corresponds to an entity type at all, the entity type is recorded as a candidate for a new Smart Data Model; it is neither dropped nor forced into a model that describes something else.
- **OMA objects** that can supply each observable property under the trustworthiness conditions identified in Stage 2. When no object meets a condition, the condition is re-checked in Stage 2 before it is recorded as a gap.

A candidate is not yet a mapping. Checking that the OMA objects can feed the Smart Data Models, and refining the models where they cannot, is Stage 4.

Bringing the assessment results together, and mapping each Service Domain onto Smart Data Models and ontologies, is the work of [Stage 4](/methodology/core-methodology/stage-4-smart-data-models-realization.md).

---
# Example of mapping from OMA to SmartDataModels

<figure>
    <img src="../../public/images/Extending-SDM-OMA.png" alt="Extending a Smart Data Model with OMA LwM2M objects: OMA objects 3303 Temperature, 5700 Sensor Value, 5701 Sensor Units, the LwM2M Observation timestamp and the LwM2M Registration endpoint feed the temperature property (value, unit, observedAt, observedBy) of an extended ServiceZone entity type, which inherits type, id, name and location from the base Smart Data Models entity type, shown with example instance values for Plaza de España, Madrid">
    <figcaption><i>Figure — Extending a Smart Data Model entity type with OMA LwM2M objects</i></figcaption>
</figure>

## Reading the Example

The municipality wants to know the temperature at a public space: the Plaza de España service zone in Madrid. The figure shows how that need is met by taking a city model that already exists, adding temperature to it, and filling the new property with readings from a sensor.

The figure has three parts.

- **Base Entity Type (right).** An existing Smart Data Model for a service zone already defines the zone's `type`, `id`, `name` and `location`. The city does not redefine these properties; the extended model inherits them, as the dotted arrows from the right show.
- **OMA LwM2M Objects (left).** These describe what the sensor reports, in the OMA LwM2M standard for devices: object 3303 Temperature, with resource 5700 for the measured value and resource 5701 for its units, together with the time of the observation and the endpoint the device registered with.
- **Extended Entity Type (centre).** The resulting Smart Data Model keeps the inherited properties and adds one new property, `temperature`, whose content comes from the OMA objects, as the dotted arrows from the left show.

The boxes beside the extended entity type hold example values: together they form one instance of the extended model, a single ServiceZone as it would appear in the city's data. The table lists where each part of the new property comes from.

| OMA source | Property in the extended model | Example value |
|---|---|---|
| 3303 Temperature | `temperature` | — |
| 5700 Sensor Value | `temperature.value` | 17 |
| 5701 Sensor Units | `temperature.unit` | CEL (degrees Celsius) |
| LwM2M Observation | `temperature.observedAt` | 2026-11-25T11:00:00Z |
| LwM2M Registration | `temperature.observedBy` | https://…/Device:sensor-01 |

### The Measurement Belongs to the Place, Not the Device

The temperature describes the service zone, so it is recorded on the service zone. The sensor appears only as the source of the reading, in `observedBy`. If the sensor is replaced, the service zone keeps its identity and its history; only the source of new readings changes. This keeps the way the city represents its places and assets separate from the way it manages its devices.

### Details That Travel With the Reading

A temperature of 17 means little on its own: a reader also needs its unit, when it was measured and what measured it. NGSI-LD, the information model behind Smart Data Models, allows a property to carry properties of its own. The figure groups the value, unit, observation time and observing device inside the `temperature` box for this reason: they belong to that one reading, not to the service zone as a whole.

### Not a One-to-One Mapping

One device or OMA object can supply information to several city entities, and one city entity can draw information from several devices. A real use case may extend the same model with several observed properties, such as temperature, air pollution and crowding, each fed by different OMA objects or devices.

### Where This Fits in the Methodology

Stage 3 identifies the candidates shown here: a Smart Data Model whose entity type matches the municipality's service zone, and OMA objects that can supply the temperature. Confirming that the objects can feed the model, and extending the model where it falls short, as in this example, is the work of [Stage 4](/methodology/core-methodology/stage-4-smart-data-models-realization.md).

---
# Validation and Interoperability Considerations

Stage 3 validates each ecosystem on its own: whether it can carry each capability consistently, considering semantic consistency, contextual completeness, measurement comparability, and provenance integrity.

The end-to-end validation — whether operational meaning survived realization, and whether a Digital Twin consuming the Smart City Profile can answer the municipality operational questions — belongs to [Stage 4](/methodology/core-methodology/stage-4-smart-data-models-realization.md#checking-digital-twin-consumption). Validation approaches may evolve through ecosystem collaboration and implementation experience.

---

# Common Stage 3 Pitfalls

## Semantic Drift
Ecosystem realization approaches must preserve the operational meaning identified during earlier stages.

## Platform-Centric Thinking
The methodology should remain interoperability-oriented rather than tied to a single platform or ecosystem implementation.

## Ignoring Municipality Intent
Ecosystem realization must remain aligned with the original municipality operational objectives.

Premature architecture lock-in and over-standardization are covered by [Meaning Before Standards](/methodology/core-methodology/methodology-overview.md#meaning-before-standards).

---

# Public Street Lighting Example

The [Public Street Lighting walkthrough](/profiles/lighting/public-lighting-walkthrough.md) (section *Stage 3 — Standards & Ecosystem Mapping*) shows this stage in practice, and the [OMA Semantic Capability Assessment](/methodology/assessment-frameworks/oma-capability-assessment.md) records the detailed OMA findings for Public Lighting.
