# Module 3 · SDPi in the Clinical Interoperability Landscape

- **Phase:** 1, Getting Started
- **Duration:** about 10 minutes
- **Audience:** product, architecture and strategy roles
- **Prerequisites:** M1 (M2a and M2b helpful)

**Objective:** show where SDPi fits in hospital interoperability as a whole, and where it does not.

After this module you can:

- place SDPi within the wider clinical IT landscape;
- describe how SDPi devices are connected to enterprise systems;
- explain the clinical value of SDPi beyond protocol conformance.

[← M2b The Big 4 & System Functions](module-2b-big-4-and-system-functions.md) · [Series overview](README.md) · Next: [M4 But Where Do I Start? →](module-4-where-to-start.md)

---

Architects often ask why another standard is needed when a hospital already uses HL7 V2 and FHIR. SDPi covers communication between devices at the point of care, which those standards were not designed for, and it is designed to work alongside them.

## Two networks

It helps to picture two networks that cooperate.

- The **point-of-care network** is where SDPi and SDC are used. Devices at the bedside exchange data and coordinate directly and securely, whichever vendor made them.
- The **hospital IT network** is where HL7 V2, FHIR and DICOM are used. EMR, PACS, laboratory, billing and analytics systems exchange and store healthcare information.

A gateway joins the two. SDPi provides live, two-way communication at the bedside. The gateway translates what the enterprise needs into HL7 V2, FHIR or DICOM and passes it on. The SDC community describes SDC and HL7 in the same way, as complementary standards.

## From the bedside to the EMR

SDPi devices are not meant to communicate with the EMR directly. They describe themselves in a standard way on the point-of-care network. A gateway handles the outbound flow of device data to hospital IT and the inbound flow of patient and context data to the bedside devices. Devices therefore do not need any knowledge of a particular EMR.

The pattern has three parts:

1. **Bedside.** SDPi devices such as monitors, ventilators and pumps on the point-of-care network.
2. **Gateway or middleware.** Translates between SDPi/SDC and HL7 V2 or FHIR, and applies mapping, buffering and routing.
3. **Enterprise.** The EMR and other systems, which store observations and use them for charting, analytics, remote monitoring and billing.

Follow one value through this chain. A heart-rate reading starts on the monitor as a metric in the MDIB. A gateway that has subscribed to the monitor receives the update. The gateway maps the 11073 coding to the enterprise representation, which is an HL7 V2 observation or a FHIR Observation resource, attaches the patient identity and forwards it. The EMR files the value in the patient's chart, where analytics and early-warning logic can also use it. The clinical fact is the same throughout, in three representations.

The gateway is also a security boundary. The certificate-based trust model on the SDPi side has to be reconciled with what the enterprise systems expect, so the security of the gateway determines the security of the whole chain. Module 7 covers this.

## SDPi alongside HL7 V2, FHIR, DICOM and IHE

Module 1 introduced what each standard is. This table shows where each sits in the architecture.

| Standard | Main purpose | Relationship to SDPi |
|----------|--------------|----------------------|
| **SDPi (on SDC)** | Secure device-to-device interoperability at the point of care | The bedside layer, and the subject of this series |
| **HL7 V2 (including IHE PCD)** | Established messaging into hospital systems | A common gateway target for device data |
| **HL7 FHIR** | Web-API resources for apps, cloud services and analytics | A gateway target, and the way device data reaches the wider ecosystem |
| **DICOM** | Medical imaging and related data | A separate domain that coexists in the enterprise |
| **IHE** | Profiles that make standards interoperable and testable | SDPi is an IHE profile family |

IHE is the organisation that publishes SDPi. Its purpose is to take base standards and define how to use them so that products from different vendors interoperate, and SDPi does this for point-of-care devices.

## Different settings, different needs

The value of SDPi differs by care setting, and architecture decisions should follow the clinical need.

- **Operating room.** Close coordination between surgical and monitoring devices, with the strictest requirements for latency and safety. Advanced system functions appear here first.
- **Intensive care.** Dense, continuous monitoring of many parameters per patient. Consolidating data and delivering alarms reliably matter most.
- **Emergency department.** Whatever device is available has to be put to use quickly, with no time for configuration. This is where Plug-and-Trust helps most.
- **General ward.** Continuous monitoring, with each alarm routed to the clinician responsible, so that fewer deteriorations are missed and alarm fatigue is reduced. Continuous device data also allows early-warning scores to be calculated automatically, without waiting for the next manual round.

On many wards vital signs are still recorded by hand every few hours, and a patient can deteriorate between checks. Device interoperability allows monitoring to be continuous.

## What live data makes possible

SDPi delivers a continuous stream of data. Periodic snapshots cannot support the same uses.

- **Alerting** that reaches the right person quickly, including away from the bedside. This is the basis of the quiet ICU or ward, and of care in isolation rooms.
- **Analytics** on continuous data from several devices, which early-warning and decision-support systems need.
- **Remote monitoring.** Staff can view data from outside the patient's room and, in future, control devices from there, which reduces how often they have to enter the room.

For product and strategy roles, the consequence is that conformance to SDPi is a precondition, and the value for customers lies in the monitoring, coordination and analytics that conformance makes possible.

## Common misunderstandings

- **"SDPi replaces HL7 or FHIR."** It does not. They work at different layers, and SDPi data reaches HL7 and FHIR systems through gateways.
- **"SDPi competes with IHE."** It does not. SDPi is an IHE profile family.
- **"SDPi is one more device feed."** It is not a one-way feed. It is service-oriented, two-way and secured, and it is built for coordination between devices.

Clearing these up early prevents architecture decisions that treat SDPi as a substitute for systems it is meant to work with.

---

Next: [Module 4 · But Where Do I Start?](module-4-where-to-start.md)
