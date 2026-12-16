---
title: Release Planning
description:
layout: web
---

# {{ $doc.title }}

This roadmap covers the joint position paper on how the [SIG methodology](/methodology/core-methodology/methodology-overview.md) can support open municipal procurement and semantic interoperability. The paper links municipal operational needs, device and object catalogs, data semantics, standards-based interoperability and open procurement practices. Its aim is to help municipalities specify interoperable solutions and avoid vendor lock-in.

The paper must be ready by **1 March 2027**, so that it can be presented at the semantic interoperability workshop near Paris in the first week of March 2027. The scope, authorship, review process and publication arrangements are still open. The candidate co-authors are Madrid, OMA, FIWARE and AIOTI. These points will be decided at the SIG meeting on 20 January 2027.

```mermaid
gantt
    title Joint Position Paper — Open Municipal Procurement and Semantic Interoperability
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b

    section Joint Position Paper
    Intro meeting with AIOTI semantic interoperability group :a1, 2027-01-08, 2027-01-16
    Delivery plan agreed (SIG meeting)        :milestone, m1, 2027-01-20, 0d
    Scope, outline and authorship             :a2, 2027-01-20, 2027-01-31
    Drafting                                  :a3, 2027-02-01, 2027-02-17
    SIG review                                :a4, 2027-02-18, 2027-02-24
    Final edits                               :a5, 2027-02-25, 2027-02-28
    Paper ready                               :milestone, m2, 2027-03-01, 0d
```

### Key Milestones

<table>
  <caption><strong>Key Milestones</strong></caption>
  <thead>
    <tr>
      <th>Milestone</th>
      <th>Date</th>
      <th>Outcome</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>AIOTI introductory meeting</td>
      <td>Mid-January 2027</td>
      <td>Start the collaboration with the AIOTI semantic interoperability group and get expert feedback on the SIG's semantic approach.</td>
    </tr>
    <tr>
      <td>Delivery plan agreed</td>
      <td>20 January 2027</td>
      <td>Agree the paper's scope, outline, authorship and review process at the SIG meeting.</td>
    </tr>
    <tr>
      <td>Draft complete</td>
      <td>17 February 2027</td>
      <td>Full draft ready for SIG review.</td>
    </tr>
    <tr>
      <td>Paper ready</td>
      <td>1 March 2027</td>
      <td>Final version ready to present at the semantic interoperability workshop near Paris (first week of March 2027).</td>
    </tr>
  </tbody>
</table>

The group also discussed later opportunities in 2027: AIOTI events, smart city events in the second half of the year, and a possible municipal pilot. None of these is committed yet.

## Status (31 October 2026)

What has been built so far and what is still missing, stage by stage. This table is updated as the work progresses.

| Stage | Built so far | Still missing |
|---|---|---|
| 1 — Operational Meaning | [Stage 1 method](/methodology/core-methodology/stage-1-operational-meaning.md) and [worksheet](/methodology/core-methodology/methodology-worksheet.md); Stage 1 sections in the [lighting](/profiles/lighting/public-lighting-walkthrough.md) and [water](/profiles/water/public-watering-walkthrough.md) walkthroughs; Madrid workshops held | User stories and entity sketches in the walkthroughs, from the Madrid workshop output; the user-story pattern |
| 2 — Semantic Capabilities | The [14 semantic capabilities](/methodology/core-methodology/stage-2-semantic-capabilities.md) in 4 categories; municipality questions for [lighting](/profiles/lighting/municipality-questions.md) and [water](/profiles/water/municipality-questions.md) | The group decision on how Operational Semantics applies to the entity sketch |
| 3 — Standards & Ecosystem Mapping | The [assessment framework](/methodology/assessment-frameworks/semantic-capability-assessment.md); the [OMA assessment](/methodology/assessment-frameworks/oma-capability-assessment.md) and [registry classification](/methodology/assessment-frameworks/oma-registry-capability-classification.md); the [Smart Data Models assessment](/methodology/assessment-frameworks/sdm-capability-assessment.md) | A Smart Data Models assessment as detailed as the OMA one; assessments of other standards organizations |
| 4 — Smart Data Models Realization | The [Stage 4 method](/methodology/core-methodology/stage-4-smart-data-models-realization.md) (draft); early OMA – Smart Data Models mappings for [lighting](/profiles/lighting/mappings/oma-smart-data-models-mapping-lighting.md) and [water](/profiles/water/mappings/oma-smart-data-models-mapping-water.md) | Answers to the Stage 4 open questions; the Smart City Profile for each Service Domain |
| Proof of Concept | — | Everything: planned for Phase 6 |
