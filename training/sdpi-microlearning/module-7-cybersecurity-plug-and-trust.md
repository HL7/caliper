# Module 7 · Cybersecurity and Plug-and-Trust

- **Phase:** 3, Deployment Readiness
- **Duration:** about 10 minutes
- **Audience:** security, system and software roles
- **Prerequisites:** M2a (or M0)

**Objective:** introduce the security mechanisms that Plug-and-Trust interoperability depends on.

After this module you can:

- explain why establishing trust is central to Plug-and-Trust;
- describe the role of certificates and Extended Key Usage in an SDPi deployment;
- list the security topics that must be settled before a production deployment.

[← M6 Regulatory Overview](module-6-regulatory-overview.md) · [Series overview](README.md) · Next: [M8 Alerting 101 →](module-8-alerting-101.md)

---

Plug-and-play gets devices communicating. Plug-and-Trust adds the means for them to verify each other. This module covers the mechanisms behind that and what has to be in place before deployment.

## Security in the protocol

Many older device interfaces had security added late, if at all. SDC builds it into the communication protocol. Once two participants have found each other, every exchange of clinical data is authenticated, authorised and encrypted by default, without relying on configuration.

The exception is ad-hoc discovery. The multicast Hello and Probe messages are sent before any secure channel exists, so what a device says about itself during discovery must be treated as untrusted until the peer has been authenticated.

Security that is designed in also matters for compliance. The EU MDR expects it, as does the EU CRA for non-medical connected products in the same ecosystem (see Module 6), and it matches what secure development lifecycle standards such as IEC 62443-4-1 require.

A device that cannot prove its identity and its permitted role should not be on the clinical network.

## The trust model

SDC security uses a small number of established mechanisms.

- **Mutual TLS** (version 1.2 or later). Every connection is encrypted and both sides authenticate. There are no anonymous participants.
- **X.509 certificates.** Each device holds a certificate that proves its identity, issued and managed within a trust hierarchy.
- **Extended Key Usage (EKU).** Entries in the certificate state which roles a participant may take, for example consuming data or invoking an operation. This gives authorisation in addition to identity.

Certificates establish who a participant is, EKU establishes what it may do, and mutual TLS enforces both before clinical data is exchanged.

## Managing trust over time

Certificates and roles depend on the lifecycle behind them: issuing, distributing, renewing and revoking. A network in which any device can claim any identity is exposed, so trust management has to be planned as part of an SDPi deployment. It also takes operational discipline. Expired, revoked and misconfigured certificates are a common reason for trust relationships to fail.

## Threats and controls

Different threats need different kinds of control.

| Threat | What it looks like | Main controls |
|--------|--------------------|---------------|
| **Device spoofing** | An attacker impersonates a legitimate device to inject or read data. | Mutual TLS with X.509 identity, and EKU authorisation |
| **Man-in-the-middle** | Messages are intercepted or altered in transit. | Mutual TLS |
| **Data exposure** | Patient data is read by someone not entitled to it. | Encryption in transit, and EKU authorisation |
| **Denial of service** | The network or a device is flooded, and critical systems become unavailable. | Network segmentation, rate limiting and monitoring |
| **Certificate mismanagement** | Expired, revoked or misconfigured certificates break trust or leave gaps. | Certificate lifecycle management |
| **Legacy devices** | Older equipment without these security functions is on the same network. | Isolation, or a gateway that authenticates on the device's behalf |

Authentication and encryption do not protect availability. A service that is authenticated and encrypted can still be flooded. Certificates do not secure legacy devices either, because those devices cannot take part in the trust model.

## The gateway as a trust boundary

The hardest security boundary in a deployment is where SDPi meets other systems. SDPi requires certificate-based mutual authentication, and the systems it connects to may offer less.

- **Sensors on weaker links.** Bluetooth Low Energy, for example, offers encryption at pairing level and no certificate-based mutual authentication. A gateway that brings such devices into an SDPi network has to authenticate and authorise their data again before it enters the trusted network.
- **Enterprise systems.** A gateway that translates SDPi to HL7 V2 or FHIR connects a strongly authenticated network to enterprise systems that have a different security model.

The security of the gateway determines the security of the whole chain, and a weak gateway undermines the controls on the SDPi side. Treat the gateway as a security-critical component.

## Network architecture

The architecture of the deployment matters as well as the protocol: segmentation to isolate the point-of-care network, zones and conduits as described in IEC 62443, hardening of gateways, and monitoring. These measures limit the damage if a single control fails.

## Security and clinical usability

Security controls have to work in clinical practice. A device that is secure but cannot be used in an emergency creates a hazard of its own. Choose controls that are strong and also realistic to operate: automated certificate lifecycle in place of manual steps, sensible defaults, and trust that is established by design, so that clinical staff do not have to deal with it.

---

Next: [Module 8 · Alerting 101](module-8-alerting-101.md)
