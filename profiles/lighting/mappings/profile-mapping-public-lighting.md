---
title: OMA Semantic Capability Assessment for Digital Twin Interoperability
description: >
  An evidence-based assessment of the information that OMA LwM2M Objects
  and Resources contribute to Smart Data Models and Digital Twins supporting
  municipality operational objectives.
layout: doc
---

# {{ $doc.title }}

## Purpose

This report assesses the minimum semantic information that OMA LwM2M devices and edge controllers need to provide so that their information can be integrated into Smart Data Models without losing operational meaning.

The final municipality operational questions are answered by a Digital Twin, not by an individual LwM2M Object. The intended information chain is:

```text
Municipality Operational Question
                │
                ▼
Required Operational Information
                │
                ▼
OMA Device and Edge Contribution
                │
                ▼
LwM2M Objects and Resources
                │
                ▼
Smart Data Model Mapping and Enrichment
                │
                ▼
Digital Twin Interpretation
                │
                ▼
Municipality Operational Answer
```

OMA is therefore not expected to represent all municipality context or answer municipality questions independently. OMA is expected to provide explicit, interoperable telemetry, locally required configuration, and device-level metadata and relationships. Smart Data Models add municipality context and preserve the OMA contribution for use by Digital Twins.

---

# Assessment Baseline and Scope

This report uses the following source revisions:

- Smart Cities SIG semantic framework branch: `smartcities-sig/assesment-framework`
- OMA LwM2M Registry branch: `lwm2m-registry/prod`

The assessment is currently limited to:

- Public Lighting

Only current Object definitions in the root of the [LwM2M Registry](https://github.com/OpenMobileAlliance/lwm2m-registry) are assessed. Definitions in `version_history` are excluded. A Resource is treated as reusable only when it is present in [`Common.xml`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/Common.xml).

The following Object Source classifications are used:

- **Source 0** - Object defined by OMA.
- **Source 1** - Object originally defined by another organization. IPSO and uCIFI Objects retain Source 1 and their original Owner even though these Object families are now maintained by OMA.
- **Source 2** - Private Object. A private Object may provide implementation evidence, but a generally interoperable OMA capability normally requires a new Source 0 definition.

New Objects based on IPSO or uCIFI work are expected to use Source 0. Final normative design and Object ID allocation remain the responsibility of the OMA Smart Cities Working Group.

---

# Semantic Capability 1: Service Outcome

## Capability Purpose

Service Outcome represents the real-world result that a municipality intends to deliver, independently of how the underlying infrastructure behaves.

For Public Lighting, the outcome includes the illumination experienced on a road, pavement, pedestrian area, or other public space.

The municipality-level classification of an observation as a service outcome normally belongs in a Smart Data Model. OMA must provide sufficiently explicit observations and relationships so that the classification can be made without guessing from Object identity or Client co-location.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing LwM2M Objects and Resources represent the service outcome? |
| Q2 | How is the distinction maintained between service outcome and infrastructure output? |
| Q3 | How are measured, estimated, inferred, predicted, or aggregated service outcomes represented? |
| Q4 | How is the observation location represented? |
| Q5 | Which additional capabilities, if any, would improve representation of municipality service outcomes? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0001 | Guarantee adequate, safe and comfortable lighting for citizens |
| L-0002 | Pay special attention to the needs of the most vulnerable users |
| L-0003 | Know whether the service is truly good without relying solely on complaints |
| L-0004 | Know the citizen's experience even without a formal complaint |
| L-0013 | Preserve the aesthetic, emotional and heritage dimension of lighting |
| L-0015 | Know the effective lighting received in the area of use |
| L-0032 | Correctly characterize lighting quality in the area of use |
| L-0047 | Have the right light where I actually use the space |
| L-0048 | Be able to walk and find my way safely at night |
| L-0049 | That lighting also responds to the needs of the most vulnerable people |
| L-0050 | Be able to recognize other people's faces in certain night-time situations |
| L-0052 | Be able to convey how I perceive the service even when there is no technical fault |
| L-0053 | Avoid annoying or inappropriate lighting even if there is technically no fault |
| L-0055 | Also enjoy an attractive night-time landscape consistent with the city |



## Capability Assessment

The Illuminance Object (3301) provides a direct measurement that can support assessment of lighting in streets and public spaces. However, units, timestamps and quality indicators are optional, and the measurement does not identify whether it represents the road, pavement, luminaire or another observation point.

The Registry does not provide a general, controlled link between an illuminance observation and the public-space feature it represents, nor a reliable distinction between service outcome and infrastructure output. Measurement context and relationships need to be profiled or extended; municipality objectives, required illumination ranges and compliance assessment belong in the Smart Data Model.

## Data Model

- Illuminance (OMA) Object [#3301](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)



### Existing Object and Resource Evidence

| Object                                                       | Resource evidence                                            | Source / Owner    | Requirement status | Reuse    | Assessment                                                   |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ----------------- | ------------------ | -------- | ------------------------------------------------------------ |
| [`3301`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) Illuminance | `3301/5700` Sensor Value                                     | 1 / IPSO Alliance | M                  | Reusable | Direct illuminance measurement. It does not identify the observation point or represented public space. |
| [`3301`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) Illuminance | `3301/5701` Sensor Units                                     | 1 / IPSO Alliance | O                  | Reusable | Conditional unit metadata.                                   |
| [`3301`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) Illuminance | `3301/5518` Timestamp                                        | 1 / IPSO Alliance | O                  | Reusable | Conditional measurement time.                                |
| [`3301`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) Illuminance | `3301/6042` Measurement Quality Indicator<br />`3301/6049` Measurement Quality Level | 1 / IPSO Alliance | O                  | Reusable | Conditional measurement quality.                             |
| [`3301`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) Illuminance | `3301/5750` Application Type                                 | 1 / IPSO Alliance | O                  | Reusable | Free text can describe a use case, but cannot reliably establish road-surface or pedestrian-area semantics. |



## Mappable information

| OMA Objects        | OMA Resources       | Smart Data Model Entities | Smart Data Model Properties |
| ------------------ | ------------------- | ------------------------- | --------------------------- |
| Illuminance (3301) | Sensor Value (5700) | Streetlight               | illuminanceLevel            |



---

# Semantic Capability 2: Infrastructure Output

## Capability Purpose

Infrastructure Output represents how the lighting infrastructure itself is behaving, independently of whether the resulting public-space illumination is adequate. It covers the light actually produced or commanded by a luminaire, the operating state of its control gear, and the anomalies that the infrastructure can detect about itself.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing LwM2M Objects and Resources represent infrastructure output? |
| Q2 | How are operating states represented? |
| Q3 | How are output measurements associated with the corresponding assets? |
| Q4 | Which additional capabilities, if any, would improve representation of infrastructure behavior? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0022 | Know the evolution of leakage currents and insulation |
| L-0028 | Detect and respond to sabotage, vandalism or cable theft |
| L-0031 | Review the protection logic when switching off equipment may increase risk |

## Capability Assessment

The Outdoor Lamp Controller (3416) reports applied dimming and detailed lamp, control-gear and relay states; the Electrical Monitor (3418) adds an independent electrical view of luminaire output. Existing telemetry is strong, though many state and output Resources are optional and benefit from a Public Lighting profile.

The main gap is an explicit reusable relationship linking controller and measurement Instances to the physical luminaire asset. The Smart Data Model should keep infrastructure output distinct from illumination experienced in the public space.

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/3` Dimming level | 1 / uCIFI | M | Object-specific | Direct measured dimming level applied by the controller. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/5` Lamp failure<br />`3416/6` Lamp failure reason | 1 / uCIFI | O | Object-specific | Lamp fault flag and reason bitmask. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/7` Control gear failure<br />`3416/8` Control gear failure reason | 1 / uCIFI | O | Object-specific | Control-gear fault flag and reason bitmask. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/9` Relay failure<br />`3416/10` Day burner<br />`3416/11` Cycling failure<br />`3416/12` Control gear communication failure | 1 / uCIFI | O | Object-specific | Discrete operating-state anomalies, including relay and control-gear communication faults. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/21` Control gear temperature<br /> `3416/22` Control gear thermal derating<br />`3416/25` Control gear thermal shutdown | 1 / uCIFI | O | Object-specific | Thermal operating-state indicators; related counters are `3416/23` and `3416/26`. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/40` Actual light color temperature | 1 / uCIFI | O | Object-specific | Conditional measured color-temperature output. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/44` Light source voltage<br />`3416/45` Light source current<br />`3416/46` Light source active power | 1 / uCIFI | O | Object-specific | Electrical output measured at the control-gear output, not the public-space result. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/65` Lamp max operating hours exceeded | 1 / uCIFI | O | Object-specific | End-of-life indicator driven by the configurable threshold `3416/64`. |
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/4` Active power<br />`3418/35` Dimming level | 1 / uCIFI | O | Object-specific | Metering-side power correlated with the dimming level in effect. |
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/1` Voltage<br />`3418/2` Current<br />`3418/5` Power factor | 1 / uCIFI | O | Object-specific | Supplementary electrical characteristics measured from the metering side. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Outdoor Lamp Controller (3416) | Dimming Level (3) | Streetlight | powerState |
| Outdoor Lamp Controller (3416) | Lamp ON timestamp (17) | Streetlight | dateLastSwitchingOn |
| Outdoor Lamp Controller (3416) | - | Streetlight | dateLastSwitchingOff |
| Outdoor Lamp Controller (3416) | Actual light color temperature (40) | - | - |


---

# Semantic Capability 3: Resource Consumption

## Capability Purpose

Resource Consumption represents the energy consumed to deliver the public lighting service, independently of the light output achieved or the service outcome experienced. It supports efficiency analysis, energy budgeting, and the evaluation of dimming or maintenance strategies against their energy impact.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing LwM2M Objects and Resources represent resource consumption? |
| Q2 | Can energy, water, fuel, or battery usage be represented consistently? |
| Q3 | Are electrical measurements sufficiently complete for operational efficiency analysis? |
| Q4 | Can resource consumption be associated with the asset, group, cabinet, zone, or service outcome it supports? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0006 | Prioritize safety over savings when both needs conflict |

## Capability Assessment

Energy and power are represented at both light-point and feeder/cabinet scales by Objects 3418, 3421 and 3422, with consistent units and a defined three-phase composition pattern. This supports energy budgeting and operational efficiency analysis.

General aggregation and the relationship between consumed energy, the assets served and the lighting service outcome remain incomplete. The Smart Data Model should associate and aggregate measurements across luminaires, cabinets and zones.

## Data Model

- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Single-Phase Electrical Meter (OMA) Object [#3421](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml)
- Three-Phase Electrical Meter Complement (OMA) Object [#3422](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)
- Streetlight Control Cabinet (Smart Data Models) Object [#StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/6` Cumulated active energy<br />`3418/30` Reactive energy<br />`3418/36` Apparent energy<br />`3418/4` Active power `3418/29` Reactive power<br />`3418/37` Apparent power | 1 / uCIFI | O | Object-specific | Provides cumulative energy and instantaneous power at an individual light point. |
| [`3421`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) Single-Phase Electrical Meter | `3421/25` Active energy import<br />`3421/26` Active energy export<br />`3421/16` Active power import | 1 / uCIFI | M | Object-specific | Reports cumulative energy and instantaneous power at a single-phase feeder. |
| [`3421`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) Single-Phase Electrical Meter | `3421/13` Instantaneous power factor<br />`3421/1` Voltage<br />`3421/6` Current<br />`3421/37-52` power-failure and voltage-sag/swell counters | 1 / uCIFI | M | Object-specific | Electrical-quality measurements support efficiency and anomaly analysis. |
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/5` Power factor<br />`3418/35` Dimming level | 1 / uCIFI | O | Object-specific | Associates power factor with the dimming level in effect for efficiency analysis. |
| [`3422`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml) Three-Phase Electrical Meter Complement | `3422/17` Active energy import<br />`3422/8` Total active power import<br />`3422/36-38` L1/L2/L3 meter instances | 1 / uCIFI | M | Object-specific | Reports three-phase feeder totals and explicitly links the three constituent single-phase meter instances. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Electrical Monitor (3418) | Active power (4) | Streetlight | powerConsumtpion |
| Electrical Monitor (3418) | Cumulated active energy (6) | Streetlight | lifetimePowerConsumption |
| Electrical Monitor (3418) | Power factor (5) | Streetlight | powerFactor |
| Electrical Monitor (3418) | Supply current (2) | Streetlight | current |
| Electrical Monitor (3418) | Supply voltage (1) | Streetlight | voltage |
| Single-phase electrical meter (3421) | Active power export (17) | StreetlightControlCabinet | activePowerR<br />activePowerS<br />activePowerT |
| Single-phase electrical meter (3421) | Frequency (11) | StreetlightControlCabinet | frequency |
| Single-phase electrical meter (3421) | Instantaneous Power Factor (13) | StreetlightControlCabinet | powerFactorR<br />powerFactorS<br />powerFactorT |
| Single-phase electrical meter (3421) | Reactive power export (19) | StreetlightControlCabinet | reactivePowerR<br />reactivePowerS<br />reactivePowerT |
| Single-phase electrical meter (3421) | Voltage (1) | StreetlightControlCabinet | voltageR<br />voltageS<br />voltageT |
| Three-phase electrical meter complement (3422) | Active energy export Un (18) | StreetlightControlCabinet | energyConsumed |
| Three-phase electrical meter complement (3422) | Reactive energy export Un (22) | StreetlightControlCabinet | reactiveEnergyConsumed |
| Three-phase electrical meter complement (3422) | Total active power export on the 3 lines (9) | StreetlightControlCabinet | totalActivePower |
| Three-phase electrical meter complement (3422) | Total reactive power import on the 3 lines (10) | StreetlightControlCabinet | totalReactivePower |


---

# Semantic Capability 4: Observation Point

## Capability Purpose

Observation Point identifies where a measurement physically or logically originates, for example at the luminaire's control gear, at a cabinet feeder, or at the LwM2M Client itself, independently of the asset being described.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing Objects identify the observation point? |
| Q2 | Can observation points be represented independently from asset identity? |
| Q3 | Can multiple observation points be associated with the same infrastructure asset? |
| Q4 | Which additional capabilities would improve observation point representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0017 | Use mobile or distributed sources to expand lux observation |
| L-0020 | View geographically only the incidents that still require attention |

## Capability Assessment

Location Object 6 and asset identifiers provide client- and asset-level context, but they do not define a distinct observation point or link a measurement to it. Co-location of multiple Objects on one Client is not an explicit relationship.

The model needs controlled observation-point semantics and links among sensors, assets and observed features. For presence and traffic sensing, installation location must be distinguished from the detection area.

## Data Model

- Location (OMA) Object [#6](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)
- Streetlight Control Cabinet (Smart Data Models) Object [#StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md)
- Weather Observed (Smart Data Model) [#WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`6`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml) Location | `6/0` Latitude<br />`6/1` Longitude | 0 / OMA | M | Object-specific | Represents the Client location; co-located Objects inherit it only by association. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Location (6) | Latitude (0) | Streetlight | location |
| Location (6) | Longitude (1) | Streetlight | location |
| Location (6) | Latitude (0) | StreetlightControlCabinet | location |
| Location (6) | Longitude (1) | StreetlightControlCabinet | location |
| Location (6) | Latitude (0) | WeatherObserved | location |
| Location (6) | Longitude (1) | WeatherObserved | location |

Use the Client Location for `WeatherObserved.location` only when it represents the sensor's actual measurement location; otherwise supply the sensor-specific location.

---

# Semantic Capability 5: Observation Scope

## Capability Purpose

Observation Scope describes whether a measurement represents a single luminaire, a cabinet feeder, or a larger group of assets.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Can Objects indicate the operational scope represented by a measurement? |
| Q2 | Can aggregated observations identify the represented assets? |
| Q3 | How is aggregation represented? |
| Q4 | Which additional capabilities would improve scope representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0043 | Reuse information and sensors across services when it makes sense |

## Capability Assessment

Object identity conveys some scope implicitly: 3418 represents a light point, while 3421 and 3422 represent feeder-level measurements. Object 3422 explicitly links its three constituent 3421 meters, but this composition pattern is not generalized.

## Data Model

- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Single-Phase Electrical Meter (OMA) Object [#3421](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml)
- Three-Phase Electrical Meter Complement (OMA) Object [#3422](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)
- Streetlight Control Cabinet (Smart Data Models) Object [#StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | Object identity | 1 / uCIFI | — | — | Object design implies a single light-point scope. |
| [`3421`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) Single-Phase Electrical Meter | Object identity | 1 / uCIFI | — | — | Object design implies a single electrical feeder circuit; its served luminaires are not identified. |
| [`3422`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml) Three-Phase Electrical Meter Complement | `3422/36-38` L1/L2/L3 Meter Instance<br /> `3422/8` Total active power import<br />`3422/17` Active energy import | 1 / uCIFI | — | — | Explicitly identifies three constituent `3421` instances and reports their combined values. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Single-phase electrical meter (3421) | Active power export (17) | StreetlightControlCabinet | activePowerR<br />activePowerS<br />activePowerT |
| Single-phase electrical meter (3421) | Frequency (11) | StreetlightControlCabinet | frequency |
| Single-phase electrical meter (3421) | Instantaneous Power Factor (13) | StreetlightControlCabinet | powerFactorR<br />powerFactorS<br />powerFactorT |
| Single-phase electrical meter (3421) | Reactive power export (19) | StreetlightControlCabinet | reactivePowerR<br />reactivePowerS<br />reactivePowerT |
| Single-phase electrical meter (3421) | Voltage (1) | StreetlightControlCabinet | voltageR<br />voltageS<br />voltageT |
| Three-phase electrical meter complement (3422) | Active energy export Un (18) | StreetlightControlCabinet | energyConsumed |
| Three-phase electrical meter complement (3422) | Reactive energy export Un (22) | StreetlightControlCabinet | reactiveEnergyConsumed |
| Three-phase electrical meter complement (3422) | Total active power export on the 3 lines (9) | StreetlightControlCabinet | totalActivePower |
| Three-phase electrical meter complement (3422) | Total reactive power import on the 3 lines (10) | StreetlightControlCabinet | totalReactivePower |


---

# Semantic Capability 6: Observation Method

## Capability Purpose

Observation Method describes whether a lighting-related value was measured, estimated, inferred, or configured, so that Digital Twins can weigh its authority appropriately.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | How are different observation methods represented? |
| Q2 | Can measured values be distinguished from inferred values? |
| Q3 | Can prediction or simulation results be represented? |
| Q4 | Which additional capabilities would improve observation method representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0019 | Distinguish objective, subjective and duplicate incidents |
| L-0038 | Clearly distinguish measured data from calculated or estimated data |
| L-0044 | Use images and security alerts as an additional source of context |

## Capability Assessment

Object 3416 separates Command, Command in action and measured dimming level by Resource design. This useful distinction is specific to that Object; other measurements do not have a general, machine-readable method indicator.

Predicted and simulated values are not represented by the assessed lighting Objects. The Digital Twin can manage externally generated predictions, while any device-generated estimate should retain an explicit method.

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|

## Mappable information

No direct OMA-to-Smart-Data-Model mapping for observation method is identified in the lighting mapping source.


---

# Semantic Capability 7: Temporal Semantics

## Capability Purpose

Temporal Semantics describe the time basis of a lighting observation: whether it is instantaneous, cumulative since a reset, or collected over a defined window.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which temporal characteristics are currently represented? |
| Q2 | Can observation intervals remain explicit? |
| Q3 | Can aggregation periods be represented? |
| Q4 | Which additional capabilities would improve temporal semantics? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0016 | Continuously measure the lighting result where today it is only checked occasionally |
| L-0027 | Know about events in advance and prepare technical resources |
| L-0040 | Synchronize data from different systems in time |
| L-0041 | Define frequency and granularity according to the decision to be supported |

## Capability Assessment

Common timestamp Resources are available across lighting, presence and traffic Objects, but are generally optional. Explicit measurement periods and collection windows exist only in selected Objects; reset, rollover, timestamp association and window-boundary conventions are not consistent.

Time-series storage and historical comparison belong in the Smart Data Model. Profiles should require timestamps and define the temporal conventions needed to interpret and compare observations.

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Connectivity Statistics (OMA) Object [#7](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/7.xml)
- Presence (OMA) Object [#3302](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml)
- Traffic Counter (OMA) Object [#3432](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller<br />[`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3416/5518`, `3418/5518` Timestamp<br />`3416/6050`, `3418/6050` Fractional Timestamp | 1 / uCIFI (Common Resource) | O | Reusable | Consistent optional measurement time and sub-second precision. |
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/6` Cumulated active energy<br />`3418/7` Energy reset | 1 / uCIFI | O | Object-specific | Defines cumulative energy since the last counter reset. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence<br />[`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3302/5518`, `3432/5518` Timestamp<br />`3302/6050`, `3432/6050` Fractional Timestamp | 1 / IPSO Alliance (3302)<br />1 / uCIFI (3432) | O | Reusable | Provides optional measurement timestamps and fractional seconds. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5903` Busy to Clear delay<br />`3302/5904` Clear to Busy delay | 1 / IPSO Alliance | O | Reusable | Configurable state-transition delays in milliseconds; these are not aggregation windows. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5501` Digital Input Counter<br />`3302/5505` Digital Input Counter Reset | 1 / IPSO Alliance | O | Reusable | Cumulative active-state detections and reset operation without a reset timestamp or counting-window boundary. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/1-3` cumulative count, reset, and today's count<br />`3432/4-6` measuring periods<br />`3432/7-9` counts during last periods | 1 / uCIFI | M `3432/3`<br />O others | Object-specific | Distinguishes reset, daily, and period counts; exact window boundaries and the timezone/day boundary for “today” are not explicit. |
| [`7`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/7.xml) Connectivity Statistics | `7/8` Collection Period<br />`7/6` Start<br />`7/7` Stop | 0 / OMA | O | Reusable | Provides an explicit bounded collection-window pattern. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/4-6` Measuring periods<br />`3432/7-9` counts during last periods | 1 / uCIFI | O | Object-specific | Period durations and paired counts are available, but exact interval boundaries and rolling/aligned-window rules are not. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Outdoor Lamp Controller (3416) | Timestamp (5518) | Streetlight | observationDateTime |
| Outdoor Lamp Controller (3416) | Lamp ON timestamp (17) | Streetlight | dateLastSwitchingOn |
| Outdoor Lamp Controller (3416) | - | Streetlight | dateLastSwitchingOff |


---

# Semantic Capability 8: Provenance

## Capability Purpose

Provenance identifies where a lighting observation or command originated: the luminaire's own sensor, the control cabinet, an external control-room override, or an asset-management system.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing Objects and Resources identify the origin of observations? |
| Q2 | Can device-generated information be distinguished from externally supplied information? |
| Q3 | Can provenance remain associated with observations throughout their lifecycle? |
| Q4 | Which additional capabilities would improve provenance representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0011 | Check whether decisions and digitalization really improve the service |
| L-0018 | Turn the volume of notices into an operational list of real incidents |
| L-0039 | Allow the exchange of commands as well as data |

## Capability Assessment

The Manual override active Resource in Object 3416 provides only a partial indication of command source. The source of a command-in-action is not machine-readable, and device-generated telemetry is not consistently distinguished from information relayed by an external bus.

Historical provenance and attribution to operators or work orders belong in the Digital Twin. The device profile should preserve source identity and identify whether commands come from a schedule, override or direct write.

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/54` Manual override active | 1 / uCIFI | — | — | Partially distinguishes externally supplied override behaviour from autonomous schedule execution. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/2` Command in action | 1 / uCIFI | — | — | May result from an override, scheduled action, or another mechanism; no Resource identifies which source applied. |

## Mappable information

No direct mapping of command origin or telemetry provenance is identified in the lighting mapping source.


---

# Semantic Capability 9: Measurement Quality

## Capability Purpose

Measurement Quality describes how reliable a lighting-related observation is, supporting confidence-weighted operational decisions.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which quality characteristics can accompany observations? |
| Q2 | Can confidence or uncertainty be represented? |
| Q3 | Can incomplete observations be identified? |
| Q4 | Which additional capabilities would improve quality representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0042 | Maintain information quality, accuracy, coverage and traceability |

## Capability Assessment

The reusable Measurement Quality Indicator and Level Resources (6042/6049) are available on many lighting, presence, traffic and connectivity Objects, but remain optional. The quality level can express confidence, but does not provide numerical uncertainty or independently establish sensor health and freshness.

Profiles should specify which measurements require quality metadata and how quality associates with multi-instance traffic values.

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Single-Phase Electrical Meter (OMA) Object [#3421](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml)
- Three-Phase Electrical Meter Complement (OMA) Object [#3422](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml)
- Presence (OMA) Object [#3302](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml)
- Traffic Counter (OMA) Object [#3432](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/6042` Measurement Quality Indicator<br />`3416/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Optional quality metadata is available on the controller. |
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/6042` Measurement Quality Indicator<br />`3418/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Optional quality metadata is available on the electrical monitor. |
| [`3421`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) Single-Phase Electrical Meter | `3421/6042` Measurement Quality Indicator<br />`3421/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Optional quality metadata is available on the meter. |
| [`3422`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml) Three-Phase Electrical Meter Complement | `3422/6042` Measurement Quality Indicator<br />`3422/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Optional quality metadata is available on the three-phase meter complement. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence<br />[`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3302/6042`, `3432/6042` Measurement Quality Indicator<br />`3302/6049`, `3432/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Quality indicator (0–23) and level (0–100) are optional; absence does not prove a valid empty space or zero traffic. |

## Mappable information

No direct mapping of measurement-quality Resources is identified in the lighting mapping source.


---

# Semantic Capability 10: Operational Context

## Capability Purpose

Operational Context describes conditions such as electrical line quality or weather that influence lighting service behaviour without being part of the lighting infrastructure itself.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which operational context can be directly observed? |
| Q2 | Can external operational context be associated with observations? |
| Q3 | Which additional capabilities would improve operational context representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0005 | Adapt lighting to the real use of the space |
| L-0009 | Anticipate environmental changes that will affect lighting |
| L-0010 | Coordinate the lighting response with security and emergency services |
| L-0012 | Maintain a service model that can evolve with the city |
| L-0023 | Know which environmental changes are degrading lighting |
| L-0025 | Adapt regulation to the real presence of pedestrians and vehicles |
| L-0026 | Detect presence in tunnels and low-use night-time areas |
| L-0030 | Control the impact of temperature, humidity and rain on equipment |
| L-0033 | Dynamically adapt lighting to use, context and safety |
| L-0034 | Detect presence of pedestrians, vehicles and cyclists |
| L-0037 | Have a common minimum set of information for any connected luminaire |
| L-0044 | Use images and security alerts as an additional source of context |
| L-0051 | That lighting adapts to real use while remaining safe |

## Capability Assessment

Electrical line-quality monitoring is well covered by Objects 3418 and 3421. Presence, traffic and weather observations have corresponding Smart Data Models, but only boolean presence states and suitably bounded, categorized counts map cleanly. Weather values require compatible units and observation context. Optional Resources and missing links to monitored areas and lighting assets still limit interoperable use for adaptive lighting.

Profiles need to define required sensor categories, time windows, quality and freshness, relationships to lighting controls, and safe handling of invalid or stale inputs. Municipality policy and derived demand interpretation remain at the Smart Data Model/Digital Twin layer.

## Data Model

- Electrical Monitor (OMA) Object [#3418](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml)
- Single-Phase Electrical Meter (OMA) Object [#3421](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml)
- Temperature (OMA) Object [#3303](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3303.xml)
- Humidity (OMA) Object [#3304](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3304.xml)
- Presence (OMA) Object [#3302](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml)
- Traffic Counter (OMA) Object [#3432](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml)
- Rain Gauge (OMA) Object [#3446](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3446.xml)
- Anemometer (OMA) Object [#3449](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3449.xml)
- Wet Bulb Globe Temperature (OMA) Object [#3450](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3450.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)
- Streetlight Control Cabinet (Smart Data Models) Object [#StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md)
- Presence (Smart Data Model) [#Presence](https://github.com/smart-data-models/dataModel.OCF/blob/master/Presence/doc/spec.md)
- Traffic Flow Observed (Smart Data Model) [#TrafficFlowObserved](https://github.com/smart-data-models/dataModel.Transportation/blob/master/TrafficFlowObserved/doc/spec.md)
- Crowd Flow Observed (Smart Data Model) [#CrowdFlowObserved](https://github.com/smart-data-models/dataModel.Transportation/blob/master/CrowdFlowObserved/doc/spec.md)
- Weather Observed (Smart Data Model) [#WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3418`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) Electrical Monitor | `3418/20-23` Low/High voltage thresholds and flags | 1 / uCIFI | — | — | Direct operational-context signal for distinguishing supply-quality problems from luminaire faults. |
| [`3421`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) Single-Phase Electrical Meter | `3421/41-53` voltage sag/swell/cut counters and thresholds | 1 / uCIFI | — | — | Power-quality event context at the cabinet feeder. |
| [`3303`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3303.xml) Temperature<br />[`3304`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3304.xml) Humidity | `3303/5700`, `3304/5700` Sensor Value<br />`3303/5701`, `3304/5701` Sensor Units | 1 / IPSO Alliance | — | — | Maps to observed temperature and relative humidity when measurement units are known. |
| [`3446`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3446.xml) Rain Gauge | `3446/1` Cumulated water value<br />`3446/3` Time of last reset<br />`3446/6` Reference period | 1 / uCIFI | — | — | Rainfall amount is reported in mm; preserve the reset/period context for cumulative values. |
| [`3449`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3449.xml) Anemometer | `3449/5700` Sensor Value<br />`3449/5701` Sensor Units<br />`3449/5705` Compass Direction | 1 / uCIFI | — | — | Maps to wind speed and direction when units and direction convention are known. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5500` Digital Input State | 1 / IPSO Alliance | M | Reusable | Digital-presence input; a profile must define active/clear interpretation. It is not an occupant count or user classification. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5501` Digital Input Counter<br />`3302/5505` Digital Input Counter Reset | 1 / IPSO Alliance | O | Reusable | Cumulative active-state detections and reset; detections need not represent distinct people or vehicles. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5903` Busy to Clear delay<br />`3302/5904` Clear to Busy delay | 1 / IPSO Alliance | O | Reusable | Transition delays are relevant to response latency and avoiding rapid oscillation, but do not guarantee end-to-end response time. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence | `3302/5750` Application Type<br />`3302/5751` Sensor Type | 1 / IPSO Alliance | O | Reusable | Descriptive values do not define controlled pedestrian, vehicle, or cyclist classes or detection geometry. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/0` Vehicle type | 1 / uCIFI | O | Object-specific | Multi-instance category enumeration is DATEX II v3-aligned; measurement Resource Instance IDs should match category IDs. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/1` Cumulated number<br />`3432/2` Reset cumulated number<br />`3432/3` Cumulated number today | 1 / uCIFI | M `3432/3`<br />O `3432/1-2` | Object-specific | Counts since reset and for today; a daily count alone does not provide short-window demand. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/4-6` Measuring periods<br />`3432/7-9` Cumulated number during last period | 1 / uCIFI | O | Object-specific | Period durations and paired counts support derived flow rates; no separate rate Resource is exposed. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/10-12` Average speed<br />`3432/13-15` Average distance during last period | 1 / uCIFI | O | Object-specific | Period statistics are available, but Units are empty and should not be assumed. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/16` Speed limit threshold<br />`3432/17` Percentage above speed limit | 1 / uCIFI | O | Object-specific | Optional risk context; threshold units and percentage observation window need clarification. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/18` Cumulated number (forward)<br />`3432/19` Cumulated number (reverse) | 1 / uCIFI | O | Object-specific | Directional counts are available, but direction and reset semantics require interpretation. |
| [`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3432/20` Label<br />`3432/21` UID<br />`3432/5751` Sensor Type | 1 / uCIFI | O | Object-specific `3432/20-21`<br />reusable `3432/5751` | Area label and identifier can support integration but do not define a typed link to a lane, street segment, luminaire, or control program. |
| [`3450`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3450.xml) Wet Bulb Globe Temperature | Heat-stress readings | 1 / uCIFI | — | — | Provides heat-stress context and may be co-deployed on lighting infrastructure. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence<br />[`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3302/5518`, `3432/5518` Timestamp<br />`3302/6050`, `3432/6050` Fractional Timestamp | 1 / IPSO Alliance (3302)<br />1 / uCIFI (3432) | O | Reusable | Measurement time and optional sub-second precision; preserve measurement time separately from receipt time. |
| [`3302`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) Presence<br />[`3432`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) Traffic Counter | `3302/6042`, `3432/6042` Measurement Quality Indicator<br />`3302/6049`, `3432/6049` Measurement Quality Level | 0 / OMA (Common Resource) | O | Reusable | Optional quality code and level; no dedicated sensor-health or stale-input state is supplied. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Electrical Monitor (3418) | Power factor (5) | Streetlight | powerFactor |
| Electrical Monitor (3418) | Supply current (2) | Streetlight | current |
| Electrical Monitor (3418) | Supply voltage (1) | Streetlight | voltage |
| Single-phase electrical meter (3421) | Frequency (11) | StreetlightControlCabinet | frequency |
| Single-phase electrical meter (3421) | Instantaneous Power Factor (13) | StreetlightControlCabinet | powerFactorR<br />powerFactorS<br />powerFactorT |
| Single-phase electrical meter (3421) | Reactive power export (19) | StreetlightControlCabinet | reactivePowerR<br />reactivePowerS<br />reactivePowerT |
| Single-phase electrical meter (3421) | Voltage (1) | StreetlightControlCabinet | voltageR<br />voltageS<br />voltageT |
| Presence (3302) | Digital Input State (5500) | Presence | value |
| Traffic Counter (3432) | Vehicle type (0) | TrafficFlowObserved | vehicleType |
| Traffic Counter (3432) | Cumulated number during last period (7-9) | TrafficFlowObserved | intensity |
| Traffic Counter (3432) | Vehicle type (0; value 47 = pedestrian)<br />Cumulated number during last period (7-9) | CrowdFlowObserved | peopleCount |
| Temperature (3303) | Sensor Value (5700) | WeatherObserved | temperature |
| Humidity (3304) | Sensor Value (5700) | WeatherObserved | relativeHumidity |
| Rain Gauge (3446) | Cumulated water value (1) | WeatherObserved | precipitation |
| Anemometer (3449) | Sensor Value (5700) | WeatherObserved | windSpeed |
| Anemometer (3449) | Compass Direction (5705) | WeatherObserved | windDirection |
| Temperature (3303)<br />Humidity (3304)<br />Rain Gauge (3446)<br />Anemometer (3449) | Timestamp (5518) | WeatherObserved | dateObserved |

Map the presence state after defining which Boolean value means presence detected. Map period counts only when the observation interval is known; use one traffic observation per supported vehicle category and period, translating only categories represented by the SDM `vehicleType` vocabulary. For pedestrian category 47, use `CrowdFlowObserved.peopleCount`. The Presence Object's cumulative Digital Input Counter (5501) counts active-state detections, not necessarily distinct people, and should not be mapped to `peopleCount`.

Normalize relative humidity from percent to the `WeatherObserved.relativeHumidity` range (0–1). Confirm sensor units before mapping temperature or wind speed; map compass direction only when its convention matches the Smart Data Model. The rain-gauge value is cumulative since reset (1 mm = 1 L/m²), so retain the reset time or other accumulation-window context. `WeatherObserved` requires `dateObserved` and `location`; use the timestamp and Location Object only when they represent the measurement time and sensor location.

---

# Semantic Capability 11: Physical Context

## Capability Purpose

Physical Context describes environmental features (trees, buildings, terrain) that affect why identical luminaires may produce different illumination results in different locations.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which physical context can be directly represented? |
| Q2 | Should physical context be supplied by external systems? |
| Q3 | Which additional capabilities would improve physical context representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0024 | Know the state and evolution of trees near luminaires |

## Capability Assessment

Trees, buildings, terrain and shadows are not expected to be represented by lighting-device Objects. This context should come from GIS or other external systems and be joined using stable location and luminaire-asset identifiers.

## Data Model

- Location (OMA) Object [#6](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`6`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml) Location | `6/0` Latitude<br />`6/1` Longitude | 0 / OMA | M | Object-specific | Provides a location join key for external GIS data; it does not represent vegetation, buildings, terrain, or shadows. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Location (6) | Latitude (1) | Streetlight | location |
| Location (6) | Longitude (2) | Streetlight | location |

These location mappings can serve as join keys for external physical-context data; the source mapping does not define a tree, building, terrain, or shadow property.


---

# Semantic Capability 12: Asset Management Context

## Capability Purpose

Asset Management Context represents ownership, maintenance responsibility, warranty, and lifecycle information associated with lighting infrastructure.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing Objects and Resources represent asset management information? |
| Q2 | Which management information belongs within LwM2M Objects? |
| Q3 | Which information should remain external to device models? |
| Q4 | Can external asset management information remain associated with device observations? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0021 | Move from detecting failures that have occurred to anticipating probable failures |
| L-0035 | Anticipate component failure before it happens |
| L-0036 | Properly manage autonomous luminaires and batteries |

## Capability Assessment

Objects 3, 3410, 3416 and 3417 provide useful device and luminaire lifecycle information, including device identifiers and versions, battery level, installation date, manufacturer identity, operating hours and thresholds. The Device Object's serial number, firmware version, battery level, hardware version and software version map to corresponding Smart Data Model Device properties; battery level requires normalization. Ownership, responsibility, contracts and warranty remain external administrative data.

The Smart Data Model should join those records using persistent asset identifiers. The current model does not guarantee that links remain stable when a device is replaced.

## Data Model

- Device (OMA) Object [#3](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3.xml)
- Device (Smart Data Model) [#Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md)
- Device Extension (OMA) Object [#3410](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3410.xml)
- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Luminaire Asset (OMA) Object [#3417](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3417.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3.xml) Device | `3/2` Serial Number<br />`3/3` Firmware Version<br />`3/9` Battery Level<br />`3/18` Hardware Version<br />`3/19` Software Version | 0 / OMA | O | Reusable | Maps to SDM Device identity, version and battery properties; battery level requires conversion from 0–100 to 0–1. |
| [`3410`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3410.xml) Device Extension | `3410/4` Asset identifier<br />`3410/5` Installation date<br />`3410/9` Device operating hours | 1 / uCIFI | O | Object-specific | Supports installation-date and operating-hours lifecycle tracking. |
| [`3410`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3410.xml) Device Extension | `3410/7` Maintenance | 1 / uCIFI | O | Object-specific | Boolean flag indicating the device is currently in maintenance mode. |
| [`3417`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3417.xml) Luminaire Asset | `3417/1` Asset GTIN<br />`3417/2` Year of manufacture<br />`3417/3` Week of manufacture | 1 / uCIFI | M GTIN<br />O year/week | Object-specific | Manufacturer-level lifecycle identity for the physical luminaire. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/15` Lamp operating hours<br />`3416/56` Driver operating hours<br />`3416/64` Lamp max operating hours threshold<br />`3416/65` Lamp max operating hours exceeded | 1 / uCIFI | O | Object-specific | Supports end-of-life prediction using cumulative operating time and a configurable threshold. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Device (3) | Serial Number (2) | Device | serialNumber |
| Device (3) | Firmware Version (3) | Device | firmwareVersion |
| Device (3) | Battery Level (9) | Device | batteryLevel |
| Device (3) | Hardware Version (18) | Device | hardwareVersion |
| Device (3) | Software Version (19) | Device | softwareVersion |
| Device Extension (3410) | Installation Date (5) | Device | dateInstalled |

Normalize Battery Level from the LwM2M percentage range (0–100) to the SDM `batteryLevel` range (0–1). Convert the LwM2M installation time to the ISO 8601 date-time format required by `Device.dateInstalled`.


---

# Semantic Capability 13: Network Operability

## Capability Purpose

Network Operability describes the communication conditions that determine whether a luminaire can currently be remotely monitored or controlled.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing Objects and Resources represent communication characteristics? |
| Q2 | Can communication quality be monitored? |
| Q3 | Can communication failures be distinguished from device failures? |
| Q4 | Which additional capabilities would improve representation of network operability? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0008 | Have sufficient redundancy to preserve continuity |
| L-0014 | Know the status of the entire chain that provides the service |
| L-0029 | Maintain operating capability when communications or automation fail |
| L-0045 | Preserve cybersecurity in connected lighting systems |
| L-0046 | Maintain the autonomy of vertical systems even with interoperability |

## Capability Assessment

Connectivity Monitoring and Statistics (4, 7) and the LPWAN Mesh Objects (3447, 3448) expose signal quality, traffic and communication errors. Device Error Code also distinguishes IP connectivity failure from other device failures.

The principal gap is a defined minimum profile subset for each transport technology; the Smart Data Model can derive operational readiness from these raw metrics.

## Data Model

- Device (OMA) Object [#3](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3.xml)
- Device (Smart Data Model) [#Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md)
- Signal Strength (Smart Data Model) [#SignalStrength](https://github.com/smart-data-models/dataModel.OCF/blob/master/SignalStrength/doc/spec.md)
- Connectivity Monitoring (OMA) Object [#4](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/4.xml)
- Connectivity Statistics (OMA) Object [#7](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/7.xml)
- LPWAN Communication (OMA) Object [#3412](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3412.xml)
- LPWAN Mesh Connectivity (OMA) Object [#3447](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3447.xml)
- LPWAN Mesh Statistics (OMA) Object [#3448](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3448.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`4`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/4.xml) Connectivity Monitoring | `4/2` Radio Signal Strength<br />`4/3` Link Quality | 0 / OMA | M signal strength<br />O link quality | Reusable | Generic bearer-agnostic signal-quality Resources. |
| [`4`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/4.xml) Connectivity Monitoring | `4/0` Network Bearer<br />`4/1` Available Network Bearer | 0 / OMA | M | Reusable | Identifies the transport technology in use and available. |
| [`7`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/7.xml) Connectivity Statistics | `7/2` Tx Data<br />`7/3` Rx Data<br />`7/8` Collection Period | 0 / OMA | O | Reusable | Traffic-volume statistics over a bounded collection window. |
| [`3412`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3412.xml) LPWAN Communication | `3412/18` Signal to noise ratio<br />`3412/20` Received Signal Strength Indication | 1 / uCIFI | O | Object-specific | Cellular-specific connectivity status and RF quality for street-lighting cellular deployments. |
| [`3447`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3447.xml) LPWAN Mesh Connectivity | `3447/3` Status<br />`3447/4` Connection Errors<br />`3447/30` Received Signal Strength Indication<br />`3447/29` Signal to noise ratio | 1 / uCIFI | M status<br />O others | Object-specific | Mesh-specific connectivity status and RF quality for street-lighting mesh deployments. |
| [`3448`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3448.xml) LPWAN Mesh Statistics | `3448/4` Tx Discarded packets<br />`3448/9` Rx Malformed Packets<br />`3448/11` Rx duplicate Packets | 1 / uCIFI | O | Object-specific | Mesh-network error statistics collected over a Start/Stop window. |
| [`3`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3.xml) Device | `3/11` Error Code | 0 / OMA | — | — | Enumerated value 7 identifies IP connectivity failure, distinct from other device errors. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Connectivity Monitoring (4) | Radio Signal Strength (2) | Device | rssi |
| Connectivity Monitoring (4) | Link Quality (3) | SignalStrength | lqi |
| LPWAN Communication (3412) | Received Signal Strength Indication (20) | Device | rssi |
| LPWAN Mesh Connectivity (3447) | Received Signal Strength Indication (30) | Device | rssi |

Map Connectivity Monitoring `4/2` to `Device.rssi` only when the selected bearer reports actual RSSI; for other bearers the resource may represent RSCP, RSRP or NRSRP instead. Map `4/3` to `SignalStrength.lqi` only when the bearer reports IEEE 802.15.4 LQI, not bearer-specific measures such as RxQual or RSRQ. The RSSI Resources mapped from Objects 4, 3412 and 3447 are in dBm, matching `Device.rssi`; because this property is single-valued, use the reading for the relevant interface.


---

# Semantic Capability 14: Fallback Behaviour

## Capability Purpose

Fallback Behaviour describes how a luminaire behaves autonomously when normal supervisory communication is unavailable, including local schedules and manual overrides.

---

**OMA Questions**

| ID | Question |
|---|---|
| Q1 | Which existing Objects and Resources represent fallback behaviour? |
| Q2 | Can autonomous operating modes be represented? |
| Q3 | Can transitions between normal and fallback operation be identified? |
| Q4 | Which additional capabilities would improve fallback behaviour representation? |

**Municipality Operational Needs**

| ID | Operational Need |
|---|---|
| L-0007 | Maintain lighting continuity in critical situations |
| L-0054 | That a failure does not leave a critical space unlit during an emergency or event |

## Capability Assessment

The Program Scheduler family and Object 3416 provide autonomous schedules, defaults and bounded manual overrides, supporting predictable local operation. The model does not itself distinguish a planned autonomous mode from loss of supervisory communication.

Presence- and traffic-driven fallback still needs rules for invalid or stale inputs, response timing, safety minima, priorities and recovery. These behaviours should be specified and tested in a Public Lighting profile using existing control mechanisms where possible.

Schedule Framework is described in details in https://www.openmobilealliance.org/release/uCIFI/V1_0-20250530-A/OMA-TS-uCIFI-Schedule-Framework-V1_0-20250530-A.pdf

## Data Model

- Outdoor Lamp Controller (OMA) Object [#3416](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml)
- Program Scheduler family (OMA) Objects [#3452](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3452.xml)–[#3457](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3457.xml)
- Presence (OMA) Object [#3302](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml)
- Traffic Counter (OMA) Object [#3432](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml)
- Street Light (Smart Data Models) Object [#Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md)

### Existing Object and Resource Evidence

| Object | Resource evidence | Source / Owner | Requirement status | Reuse | Assessment |
|---|---|---|---|---|---|
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/4` Default dimming level<br />`3416/55` Default light color temperature | 1 / uCIFI | O | Object-specific | Values applied autonomously when no schedule or manual override is active. |
| [`3416`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) Outdoor Lamp Controller | `3416/1` Command<br />`3416/50` Manual override start time<br />`3416/51` Manual override end time<br />`3416/53` Manual override default duration<br />`3416/54` Manual override active | 1 / uCIFI | M command<br />O others | Object-specific | Bounded override automatically expires and reverts to schedule/default; active status identifies the override transition. |
| [`3452`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3452.xml) Program Scheduler | `3452/1` State<br />`3452/2` Priority<br />`3452/3` Calendar Rules<br />`3452/4` Program Function<br />`3452/6-7` Output Instances/Targets | 1 / uCIFI | M | Object-specific | Supports local multi-program scheduling and priority-based conflict resolution. |
| [`3453`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3453.xml) Calendar Rule | `3453/2` Start Date<br />`3453/3` End Date<br />`3453/4` Date Rule | 1 / uCIFI | O | Object-specific | Defines when a schedule applies, including seasonal schedules. |
| [`3454`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3454.xml) Program Function | `3454/1` Run Condition<br />`3454/4-5` Time Input/Output Array | 1 / uCIFI | M | Object-specific | Defines locally executed time-based or sensor-based control logic. |
| [`3457`](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3457.xml) Program Manager | `3457/11` Error Conditions<br />`3457/13` Supported Capabilities | 1 / uCIFI | M | Object-specific | Reports scheduling-engine health and capabilities; Error Conditions can signal that no valid program is available. |

## Mappable information

| OMA Objects | OMA Resources | Smart Data Model Entities | Smart Data Model Properties |
|---|---|---|---|
| Outdoor Lamp Controller (3416) | Command in action | Streetlight | powerState |

The source mapping represents the resulting power state, but does not map a schedule, fallback mode, or transition into fallback.

## Mapping Inventory

This inventory summarizes object-to-model relationships; resource and property mappings, including their constraints, remain in the capability sections. “Mapped” means at least one resource-to-property mapping is identified. “Conditional” means the documented semantic or contextual requirements must be met.

| LwM2M Object | Smart Data Model | Status |
|---|---|---|
| [Device (3)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3.xml) | [Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md) | Mapped |
| [Connectivity Monitoring (4)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/4.xml) | [Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md) | Conditional |
| [Connectivity Monitoring (4)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/4.xml) | [SignalStrength](https://github.com/smart-data-models/dataModel.OCF/blob/master/SignalStrength/doc/spec.md) | Conditional |
| [Location (6)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml) | [Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md) | Mapped |
| [Location (6)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml) | [StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md) | Mapped |
| [Location (6)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/6.xml) | [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md) | Conditional |
| [Illuminance (3301)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3301.xml) | [Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md) | Mapped |
| [Presence (3302)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3302.xml) | [Presence](https://github.com/smart-data-models/dataModel.OCF/blob/master/Presence/doc/spec.md) | Conditional |
| [Temperature (3303)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3303.xml) | [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md) | Conditional |
| [Humidity (3304)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3304.xml) | [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md) | Conditional |
| [Device Extension (3410)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3410.xml) | [Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md) | Mapped |
| [LPWAN Communication (3412)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3412.xml) | [Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md) | Mapped |
| [Outdoor Lamp Controller (3416)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3416.xml) | [Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md) | Mapped |
| [Electrical Monitor (3418)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3418.xml) | [Streetlight](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/Streetlight/doc/spec.md) | Mapped |
| [Single-Phase Electrical Meter (3421)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3421.xml) | [StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md) | Mapped |
| [Three-Phase Electrical Meter Complement (3422)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3422.xml) | [StreetlightControlCabinet](https://github.com/smart-data-models/dataModel.Streetlighting/blob/master/StreetlightControlCabinet/doc/spec.md) | Mapped |
| [Traffic Counter (3432)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) | [TrafficFlowObserved](https://github.com/smart-data-models/dataModel.Transportation/blob/master/TrafficFlowObserved/doc/spec.md) | Conditional |
| [Traffic Counter (3432)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3432.xml) | [CrowdFlowObserved](https://github.com/smart-data-models/dataModel.Transportation/blob/master/CrowdFlowObserved/doc/spec.md) | Conditional |
| [Rain Gauge (3446)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3446.xml) | [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md) | Conditional |
| [LPWAN Mesh Connectivity (3447)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3447.xml) | [Device](https://github.com/smart-data-models/dataModel.Device/blob/master/Device/doc/spec.md) | Mapped |
| [Anemometer (3449)](https://github.com/OpenMobileAlliance/lwm2m-registry/blob/prod/3449.xml) | [WeatherObserved](https://github.com/smart-data-models/dataModel.Weather/blob/master/WeatherObserved/doc/spec.md) | Conditional |

# Implementation Conformance and Verification

## What the tests establish

The [OMA LwM2M Client Conformance Tool](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/README.md) provides automated tests against a reference LwM2M server. Its [OMA Test Plan](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/OMA%20Test%20Plan.md) covers generic LwM2M client behaviour, while the [SCWG Test Plan](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/SCWG%20Test%20Plan.md) and [Smart Lighting test cases](https://github.com/OpenMobileAlliance/scwg-ETS-conformance-for-Smart-City/blob/illuminance/ETS/uCIFI-Test-Cases-Smart-Lighting.md) cover Smart City and lighting-specific behaviour.

Passing these tests is evidence for the tested LwM2M and Smart Lighting behaviours; it does not by itself establish that an implementation correctly transforms its data into Smart Data Models, meets every mapping condition in this document, or satisfies a municipality's complete operational requirements. Verify those separately at the mapping and integration layers.

## Test coverage to select

| Test set | Main coverage | How to use it |
|---|---|---|
| [Generic mandatory](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/profiles/generic_mandatory.txt) and [optional](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/profiles/generic_optional.txt) profiles | Registration, access to resources, basic reads and writes, discovery, observation, and other client operations | Select cases applicable to the LwM2M version and functionality claimed by the implementation. |
| [Smart Lighting mandatory profile](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/profiles/smart_lighting_mandatory.txt) | SL2.1 default dimming; SL3.1–3.2 electrical metering and energy; SL4.3–4.5 alarms; SL5.1–5.4 switching and dimming | Run for implementations claiming the mandatory Smart Lighting profile. |
| [Smart Lighting optional profile](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/profiles/smart_lighting_optional.txt) | Optional configuration, monitoring, alarms, and manual override cases | Select cases corresponding to the implementation's supported features and claims. |
| [Smart Lighting schedules profile](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/profiles/smart_lighting_schedules.txt) | SL6.1–6.5: simple and multi-program schedules, astronomical schedules, and run conditions | Run when the implementation supports the corresponding scheduler functionality. |
| [Smart Lighting illuminance case (SL3.6)](https://github.com/OpenMobileAlliance/scwg-ETS-conformance-for-Smart-City/blob/illuminance/ETS/uCIFI-Test-Cases-Smart-Lighting.md) | Checks an illuminance reading from Object 3301 while changing the lamp command on Object 3416 | This is an optional case. Its [test module](https://github.com/OpenMobileAlliance/oma-conformance-tool/blob/illuminance/tests/test_uCIFI_3_6_illuminance_level.py) exists in the cited tool branch but is not listed in its generic `smart_lighting_mandatory.txt` or `smart_lighting_optional.txt` profile files; select it explicitly if applicable. |

The plans distinguish mandatory and optional cases and include implementation/progress markers. Treat those markers as information about the test plan or tool, not as evidence that a particular Device Under Test (DUT) has passed. Check the profile files and test implementation in the tool revision being used: they can change independently of the test-plan documents.

The cited test sets do not establish the semantic correctness of the mappings for Presence, TrafficFlowObserved, CrowdFlowObserved, WeatherObserved, or connectivity signal metrics. Nor do generic read or discovery tests verify unit conversion, observation windows, data-model requirements, or how the mapped data is consumed by a Digital Twin. Those items need mapping-specific checks as described below.

### Relating the test cases to this mapping

| Mapping area | Relevant cases in the cited plans | Coverage limitation |
|---|---|---|
| Illuminance observation (Capability 1) | Optional SL3.6 | Exercises Object 3301 with lamp switching; it is an environmental test and does not validate the full Smart Data Model mapping. |
| Electrical monitoring, alarms, and control (Capabilities 2–3, 10) | SL2.1; SL3.1–3.4; SL4.3–4.6; SL5.1–5.5 | Covers selected lighting and electrical behaviours. Run only cases relevant to the implementation; it does not check every mapped electrical Resource or Smart Data Model property. |
| Local programs and fallback (Capability 14) | SL6.1–6.5 | Exercises schedules and run conditions; it does not by itself prove safe behaviour during loss of supervisory communication or stale sensor inputs. |
| Inventory and location (Capabilities 4 and 12) | SL1.3 and SL1.4 are defined in the Smart Lighting plan | The plan marks these as not fully supported by the test tool; confirm executable test availability before relying on them. |
| Presence, traffic counts, weather observations, and signal metrics (Capabilities 10 and 13) | No dedicated semantic mapping tests are identified in the cited profiles | Add integration tests for units, ranges, time windows, sensor location, bearer-specific signal interpretation, and resulting Smart Data Model entities. Generic LwM2M read tests alone are insufficient. |

## Verify the Smart Data Model mappings separately

For each in-scope row in the [Mapping Inventory](#mapping-inventory), verify both the LwM2M evidence and the resulting Smart Data Model entity:

- Read or observe the mapped LwM2M Resource and confirm its instance, access behaviour, value type, units, and update semantics against the relevant Object definition.
- Apply the mapping and any required conversion; validate the resulting entity and property against the linked Smart Data Model specification, including required properties and value ranges.
- Check that timestamps describe the measurement or event time, locations describe the measured asset or sensor, and count/energy values retain the required interval, reset, or accumulation context.
- Exercise the conditional cases explicitly. Examples include defining Presence Boolean polarity; confirming supported vehicle categories and count windows; normalizing humidity; confirming temperature and wind units; retaining rain-gauge reset context; and mapping RSSI or LQI only when the bearer-specific metric is actually RSSI or IEEE 802.15.4 LQI.
- Verify that the integration or Digital Twin preserves distinctions that cannot be represented directly by a single Smart Data Model property, rather than silently discarding them.

The cited automated tests are useful for validating client interoperability and specified lighting behaviours, but this mapping-level validation is additional work. Where no applicable automated test exists, document the manual or project-specific test, its input conditions, expected result, evidence, and limitations. Add new automated tests when these mappings are part of the product's conformance claim.
