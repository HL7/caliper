# Module 4 · But Where Do I Start?

- **Phase:** 1, Getting Started
- **Duration:** about 15 minutes
- **Audience:** vendors and teams beginning an SDPi initiative
- **Prerequisites:** M1 to M3

**Objective:** give each role a practical starting point and identify the first decisions a team has to make.

After this module you can:

- identify the first steps for your role;
- name the decisions that have to be made before implementation starts;
- find resources and contacts in the Caliper community.

[← M3 Interoperability Landscape](module-3-interoperability-landscape.md) · [Series overview](README.md) · Next: [M5 Intro to Gazelle & Caliper Testing →](module-5-gazelle-caliper-testing.md)

---

Modules 1 to 3 explained what SDPi is, how it connects devices and where it fits. This module is about how a team gets started.

## There is no single first step

The right first step depends on your role. A regulatory lead, a firmware engineer and a product manager need different things at the start. Find your role in the table below, then work with the rest of the team towards the shared decisions at the end of this module.

The aim at this stage is implementation readiness, which means a shared understanding and a few firm decisions, so that implementation can start without having to be redone later. It does not yet mean implementing SDPi.

## Getting started by role

| Role | First task | Where to look |
|------|------------|---------------|
| **Management** | Understand the strategic case, and commit a budget and a timeline. | M1 (why it matters now), M3 (clinical value) |
| **Product** | Define which clinical use cases and which of the four profiles the product must support. | M2b (Big 4), M3 (care settings) |
| **Architecture** | Choose the connectivity option (external module, native or gateway) and the connection to the enterprise. | M0 (three options), M3 (gateways) |
| **Development** | Try out a stack, design the MDIB first, and set up a provider and a consumer. | M2a (MDIB), M9 (libraries) |
| **QA and test** | Plan how conformance and interoperability will be verified, from the start of the project. | M5 (testing) |
| **Regulatory and quality** | Define the evidence and claims strategy, and keep conformance and clearance apart. | M6 (regulatory overview) |
| **Clinical and safety** | Tie the work to real clinical scenarios and to risk control, especially for alerting. | M3 (care settings), M8 (alerting) |

## Four stages

Teams usually move through four stages, each with an exit criterion.

1. **Explore.** Build a shared vocabulary and a realistic picture of SDPi. Move on when leadership and the core team can explain the value and the four profiles in their own words.
2. **Orient.** Map SDPi to your product, use cases and constraints. Move on when you have chosen the target profiles, a connectivity option and the clinical scenarios to support.
3. **Prototype.** Set up a minimal provider and consumer that authenticate each other, design the MDIB and show that discovery works. Move on when two participants exchange data, ideally using two different implementations.
4. **Reach readiness.** Plan the testing, the production security set-up and the regulatory approach, and write an implementation plan with dates. Module 9 covers the plan.

A good first reference is the overview in the [IHE SDPi specification](https://profiles.ihe.net/DEV/SDPi/index.html), which introduces the use cases, the standards family and the four profiles.

## Common false starts

- **Writing code before choosing use cases.** Without a defined clinical scenario, the MDIB takes its shape from the codebase and has to be redesigned later.
- **Treating SDPi as one more message format.** A team that thinks in HL7 V2 messages will miss the service-oriented, two-way nature of SDPi and will pay too little attention to discovery, subscriptions and context.
- **Postponing security.** Certificates, identity and authorisation shape the architecture, and adding them afterwards is difficult.
- **Leaving testing until integration.** Problems with discovery, latency and mismatched handles are cheap to find early and expensive to find late (see Module 5).

## What enabling a product involves

Enabling a product takes more than writing code.

- **Education.** The team needs a shared baseline. This series is one part of that.
- **Libraries and stacks.** Existing SDC implementations can be reused (see Module 9).
- **Tools.** Test tools and simulators check behaviour before deployment (see Module 5).
- **Community events.** At plugathons and connectathons you test against other vendors' implementations.

## Where to find help

- **The Caliper community.** Questions can be asked on the [Caliper mailing list](https://lists.hl7.org/wws/info/caliper-accelerator), where other members have often met the same problem.
- **The wider community.** The SDC, SDPi and IHE communities, including OR.NET, publish reference material and run the testing events.
- **Testing resources.** Gazelle, the open-source SDC tools, plugathons and connectathons (see Module 5).

## Four decisions to make first

Make these four decisions explicit and write them down.

1. **Scope.** Which clinical use cases and which of the four profiles are in the first version? Every function you leave for later reduces the work now.
2. **Connectivity option.** External module, native or gateway (see Module 0)? This is the hardest decision to reverse, because it affects hardware, certification and cost.
3. **Build or buy.** Will you adopt an existing stack or build your own (see Module 9)? This sets the timeline and the maintenance effort for years.
4. **MDIB ownership.** Who owns the MDIB design, and when is it reviewed? The MDIB is the product's public contract, and without an owner it tends to be redesigned.

Other choices can change later. These four determine the cost of what follows.

This module is about finding a starting point and making the first decisions. Execution (build or buy, libraries, architecture patterns and a roadmap) is the subject of [Module 9](module-9-implementation-pathways.md).

---

Next: [Module 5 · Intro to Gazelle & Caliper Testing](module-5-gazelle-caliper-testing.md)
