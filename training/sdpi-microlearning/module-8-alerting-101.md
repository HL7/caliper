# Module 8 · Alerting 101

- **Phase:** 3, Deployment Readiness
- **Duration:** about 10 minutes
- **Audience:** clinical, systems, safety and implementation roles
- **Prerequisites:** M2a, M3

**Objective:** introduce the concepts of SDPi alerting and why they matter clinically and technically.

After this module you can:

- explain why alerting needs separate treatment;
- relate alerting behaviour to patient safety and risk control;
- explain why alarms have to be aligned across standards before deployment.

[← M7 Cybersecurity & Plug-and-Trust](module-7-cybersecurity-plug-and-trust.md) · [Series overview](README.md) · Next: [M9 Implementation Pathways →](module-9-implementation-pathways.md)

---

> **Safety-critical topic.** The concepts in this module are introductory. A real alerting deployment needs dedicated safety and risk-management work with qualified clinical and safety engineers.

A missed or misrouted alarm is a patient-safety event. Alerting therefore needs more care than any other SDPi function. This module explains why, and introduces the concepts needed before working on it.

## Alarms as risk control measures

In medical-device safety an alarm is often a **risk control measure**: a mechanism that the risk analysis relies on to keep a hazard acceptable. If an alarm is a risk control, then its reliability, its timeliness and its correct delivery are safety properties. Distributing an alarm across devices means distributing a risk control, which is why interoperable alerting is held to a higher standard than data reporting.

For any alarm, the question to ask is whether the right alert reaches the right person in time, every time. Whether it appeared on a screen is not enough.

## What SDPi alerting enables

SDPi alerting lets alarms travel reliably between devices and to where clinicians are. It is the basis of the quiet ICU or ward and of care in isolation rooms, described in Module 3: fewer alarm sounds at the bedside, each alarm routed to the clinician responsible, and visibility from outside the room. The responsibility is as large as the clinical value, because the alarm now crosses system and trust boundaries (see Module 7).

## The alert model

SDPi alerting uses the alert model of SDC (BICEPS), which has three related concepts.

| Concept | Role |
|---------|------|
| **Alert system** | The container for the alert conditions and alert signals of a device or subsystem. It also sets the self-check period and the alarm capacity. |
| **Alert condition** | The definition of one alarm: its type, its source, its kind (physiological or technical) and its priority. A limit alert condition is triggered by a high or low threshold. |
| **Alert signal** | The manifestation of an alarm, for example audible or visual. Its presence is communicated to consumers. Each signal references the condition it announces. |

Conditions and signals sit side by side inside the alert system. A signal references its condition and is not nested inside it.

You will also meet two terms from IEC 60601-1-8, **DIS** and **DAS**. They are not names for MDIB objects. They describe how far a distributed system can be relied on. A DIS (Distributed Information System) passes on information about alarm conditions without technical confirmation that it arrived, so it cannot be relied on for alarm signalling as a risk control. A DAS (Distributed Alarm System) is built to deliver alarm conditions, with technical confirmation of delivery. Which of the two you are building determines what a remote alarm may be used for.

## How alert information flows

1. **Initialisation.** A consumer reads the alert conditions and their current states from the provider's MDIB, including the limits of any limit alert conditions. Nothing is assumed. When a consumer joins a running provider, an alarm may already be present, or its activation may be paused or off.
2. **Evaluation.** The provider evaluates each condition in the way that fits it. For a limit alert condition, it checks each update of the source metric against the limits that are active. Other conditions, such as a disconnected sensor, have no source metric and no numeric limits, and the device detects them itself. In both cases the provider updates the presence of the condition.
3. **Notification.** When the state of an alert changes, consumers are notified of the condition, its presence, its activation state and the time of determination. For a limit alert condition the notification also carries its limits.

The alarm definitions, limits and types are part of the MDIB (see Module 2a). A modelling error in the MDIB is therefore a safety-relevant error.

## Alignment across standards

An alarm rarely stays within one standard. The same alarm may be expressed in:

- **SDPi/SDC**, between devices at the point of care;
- **IHE PCD ACM** (Alert Communication Management), the established way to communicate alarms with HL7 V2;
- **HL7 FHIR**, for enterprise systems and apps.

All of these have to carry the same alarm with the same meaning and the same priority, without duplication or loss at the boundaries. This has to be designed. Misalignment leads to duplicated alarms, dropped alarms and mismatched priorities.

## Common pitfalls

- **Confusing limit types.** Mixing up high and low limits, or ignoring which limits are currently active, breaks the safety logic without any visible error.
- **Wrong source.** Where an alert condition names a source, which is often a metric, it must point to the right one. A source is optional. Some conditions, technical alarms in particular, have none, and none should be invented.
- **Timing and ordering.** Changes of alarm state that arrive late or out of order undermine confidence in the system.
- **Loss at boundaries.** Alarms are degraded or lost when they cross to PCD ACM or FHIR.
- **Treating alerting as ordinary messaging.** Alerting carries risk controls and needs its own safety analysis. Assumptions that hold for general data handling do not transfer.

---

Next: [Module 9 · Implementation Pathways and Ecosystem Resources](module-9-implementation-pathways.md)
