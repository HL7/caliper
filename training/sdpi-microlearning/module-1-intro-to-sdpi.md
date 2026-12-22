# Module 1 · Intro to SDPi

- **Phase:** 1, Getting Started
- **Duration:** about 15 minutes
- **Audience:** everyone, including non-developers
- **Prerequisites:** none

**Objective:** give a plain-language introduction to SDPi and why it was created, with no prior knowledge assumed.

After this module you can:

- explain the purpose of SDPi in plain language;
- describe the three-volume structure and the role of profiles, options and gateways;
- position SDPi relative to HL7 V2, FHIR and IHE.

[← Series overview](README.md) · Next: [M2a SDPi Connectivity Fundamentals →](module-2a-connectivity-fundamentals.md)

---

The SDPi specification is long and assumes a lot of background. This module gives the overview that the specification does not: what SDPi is, how it is organised, and where it sits among the standards you may already know.

## What SDPi is and why it was created

**SDPi** stands for Service-oriented Device Point-of-care Interoperability. It is a family of profiles published by IHE (Integrating the Healthcare Enterprise). The profiles specify, in testable terms, how medical devices at the point of care connect, exchange data, raise alarms and, in a future release, are controlled, whoever manufactured them.

The problem SDPi addresses is an old one. Medical devices have mostly been built to work alone or within one vendor's product line. In many hospitals vital signs are still written down by hand every few hours, and bringing continuous data from several devices together takes a custom integration for each pair of products. Data ends up fragmented, and between manual checks a patient's condition can change without anyone seeing it. SDPi exists so that device data can move safely, securely and continuously between equipment from different vendors, without a separate integration project each time.

SDPi builds on earlier work. Research on the networked operating room, most visibly the German OR.NET programme, led to the ISO/IEEE 11073 SDC (Service-oriented Device Connectivity) family of standards. SDC provides the technical mechanisms. SDPi adds the use cases, transactions and conformance rules that let vendors implement SDC consistently and test their products against each other.

## Why SDPi is harder to grasp than a typical interface specification

A typical interface specification answers a narrow question: send this message to this endpoint and expect this response. SDPi covers more ground, in three ways.

- **It is service-oriented.** Devices do not only push messages. They expose services that other participants discover and use at runtime.
- **It covers several concerns at once.** One profile family deals with discovery, data modelling, alarms, remote control and security, and it has consequences for regulatory evidence.
- **It is a stack of standards.** SDPi sits on SDC, which sits on web-services and networking standards, and it connects upward to HL7 for enterprise integration. To understand one part you need to know roughly where it sits in the stack.

This is why the series starts with orientation before detail.

## What a profile is

A **base standard** such as ISO/IEEE 11073 SDC offers a large set of capabilities. That alone does not guarantee that two vendors interoperate, because each can choose and combine those capabilities differently.

A **profile** closes that gap. SDPi states which capabilities to use, how to use them, what a conformant device must do in a given situation, and how that is tested. The base standard describes what is possible. The profile describes what an implementer has to do to interoperate.

Other industries work the same way. Wi-Fi products from different manufacturers work together because, on top of the IEEE 802.11 standards, the Wi-Fi Alliance defines certification programmes and tests products against them. SDPi, together with its test programme, does this job for point-of-care devices.

## The three volumes

Like other IHE technical frameworks, SDPi is organised into three volumes.

| Volume | Contents | Question it answers |
|--------|----------|---------------------|
| **Volume 1** | Profiles, actors and clinical use cases | What does the profile enable, and who plays which role? |
| **Volume 2** | Transactions: the message exchanges between actors | How exactly do the actors communicate? |
| **Volume 3** | Content: data, nomenclature and metadata models | What does the information mean? |

Product and clinical readers mostly need Volume 1, developers Volume 2, and data modellers and terminologists Volume 3.

## Profiles, options and gateways

Three terms come up constantly.

- **Profiles** are named, testable sets of capabilities. SDPi has four: plug-and-trust, reporting, alerting and, in a future release, external control. Module 2b covers them.
- **Options** are defined additions within a profile. A device can declare optional behaviour without changing the baseline that every implementation supports.
- **Gateways** connect the point-of-care network to the rest of the hospital. A gateway translates between SDPi/SDC and the standards used by EMRs, middleware and analytics, such as HL7 V2 and FHIR. This is how, for example, a ventilator's settings and measurements reach the EMR flowsheet without manual entry.

## SDPi, HL7 V2 and FHIR

SDPi does not replace HL7. The three standards apply at different points along the path that device data takes.

| | SDPi (on SDC) | HL7 V2 (IHE PCD profiles) | HL7 FHIR |
|---|---|---|---|
| What it is | Profile family for device-to-device interoperability at the point of care | Established HL7 V2 messaging for patient care devices | Web-API standard for health data resources |
| Where it is used | On the point-of-care network, at the bedside | Between devices or gateways and hospital systems | In the enterprise: EMR, apps, analytics |
| Strength | Live, two-way, secure exchange between devices from different vendors | Widely deployed and well understood | Flexible resources, easy to use from apps and cloud services |
| Typical use | A monitor and a ventilator working together in the operating room | Sending periodic vital signs to an EMR as messages | A clinical app querying an Observation |

In short, SDPi connects devices to each other at the point of care, and HL7 V2 and FHIR connect the point of care to the enterprise, usually through a gateway. Module 3 looks at how the standards sit together in a hospital architecture.

## Plug-and-Trust

Plug-and-play means that devices start communicating without manual configuration. **Plug-and-Trust** adds what healthcare needs on top of that: a device from any conformant vendor joins the clinical network with its identity verified, its role authorised and its data encrypted, without integration work specific to that device.

An example used in the SDC community is showing a patient's vital signs as an overlay on an endoscopic image. The pulse oximeter provides the vital signs. The endoscopic camera system displays them. The hospital provides the medical IT network on which the two cooperate. Each participant has a defined role, and trust between them comes from the design of the system, not from manual configuration.

## Why it matters now

Several major device manufacturers have publicly committed to the ISO/IEEE 11073 SDC family as the replacement for proprietary device protocols. SDPi is the profile that makes this testable, and Caliper, the HL7 FHIR Accelerator for device interoperability, supports its adoption and testing.

There is also a cost argument. With proprietary integration, every new pairing of products is another interface to build, test and maintain. For N products on one side and M on the other, that is up to N×M interfaces. With a shared profile, each vendor implements and tests against the profile once, and the effort grows with N+M.

- **Vendors** integrate faster and do not need a custom interface for each customer installation.
- **Hospitals** get continuous device data across care settings, with lower integration cost and less dependence on a single vendor.
- **Middleware, analytics and app developers** get a vendor-neutral foundation to build on.

Decisions about connectivity are expensive to reverse, which is a reason to understand the model before committing to a proprietary alternative.

---

Next: [Module 2a · SDPi Connectivity Fundamentals](module-2a-connectivity-fundamentals.md)

Optional: [Module 0 · SDC Foundations](module-0-sdc-foundations.md) explains the ISO/IEEE 11073 SDC family underneath SDPi. Newcomers can skip it and go straight to Module 2a.
