# Module 5 · Intro to Gazelle and Caliper Testing

- **Phase:** 2, Implementation Readiness
- **Duration:** about 10 minutes
- **Audience:** developers, testers, technical leads and product managers
- **Prerequisites:** M4

**Objective:** show how testing supports SDPi adoption, from development to deployment.

After this module you can:

- name the stages of SDPi testing and what each one demonstrates;
- explain what Gazelle and Gemini are, and which tools are used for testing;
- decide what to test first in your own implementation.

[← M4 But Where Do I Start?](module-4-where-to-start.md) · [Series overview](README.md) · Next: [M6 Regulatory Overview →](module-6-regulatory-overview.md)

---

*Technical validation pending: this module is being reviewed by Vector Informatik.*

A profile is useful only if conformance to it can be demonstrated. This module introduces the tools and events used to test SDPi implementations and explains why testing should start early.

## Why structured testing matters

Interoperability defects are cheap to find in a test environment and expensive to find at a customer site. The defects that cost the most time are discovery misconfiguration, latency of live data and mismatched MDIB handles. All three can be found early with the right tools.

SDPi testing is built on published test definitions. Each one states the preconditions, the steps and the observable behaviour that a conformant implementation must show. Because the definitions are shared, two vendors that have never worked together test against the same criteria, and a customer or a regulator can see what a passed test means. The tests can also be repeated at any time.

Teams that test discovery and measure latency from the start avoid meeting these problems for the first time during integration.

## Gazelle

**Gazelle** is the open test platform used by the IHE community. It manages test definitions, the registration of participants, conformance checks and the organisation of testing events. SDPi is an IHE profile family, so Gazelle is the platform used for SDPi testing at IHE Connectathons.

## Gemini and Caliper tooling

**Gemini** is not a test tool. It is the joint HL7 and IHE device interoperability programme under which the SDPi profiles, their test plans and the plugathons are developed. The tools are separate: the Gazelle platform used at IHE Connectathons, and the open-source SDC tools that the community brings to plugathons, for example the `SDCcc` conformance checker and the `sdc11073` and `SDCri` reference implementations.

Tooling hosted by Caliper for the SDPi community is planned. For a product team this changes little: build against the standard and the published test definitions, and expect the supporting tools to improve over time.

## The testing stages

Testing moves from preparatory work on your own to multi-vendor events and formal assessment.

| Stage | What happens | What it demonstrates |
|-------|--------------|----------------------|
| **Preparatory testing** | You test against the published test definitions, on your own or with a partner system, before any event. | The implementation passes the defined tests. |
| **PAT (Plugathon)** | An informal event for developers. Implementers bring systems that are still in development, resolve technical issues together and improve test cases and tooling. | The implementation works with others, and you know what to fix. |
| **CAT (Connectathon)** | A formal IHE testing event. Vendors run monitored conformance and interoperability tests against each other, managed in Gazelle. | The implementation passed supervised tests with several partners. |
| **CA (Conformity assessment)** | A formal evaluation of a product's conformance. | Conformance has been independently assessed. |
| **Projectathon** | A testing event organised for a specific deployment project or programme. | The implementation meets the requirements of that project. |

PAT and CAT are the names of events. Testing on your own and with a partner is how you prepare for them. The exact scope of each stage in the Caliper programme is still being defined. The order (preparatory testing, plugathon, connectathon, conformity assessment) is stable.

## What testing events add

At a plugathon or a connectathon your implementation meets many others. Differences appear that do not show in a lab: an MDIB modelled in a slightly different way, discovery behaviour in edge cases, mismatches in alerting. Teams usually leave with a list of fixes and with contacts among the other implementers.

## What to test first

- **Discovery.** Verify WS-Discovery (multicast routing, network adapter, firewall) before building features. Discovery failures often produce no error message and are slow to diagnose.
- **Latency.** Measure the delivery of live data as soon as a provider and a consumer exist. Waveform performance depends on the batch size chosen.
- **Connection robustness.** Check stability with one device and with several, and check reconnection behaviour.
- **Metadata and semantics.** Check units, accuracy and acquisition intervals, and check that the MDIB metadata matches the real device.
- **Waveform integrity.** Check sample order and sampling rate, and check for duplicates and gaps in the timestamps.

Run these tests continuously. Add the conformance tests to the regular regression suite and repeat them after every change to the MDIB. A test that runs once before an event finds the defects present on that day. The same test in continuous integration finds regressions for the life of the product.

## How to take part

Build against the current test definitions. Test on your own with the open-source SDC tools and reference implementations, and test against a partner system. Bring the implementation to a plugathon to work through issues with other implementers. Then take part in Connectathon testing and, where relevant, in a projectathon. Upcoming events can be asked about on the [Caliper mailing list](https://lists.hl7.org/wws/info/caliper-accelerator).

---

Next: [Module 6 · Regulatory Overview](module-6-regulatory-overview.md), the first of the Deployment Readiness modules. If you are following the Implementation Readiness phase, you can go to [Module 9 · Implementation Pathways](module-9-implementation-pathways.md) first.
