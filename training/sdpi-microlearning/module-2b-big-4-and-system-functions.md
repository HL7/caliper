# Module 2b · The Big 4 Functions & System Functions

- **Phase:** 1, Getting Started
- **Duration:** about 8 minutes
- **Audience:** newcomers to SDPi
- **Prerequisites:** M2a

**Objective:** explain the four core functions that SDPi provides and how several devices combine into a system function that is meaningful to clinicians.

After this module you can:

- describe the four SDPi profiles and the clinical value of each;
- explain what a system function is and how CSF and SFC relate;
- explain why clinical context matters when devices cooperate.

[← M2a Connectivity Fundamentals](module-2a-connectivity-fundamentals.md) · [Series overview](README.md) · Next: [M3 Interoperability Landscape →](module-3-interoperability-landscape.md)

---

*Technical validation pending: this module is being reviewed by Vector Informatik.*

Module 2a covered how devices find each other, describe themselves and exchange data. This module covers what connected devices can do together.

## The Big 4

SDPi is organised into four profiles, often called the Big 4.

| Profile | Function | What it enables |
|---------|----------|-----------------|
| **SDPi-P** | Plug-and-Trust | Secure onboarding of a device and the establishment of trust: identity, certificates and authorisation. The other three profiles build on it. |
| **SDPi-R** | Reporting | Reporting of medical data, such as metrics and waveforms, from a provider to its consumers, so that a consumer has a current picture of the device. |
| **SDPi-A** | Alerting | Sharing of alerts between devices, so that an alarm reaches the people who need to act on it. Module 8 covers alerting. |
| **SDPi-xC** | external Control (future) | Secure invocation of device functions from outside the device, which is the basis for coordinated and closed-loop scenarios. |

The names are those of the IHE SDPi specification: SDPi-Plug-and-trust, SDPi-Reporting, SDPi-Alerting and SDPi-external Control. The R stands for Reporting, not for real-time.

The profiles build on each other. SDPi-P comes first, because nothing else happens until a device has joined the network and trust has been established. Reporting and alerting use that trusted connection. External control comes last. Commanding another vendor's device carries the highest clinical risk and needs the most mature safety case, and SDPi-xC is planned for a later release of the specification. Products tend to adopt the profiles in roughly the same order.

## System functions

Clinical value often comes from several devices delivering one capability together. This is a **system function**. Showing vital signs as an overlay on an endoscopic image is one: the oximeter contributes the data, the camera system contributes the display, and neither could do it alone.

Delivering a patient's alarm to the handheld device of the responsible clinician is another. The bedside device detects the condition, the alerting infrastructure routes it, and the mobile device presents it. No single product is the function. It results from the cooperation of three, which is why it has to be specified.

Two terms describe this.

- **CSF (Clinical System Function)** is the clinical capability that the system as a whole delivers, such as showing these vital signs on this display in this context. It is described in clinical terms, and no single device provides it alone.
- **SFC (System Function Contribution)** is the function that one participant contributes towards a clinical system function. In the overlay example, the oximeter's contribution is the measurement and the camera system's contribution is the display.

Neither term names a coordinating device. A clinical system function is the sum of its contributions, and each participant is accountable for its own.

System Function Contribution is defined in the IHE SDPi glossary, adapted from IEEE 11073-10700. How much more detail on CSF and SFC belongs in an introductory module is being confirmed with Caliper.

## Clinical context

Device data is safe to act on only if all participants agree which patient, which location and which clinical situation it belongs to. This shared information is the clinical context. An alarm, a waveform and a device setting must all refer to the same patient and the same episode of care.

Consider a monitor that is moved from bed 3 to bed 7 without its patient context being updated. Its alarms are now attributed to the wrong patient. The data is transmitted correctly and the alarm is raised, but the result is clinically wrong. An error in context is a patient-safety problem, which is why SDPi specifies how context is handled.

---

Next: [Module 3 · SDPi in the Clinical Interoperability Landscape](module-3-interoperability-landscape.md)
