# Module 0 · SDC Foundations (optional primer)

- **Phase:** 1, Getting Started (optional)
- **Duration:** about 12 minutes
- **Audience:** developers, architects and anyone who wants to know what lies underneath SDPi
- **Prerequisites:** M1 recommended

**Objective:** explain the ISO/IEEE 11073 SDC family and how SDPi builds on it, so that the base standard and the IHE profile are not confused.

After this module you can:

- explain the difference between connectivity and interoperability;
- describe the main parts of the ISO/IEEE 11073 SDC family;
- distinguish SDC (the base standard) from SDPi (the IHE profile);
- name three ways of bringing SDC into a product.

[← M1 Intro to SDPi](module-1-intro-to-sdpi.md) · [Series overview](README.md) · Next: [M2a SDPi Connectivity Fundamentals →](module-2a-connectivity-fundamentals.md)

---

You do not need this module to follow the rest of the series. Take it if you want to understand the standards underneath SDPi. Otherwise go straight to Module 2a.

Module 1 described SDPi as the IHE profile built on ISO/IEEE 11073 SDC. This module explains that sentence, because the relationship between SDC and SDPi is where newcomers most often get confused.

## Connectivity is not interoperability

- **Connectivity** is the ability to move data between devices: a cable, a wireless link, a protocol.
- **Interoperability** is the ability of devices and systems to exchange information and to use it safely, securely and effectively.

Connectivity is a precondition for interoperability. Two devices can be connected and still misinterpret each other's data. The SDC family exists to turn connectivity into interoperability, and SDPi makes that interoperability testable.

## What SDC is

**SDC** stands for Service-oriented Device Connectivity. It is a family of ISO/IEEE 11073 standards that grew out of the German OR.NET research programme. The three core standards were published by IEEE between 2016 and 2018 and later adopted by ISO, and the family is still growing.

SDC follows a service-oriented architecture. A participant offers services (it acts as a provider), uses the services of others (it acts as a consumer), or does both. No central controller has to be configured in advance with every device: participants find and use each other at runtime. Module 2a shows how this works.

SDC is the base standard. It defines what is technically possible. It does not, by itself, ensure that two vendors' products interoperate in a given clinical scenario. That is the job of a profile.

## The parts of the SDC family

The SDC community often draws the family as a "cathedral window": a set of panels that build up from the technical core to the profiles that use it.

| Part | What it provides |
|------|------------------|
| **Core standards** | The service model, messaging and data structures: BICEPS (ISO/IEEE 11073-10207), which defines the MDIB; MDPWS (11073-20702), which defines web-service transport and discovery; and the SDC binding (11073-20701), which ties them together. |
| **Nomenclature** | Standard codes and meanings (ISO/IEEE 11073-10101), so that a term such as heart rate means the same thing on every device. |
| **Participant Key Purposes (PKPs)** | The IEEE 11073-1070x standards: an agreed set of risk control measures for each core function (plug-and-trust, reporting, alerting and external control), so each participant knows what it must do for the combined system to be safe. |
| **Device specialisations** | Models and requirements for specific kinds of medical device (the IEEE 11073-1072x standards). |
| **IHE SDPi** | Use cases, transactions, mapping to HL7 and testability: the profiles that turn the SDC family into something a vendor can build, conform to and test. The four profiles are sometimes summed up as "PRACtical" connectivity: Plug-and-trust for Reporting, Alerting and Controlling. |

## SDC and SDPi compared

| | SDC (ISO/IEEE 11073) | SDPi (IHE) |
|---|---|---|
| What it is | The base standard family | The profiles that constrain and apply SDC |
| Question it answers | What is possible? | What must I do to interoperate, and how is it tested? |
| Published by | IEEE and ISO | IHE, developed jointly with HL7 |
| Contains | Core services, BICEPS and the MDIB, nomenclature, PKPs, device specialisations | Use cases, actors, transactions, HL7 mapping, conformance requirements |

A device described as SDC-capable implements the base standard. A device described as SDPi-conformant follows the profile and can be tested against it.

## Two parts in more detail

**Nomenclature.** A shared transport is of little use if the meaning of the data is ambiguous. SDC relies on a standard nomenclature so that a numeric value, a unit, an alarm or a setting carries the same agreed meaning on every device. This is what lets a consumer treat a heart rate of 72 from two different vendors as the same kind of information.

**Participant Key Purposes.** When devices from several vendors cooperate, someone has to be responsible for each part of the result. The PKP standards (IEEE 11073-1070x) settle this for the four core functions by setting out the risk control measures each participant has to implement. Module 2b returns to this idea when it introduces system functions, where each contributor has a defined purpose and is accountable for it.

## Three ways to bring SDC into a product

1. **External connectivity module.** A separate communication module connects an existing product to the SDC network. This suits products that were not designed for SDC.
2. **Native connectivity.** SDC is built into the product itself. This is the cleanest design in the long term.
3. **Connectivity gateway.** One gateway serves several products or interfaces, connecting their internal interfaces to SDC and onward to the enterprise.

All three can be present in one hospital installation. The technical mechanisms (BICEPS, the MDIB, discovery, TLS) are covered in Modules 2a and 2b, and the connection from the gateway to EMR, FHIR and HL7 V2 systems is covered in Module 3.

---

Next: [Module 2a · SDPi Connectivity Fundamentals](module-2a-connectivity-fundamentals.md)
