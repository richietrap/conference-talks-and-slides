# Resilience Is Not a PDF - Explanatory Notes

These notes are designed for readers who want the substance of the talk. They follow the slide flow and expand the key ideas in a way that is useful for people who were unable to attend the conference or who want to revisit the material afterwards.

## Slide 1 - Resilience Is Not a PDF

The talk starts from a simple distinction: having a recovery plan is not the same as having proven recovery capability. Policies, disaster recovery plans, business continuity documents, and supplier assurance forms can all describe what should happen, but they do not prove that recovery will still work when a situation is **severe but plausible**, cross-dependent, and under pressure.

The practical question for the rest of the talk is therefore: **can you prove that recovery works?**

## Slide 2 - Three incidents. One lesson.

Three different incidents are used to show why this matters. The 2022 Advanced ransomware incident affected systems used by healthcare providers and disrupted services including NHS 111. The 2023 British Library cyber-attack became a long recovery and rebuilding story rather than a simple restore-and-resume event. The 2024 CrowdStrike outage showed how a trusted supplier update could create global operational disruption across millions of Windows devices.

The incidents had different causes, but they expose the same resilience problem: assumptions that look reasonable on paper can fail when they meet real operational conditions. The question is no longer only whether a plan exists, but whether the organisation has evidence that the plan works.

## Slide 3 - The question changed

Traditional resilience discussions often start with: **"Do we have a plan?"** The talk argues that a stronger question is: **"Show me the recovery evidence."**

That means asking when a service was last restored, what data state came back, who validated the result, what failed during the exercise, what changed afterwards, and when the organisation will test it again. A plan describes intent. Evidence demonstrates capability.

## Slide 4 - Why now?

The talk uses regulation and assurance as pressure rather than as the main event. It points to four forces: the UK Cyber Security and Resilience Bill, FCA/PRA operational resilience expectations, EU DORA, and growing dependence on critical third parties such as cloud providers, SaaS platforms, MSPs, and identity services.

These regimes are not interchangeable, but they push organisations toward a similar practical challenge: understand what matters, map the dependencies that support it, test severe but plausible disruption, and retain evidence that recovery is real.

## Slide 5 - Scope sanity check

This is not presented as a legal or compliance comparison, and it does not claim that one checklist or spreadsheet can satisfy every regulator. It is also not an argument for reckless production chaos engineering.

Instead, the focus is a practical resilience engineering approach: **Map, Test, Prove**. The aim is to move from paper confidence to tested confidence.

## Slide 6 - The evidence gap

The evidence gap appears when a recovery statement is stronger than the proof behind it.

For example, **"we can recover in four hours"** is a claim. A timestamped restore test that records scope, restored state, validation, and failures is evidence. **"Our cloud provider is resilient"** is a claim unless the organisation understands the relevant region, identity path, data flows, failover route, and shared dependencies. **"Backups are tested"** is incomplete unless restored data, permissions, application behaviour, transactions, and business validity are also checked where relevant.

The practical job is therefore to find the assumptions hidden inside recovery claims and test whether they are true.

## Slide 7 - Map. Test. Prove.

The central framework has three steps:

- **Map:** identify the critical service and the systems, data, identity, suppliers, people, and processes that support it.
- **Test:** validate severe but plausible failure scenarios at an appropriate and safe level of realism.
- **Prove:** capture evidence, document gaps, assign ownership, and set a retest date.

The framework is intentionally lightweight. Teams do not need perfect maturity or expensive tooling to begin. One service, one scenario, and one evidence trail can be enough to start a useful improvement loop.

## Slide 8 - Start with the service, not the server

Resilience is about service flow rather than isolated assets. A payments service, for example, may depend on an application, API gateway, database, identity provider, DNS, payment processor, fraud service, cloud platform, support process, and people who know how to recover it.

Starting from the business service helps reveal dependencies that an asset inventory alone may miss. A useful question is: **which dependency breaks this service first?** The answer may be identity, DNS, a supplier, or a human recovery process rather than the application itself.

## Slide 9 - Build a resilience graph

A resilience graph makes those dependencies visible. It does not need to be a perfect enterprise architecture diagram. Its purpose is to connect a critical service to the components and evidence paths that determine whether it can recover.

Useful questions include: where is the single point of failure? Which dependency is shared across several critical services? Which assumptions should be tested? What evidence would prove successful recovery? The CrowdStrike outage is used here as an example of how dependency concentration in a trusted component can become an operational resilience issue at scale.

## Slide 10 - Scale testing safely

The talk explicitly rejects the idea that resilience testing must mean immediately breaking production. Testing should increase in realism only when it is justified and controlled.

A sensible progression is:

1. **Tabletop:** test decisions, ownership, communications, and escalation.
2. **Lab or staging:** validate tooling, logs, access, and restore procedures.
3. **Limited production checks:** use low-risk and read-only validation where possible.
4. **Controlled live exercise:** only with appropriate authorisation, safeguards, and rollback.

The principle is: **test the assumption, not the organisation's tolerance for unnecessary outage.**

## Slide 11 - Scenario 1: Identity fails before the app fails

Recovery can fail even when the application, infrastructure, and backups are still available. An SSO outage, MFA disruption, or privileged access lockout may prevent engineers from reaching the tools they need to restore service.

The test is therefore not simply whether identity can be disabled in an emergency. It is whether the organisation has a controlled break-glass path: appropriate emergency accounts, secure storage, approval, logging, and post-use review. If the only recovery method is to weaken security and hope for the best, the recovery process is improvisation rather than resilience.

## Slide 12 - Scenario 2: The system is up, but the data is wrong

Availability does not guarantee trustworthy recovery. A system can appear healthy while its underlying data is corrupted, inconsistent, or no longer trustworthy.

A stronger test asks whether the organisation can detect corruption, identify a known-good recovery point, restore the correct state, and validate that state afterwards. Evidence may include checksums, restore logs, database consistency checks, reconciliations, known-good recovery points, and business-owner sign-off. The goal is not merely to bring the system back, but to bring it back **trustworthy**.

## Slide 13 - Scenario 3: Supplier failure becomes your incident

Modern services often depend on cloud providers, SaaS platforms, MSPs, identity services, hosting companies, payment providers, and other third parties. The supplier may own the outage, but the organisation still owns the impact experienced by its users and stakeholders.

A resilience test therefore needs to ask more than whether the supplier can recover. Can the organisation contact the supplier quickly? Understand its own exposure? Invoke a workaround? Obtain useful evidence? Communicate clearly? If the supplier is compromised, does the organisation know what access the supplier had? Third-party resilience is therefore also about technical access paths, logs, emergency contacts, shared responsibility, and fallback options.

## Slide 14 - Build an evidence pack, not a bigger policy

The **Prove** stage is about creating a small, maintainable evidence pack linked directly to the service and the test.

Useful fields include the service owner, impact tolerance, dependency map, scenario tested, participants, evidence captured, failures found, risk decisions, remediation, and retest date. This turns resilience testing into something that engineering teams, boards, auditors, customers, and assurance functions can inspect and discuss using the same evidence.

The British Library example reinforces why this matters: recovery may become a long rebuild rather than a quick technical restoration. Good evidence helps reveal what is genuinely recoverable, what remains fragile, and what needs redesign.

## Slide 15 - The 20-minute resilience field kit

For teams that want to start without creating a large programme, the talk proposes a simple field kit:

- one service map,
- one severe but plausible scenario,
- one test record,
- one retest date.

The aim is deliberately modest. A failed test is useful because it exposes a weakness before the real incident - but only if the result changes the roadmap and is tested again.

## Slide 16 - Monday morning checklist

The immediate action plan is to pick one critical service and its accountable owner, draw the dependency chain, choose one severe but plausible scenario, define safe testing limits, run a tabletop or lab validation, and capture timestamped evidence.

Any gaps should have an owner, a fix date, and a retest date. The point is not to "boil the ocean". It is to create one repeatable improvement loop that can later be expanded to other critical services.

## Slide 17 - Practical resilience is the recovery you can prove

The closing argument is that resilience should not be measured by the quality of the document an organisation can produce. It should be measured by the recovery capability it can demonstrate.

Regulation may increase the pressure to show resilience, but engineering evidence is what makes the claim credible. The practical warning is simple: **do not wait for the incident to discover that the recovery plan was only a PDF.**

## Slide 18 - References

The reference slide records the main sources used for the incident and regulatory context, including Microsoft material on the CrowdStrike outage, the Information Commissioner's Office material on Advanced, British Library recovery updates, UK Cyber Security and Resilience Bill material, FCA operational resilience guidance, and DORA-related guidance.

The regulatory material is included as context for the resilience engineering problem rather than as legal advice.

## Slide 19 - Slides, summary, and other talks

The final slide points readers to the public `conference-talks-and-slides` repository, where this talk sits alongside other conference materials. The public version of the repository is intended to provide the slide deck, explanatory notes, and references.
