# Module 9 · Implementation Pathways and Ecosystem Resources

- **Phase:** 2, Implementation Readiness
- **Duration:** about 15 minutes
- **Audience:** vendors and teams preparing to run an SDPi project
- **Prerequisites:** M4 (M5 helpful)

**Objective:** turn orientation into a product enablement plan with dates.

After this module you can:

- choose an initial implementation strategy for your product;
- decide which capabilities to build and which to source;
- plan the next three to six months with realistic milestones.

[← M8 Alerting 101](module-8-alerting-101.md) · [Series overview](README.md)

---

Modules 1 to 4 gave the orientation, Module 5 showed how work is verified, and Modules 6 to 8 covered regulation, security and alerting. This module brings them together into a plan: what to build, what to source, which skills are needed and in what order to proceed. [Module 4](module-4-where-to-start.md) was about where to start. This module is about execution.

## Four questions

A team is ready to implement when it can answer four questions: what it is building, how it will obtain the SDC connectivity, who will do the work, and on what timeline. The sections below take them in turn.

## Build or buy

SDC is a substantial technology. It involves SOAP web services (MDPWS), WS-Discovery, security and the MDIB model, so building an implementation from nothing is a large undertaking.

| | Build in-house | Adopt a stack (commercial or open source) |
|---|----------------|-------------------------------------------|
| **Suits** | Products where SDC is core intellectual property, or where full control or a very small embedded footprint is needed | Products where SDC is a means to an end, and speed and lower risk matter more |
| **Benefit** | Full control and optimisation | Shorter time to market, an implementation already tested by others, community support |
| **Cost** | High effort and deep expertise, and every defect is yours to find | Licence or integration effort, and some constraints |
| **How common** | Rare, and usually a later step | The usual starting point |

For most teams the practical course is to start from an existing stack, get to interoperability quickly, and build custom parts only where there is a specific reason.

## Libraries and stacks

Both open-source and commercial options exist.

- **Open source.** Implementations such as `sdc11073` (Python) and `SDCri` (Java) are well suited to prototypes, consumers, simulators and test tooling.
- **Commercial.** Several vendors offer SDC stacks and integration kits, including C++ stacks for embedded products and development processes aligned with IEC 62304.

This series does not list or recommend individual commercial products. Evaluate the options against your platform, the safety class of your software, the footprint you can afford and the support you need.

Some teams use two stacks: one in a scripting language for prototyping and simulators, and one in C++ for the embedded product. This also shows early that two independent implementations interoperate.

## Integration architecture

Module 0 described three connectivity options (external connectivity module, native connectivity and connectivity gateway), which can coexist in one installation. For most products the gateway is the connection to the enterprise through HL7 V2 or FHIR, and the security boundary it creates needs particular care (see Module 7). Design the MDIB before committing to a pattern.

## Skills

An SDPi project typically needs:

- **Knowledge of the standards.** At least one person who understands the MDIB, BICEPS and discovery in depth.
- **Networking and security.** WS-Discovery, TLS, PKI and certificate lifecycle (see Module 7).
- **Embedded and systems engineering,** if the target is constrained hardware.
- **Test engineering,** to carry the testing stages of Module 5.
- **Regulatory, clinical and safety input,** especially for alerting and for product claims (see Modules 6 and 8).

Decide early which of these you will build up internally and which you will source externally.

## Testing in the plan

Include the testing stages of Module 5 in the plan from the start. Test on your own and with a partner as you build, take part in a plugathon (PAT) and in Connectathon testing (CAT), and plan for conformity assessment (CA). Have at least one multi-vendor testing event behind you before the first customer deployment.

## A staged roadmap

1. **Foundations.** Design the MDIB. Verify WS-Discovery (multicast, network adapter, firewall). Set up a provider and a consumer that authenticate each other with mutual TLS, using development certificates with the right EKU entries, and measure the latency of live data.
2. **Working prototype.** Implement the target profiles. Build a simulation mode, so that development and testing do not depend on physical devices. Test against the published test definitions.
3. **Hardening.** Put the production certificate lifecycle in place (issuing, renewal and revocation), and test how the system behaves when trust fails, for example with an expired or revoked certificate. Model alerting with care. Keep the configuration in one documented place.
4. **Interoperability evidence.** Take part in a plugathon, then in Connectathon testing or a projectathon, and fix what those events reveal.
5. **Deployment readiness.** Complete conformity assessment, settle how the regulatory evidence is presented (see Module 6) and plan the rollout.

Turn these stages into milestones with dates for the next three to six months. Plans most often fail because discovery, latency and testing work is postponed until integration, when problems cost more to fix.

## Three things to do early

- **Start with the MDIB.** It is the interface that every consumer relies on, so design it before writing much code.
- **Test discovery and latency first.** They cause the most lost time when left until late.
- **Build a simulation mode.** Development, testing and demonstrations should not depend on a specific device being available.

---

This is the last module of the series. To review a topic, return to the [series overview](README.md). Questions can be asked on the [Caliper mailing list](https://lists.hl7.org/wws/info/caliper-accelerator).
