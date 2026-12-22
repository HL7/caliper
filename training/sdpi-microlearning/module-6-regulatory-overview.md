# Module 6 · Regulatory Overview

- **Phase:** 3, Deployment Readiness
- **Duration:** about 10 minutes
- **Audience:** regulatory, quality, product and architecture roles
- **Prerequisites:** none (M1 helpful)

**Objective:** set out what SDPi conformance does and does not mean for regulatory purposes.

After this module you can:

- explain why conformance to a standard is not regulatory clearance;
- explain how interoperability evidence contributes to a submission;
- explain why each product needs its own risk-based regulatory strategy.

[← M5 Gazelle & Caliper Testing](module-5-gazelle-caliper-testing.md) · [Series overview](README.md) · Next: [M7 Cybersecurity & Plug-and-Trust →](module-7-cybersecurity-plug-and-trust.md)

---

> **Not legal or regulatory advice.** This module gives engineering, product and regulatory teams a shared understanding. It is not regulatory advice. Requirements differ by device class, by the claims made and by jurisdiction. Confirm the specifics with your regulatory function and the relevant authority.

SDPi work produces strong evidence of interoperability. The risk lies in how that evidence is described. This module helps teams make accurate claims.

## Conformance is not clearance

Conformance to a standard is not regulatory clearance. Conformance to SDPi shows that a device behaves as the profile requires. It does not, by itself, make the device approved, cleared or safe for a particular clinical use. Conformance evidence is an input to a regulatory submission and does not replace one.

## Interoperability claims need boundaries and evidence

An interoperability claim is a claim about the behaviour of a system, and regulators expect it to be bounded and supported by evidence. The statement that a device is interoperable says little unless it also states with what, under which profile and options, for which functions, and within which system boundary. A defensible claim starts from a precise boundary: what the device is responsible for and what it is not.

Compare two claims. A vague one: "The device is SDC/SDPi interoperable." A bounded one: "The device implements the SDPi [profile and options], acting as a provider of [these functions], verified against [these test definitions]. The behaviour of a system that combines it with other devices is outside the device's own claims." The second can be audited, and it is clear about its limits.

## What testing to the interface covers

Testing to the interface means verifying that a device implements the SDPi interface correctly: the right transactions, the right MDIB content and conformant behaviour at the boundary. This is necessary.

It does not cover the clinical safety and effectiveness of a system function delivered by several devices, the behaviour of the other participants, or the risks that arise only when devices are combined in a particular clinical workflow. Interface conformance is necessary for a clinical claim but not sufficient.

## What "submission ready" should mean

| It should mean | It should not mean |
|----------------|--------------------|
| Structured conformance and interoperability evidence exists | The device is cleared or approved |
| System boundaries and claims are defined | Conformance alone proves clinical safety or effectiveness |
| The evidence contributes to a submission package | No product-specific risk analysis is needed |
| Standards used can be traced to the claims made | The same package works unchanged in every market |

Use the term with care, and state what the SDPi evidence does and does not establish.

## Plug-and-Trust and regulators

Whether a regulator such as the FDA will clear or approve a "Plug-and-Trust device" as such is an open question in the community. Plug-and-Trust describes devices that join a network and cooperate automatically, with trust established by design. Regulators evaluate defined devices that make defined claims and have defined risk controls. The difficulty is less in the technology than in assigning accountability and risk control for a system whose composition is not known in advance.

For now, the realistic path is clearance product by product for devices that support SDPi functions, while the assurance of the combined system develops together with regulatory thinking.

## Conformance, risk controls and claims

Three things depend on each other.

- **Conformance.** The product implements SDPi correctly, verified by the testing described in Module 5.
- **Risk controls.** The manufacturer identifies and mitigates the hazards that the product introduces or relies on, including those at the interoperability boundary. Alerting is a clear example (see Module 8).
- **Product claims.** What the manufacturer tells the market and the regulator, within the limits set by the first two.

Claims have to be supported by risk controls and conformance evidence, and must not go beyond them.

## Frameworks you will meet

These regulations and standards are commonly relevant to connected, interoperable medical devices. Identify the ones that apply to your device and market.

| Framework | Subject |
|-----------|---------|
| **EU MDR** | Medical Device Regulation: general safety and performance requirements, including IT security |
| **EU CRA** | Cyber Resilience Act: security obligations for connected products. Products covered by the EU MDR or IVDR are excluded (Art. 2(2)), so the CRA adds no obligations for the medical device itself. It can still apply to other, non-medical connected products in the same ecosystem. |
| **IEC 62443-4-1** | Secure product development lifecycle |
| **IEC 81001-5-1** | Security of health software across the product lifecycle |
| **IEC TR 60601-4-5** | Safety-related technical security specifications for medical devices |
| **IEC 80001-1** | Risk management for IT networks that incorporate medical devices |
| **ISO/IEC 27001** | Information security management |
| **FDA cybersecurity guidance** | Premarket and postmarket cybersecurity, including patching and vulnerability disclosure |

## SDPi in a regulatory evidence strategy

SDPi conformance and interoperability testing are inputs to the evidence package. They show that the interface behaves in a disciplined, standards-based way. Treat them as one part of a risk-based strategy for the specific product, together with your own hazard analysis, clinical evaluation and security case.

Two practices help. First, involve the regulatory function when use cases and claims are being chosen, so that the claims strategy guides the engineering work. Second, collect evidence as the work proceeds: test reports, the rationale for the MDIB design, and traceability from profile requirements to verification results. Evidence reconstructed at submission time is weaker and costs more.

---

Next: [Module 7 · Cybersecurity & Plug-and-Trust](module-7-cybersecurity-plug-and-trust.md)
