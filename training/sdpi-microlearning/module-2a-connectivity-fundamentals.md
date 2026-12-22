# Module 2a · SDPi Connectivity Fundamentals

- **Phase:** 1, Getting Started
- **Duration:** about 10 minutes
- **Audience:** newcomers and developers
- **Prerequisites:** M1

**Objective:** explain how SDPi connectivity works (discovery, the data model and device-to-device interoperability) and why each part matters clinically.

After this module you can:

- explain how SDPi devices find each other and exchange data;
- describe the MDIB, the difference between descriptors and states, and why the MDIB is the device's contract;
- explain device-to-device Plug-and-Trust interoperability at the point of care.

[← M1 Intro to SDPi](module-1-intro-to-sdpi.md) · [Series overview](README.md) · Next: [M2b The Big 4 & System Functions →](module-2b-big-4-and-system-functions.md)

---

*Technical validation pending: this module is being reviewed by Vector Informatik.*

Module 1 introduced the terms. This module looks at the mechanisms, at the level of detail needed to follow the rest of the series. In SDPi, devices find each other, authenticate, describe themselves and exchange data. What they can then do together is the subject of Module 2b.

## How devices find each other and exchange data

An SDPi network has no central server that must be configured to know every device. Devices announce themselves and find each other.

1. **Discover.** A device joins the network and uses WS-Discovery to announce itself and to find others, with multicast Hello and Probe messages.
2. **Authenticate.** The two sides open a TLS connection with mutual X.509 authentication. Each proves its identity before any clinical data is exchanged.
3. **Describe.** The device exposes its capabilities as web services (MDPWS, a medical profile of DPWS, using SOAP). A consumer can ask what the device offers and what data it has.
4. **Exchange.** The consumer subscribes to the data it needs and receives updates to numerics, waveforms and alarms as they change.

Take a patient monitor that is brought into a room and switched on. It announces itself on the network. A consumer, such as a central station or a gateway, finds it, both sides check each other's certificates, and the consumer reads the monitor's description. The consumer then subscribes, and heart rate, SpO₂ and alarm states start arriving. Nobody configured an interface for this particular monitor.

Two roles appear throughout SDPi. A **provider** is a device that exposes data and operations. A **consumer** discovers and uses them. A device is therefore not a fixed feed of one data stream. It offers services that any authorised consumer can discover and use at runtime.

## The data model

For two devices to understand each other they need a shared way to describe information. In SDC and SDPi this is the **MDIB**, the Medical Device Information Base. Every measurement, alarm and operation that a device offers is modelled in its MDIB.

The MDIB separates two things.

- **Descriptors** are the relatively stable metadata: what exists. For example, this device has a heart-rate metric, measured in beats per minute.
- **States** are the current values: what is true now. For example, the heart rate is 72 and this alarm is present.

Descriptors can also change at runtime, for example when a device module is added or removed. Consumers must process description modification reports as well as state updates.

The descriptors form a tree.

| Level | Meaning |
|-------|---------|
| **MDS** (Medical Device System) | The device as a whole, for example a patient monitor |
| **VMD** (Virtual Medical Device) | A functional unit within the device |
| **Channel** | A group of related measurements |
| **Metric** | One value: a numeric such as heart rate, a waveform, or a text value |

For example, a patient monitor (MDS) contains an SpO₂ module (VMD). The module groups its measurements in a channel, and the channel contains the SpO₂ percentage as a numeric metric and the plethysmogram as a waveform metric.

Two further elements are attached to an MDS or a VMD. The **alert system** holds the alert conditions and the signals that announce them (see Module 8). The **SCO** (Service Control Object) holds the operations that a consumer can invoke on the device.

The MDIB is the device's contract with every consumer. For that reason SDPi development should start with the design of the MDIB.

## Device-to-device interoperability

Discovery and the data model together give device-to-device interoperability at the point of care. Monitors, ventilators, pumps and sensors cooperate directly on the clinical network, and each has verified the identity and role of the others. This is the Plug-and-Trust idea from Module 1.

Independent implementations, written in different languages by different organisations, find each other and exchange data because they share the same MDIB schema, discovery mechanism and service definitions. Plugathons and connectathons test this in practice (see Module 5).

## Why early connectivity decisions matter

The MDIB design, the discovery configuration and the performance of live data affect everything built on top of them. Problems such as waveform latency, discovery that fails without any error message, and mismatched handles usually trace back to early modelling and configuration choices.

An MDIB structure is easy to change while it is still a design, harder to change once a consumer depends on it, and very costly to change once devices are in the field, because every consumer that relies on the contract has to change too.

Three practices help:

- design the MDIB first;
- verify discovery before building features;
- measure the performance of live data as soon as a provider and a consumer exist, without waiting for system integration.

---

Next: [Module 2b · The Big 4 Functions & System Functions](module-2b-big-4-and-system-functions.md)
