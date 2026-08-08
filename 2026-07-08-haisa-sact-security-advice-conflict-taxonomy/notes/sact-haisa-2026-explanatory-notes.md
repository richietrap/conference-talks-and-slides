# SACT: A Security Advice Conflict Taxonomy — Explanatory Notes

These notes are designed for readers who want the substance of the HAISA 2026 presentation. They follow the slide flow and expand the key ideas in a reader-facing format, rather than reproducing the raw speaker script.

## Slide 1 — Title and opening

This talk presents **SACT: A Security Advice Conflict Taxonomy for Evaluating the Coherence of Password and MFA Guidance**.

The central argument is that conflicting public-facing security advice is not just a documentation inconvenience. It is a human-aspects cybersecurity problem, because users and practitioners are often expected to interpret differences between sources that appear authoritative but do not always say the same thing.

## Slide 2 — Why this matters

Public cybersecurity guidance is intended to help people act safely. In practice, users rarely encounter only one source of advice. They may see standards, government guidance, platform instructions, institutional rules, workplace policy, and consumer-facing advice pages.

These sources can differ in specificity, hierarchy, caveats, and apparent authority. When that happens, the user is not simply following advice. They are interpreting a guidance ecosystem. The more inconsistent that ecosystem becomes, the more interpretive burden shifts onto the user.

## Slide 3 — Human-aspects and sociotechnical framing

The talk frames contradictory advice as both a human-aspects and sociotechnical issue.

From the human-aspects perspective, inconsistent guidance can increase cognitive load, create uncertainty, and make it harder for users to decide what the right action is. From the sociotechnical perspective, these inconsistencies emerge from interactions between standards, institutions, policies, platforms, and everyday professional activity.

The problem is therefore not only whether one recommendation is technically correct. It is whether the broader guidance environment supports people in making secure decisions.

## Slide 4 — Research gap and contribution

Prior work has already shown that security advice can be contradictory. This study focuses on a narrower contribution: how to audit current public-facing guidance across selected jurisdictions in a structured way, and how to describe the different kinds of inconsistency that appear.

The paper makes four linked contributions:

- a bounded documentary audit of public guidance,
- the Security Advice Conflict Taxonomy (SACT),
- proposition-level and topic-level metrics,
- and a design implication: hierarchical disclosure.

The aim is not simply to collect examples of disagreement, but to provide a method for classifying and measuring the coherence of advice.

## Slide 5 — Study design and corpus

The study uses a deliberately bounded and purposive corpus rather than attempting to collect every piece of password or MFA guidance available online.

The corpus contains 13 documents: 10 in the core corpus and 3 in a password contrast set. The core corpus includes guidance from sources such as NIST, FTC, NCSC, and ACSC/Cyber.gov.au. The contrast set includes institutional password-policy examples from Maryland, Virginia, and the DHS SEVP Portal.

The contrast set matters because password guidance is an area where legacy operational requirements may remain in use even after newer standards have moved on.

## Slide 6 — Method overview

The method treats guidance documents as recommendation datasets.

The unit of analysis is the **recommendation unit**: the smallest text span expressing actionable security guidance. These units are extracted and normalised into fixed propositions, such as password rotation, composition, length, passphrases, password managers, reuse, general MFA use, SMS, email, authenticator apps, security keys, and passkeys.

Each document’s stance is then consolidated at proposition level and compared pairwise with other sources. The analysis uses conflict and ambiguity metrics to move beyond anecdotal examples and provide a more systematic comparison.

## Slide 7 — SACT: the taxonomy

SACT is needed because not every difference between sources is a direct contradiction.

The taxonomy distinguishes:

- **Direct binary conflict (DBC):** one source says to do something while another says not to do it.
- **Granularity gap (GG):** sources broadly align but differ in specificity.
- **Contextual divergence (CD):** differences reflect audience, assurance level, or operational context.
- **Obsolescence lag (OL):** older norms persist beside newer guidance.
- **Critical-caveat omission (CCO):** a missing caveat materially changes interpretation.

This distinction matters because different kinds of inconsistency require different responses. Some require updating or harmonising guidance. Others require clearer context, tiering, or caveats.

## Slide 8 — Results overview

At topic level, password guidance was more conflict-heavy than MFA guidance.

The password corpus produced a conflict rate of **0.235** and an ambiguity score of **0.444**. MFA produced a lower conflict rate of **0.091** and an ambiguity score of **0.368**.

The important point is not only that passwords showed more direct conflict. The two topics showed different inconsistency patterns. Password guidance contained concentrated direct conflict around specific propositions, while MFA guidance was less directly contradictory but still fragmented in how it communicated hierarchy and relative strength.

## Slide 9 — Password findings

Password guidance showed partial convergence combined with concentrated conflict.

There was broad movement toward longer passwords or passphrases, password-manager support, and discouraging reuse. However, the strongest conflicts appeared around routine password rotation and composition rules.

Modern standards-oriented guidance rejects preset periodic password changes unless there is evidence of compromise, but some institutional policies still require routine changes such as 90-day rotation. Composition rules show a similar pattern: newer standards discourage arbitrary complexity requirements, while some institutional policies still require mixtures of uppercase letters, lowercase letters, numbers, and symbols.

This is a strong example of **obsolescence lag**, where legacy policy persists beside newer guidance.

## Slide 10 — MFA findings

MFA guidance was less conflict-heavy overall, but it remained fragmented.

Most sources agree that MFA should be enabled. The inconsistency becomes more visible when the question shifts from whether to use MFA to which MFA method is acceptable, better, or best.

SMS is often presented as better than no MFA, but sources differ in how strongly they caveat it. Email-based authentication produced the strongest direct conflict in the MFA corpus. Other MFA differences were often better understood as hierarchy communication problems rather than simple contradictions.

## Slide 11 — Where conflict is concentrated

The stance matrix helps make the distribution of conflict visible.

For passwords, conflict clusters around rotation and composition. These are the areas where direct incompatibility is most concentrated. For MFA, the overall level of direct conflict is lower, with the clearest disagreement around email-based authentication.

Many other differences are not direct opposition. They are differences in granularity, caveats, context, or hierarchy. This matters because the appropriate response may not be to make all advice identical, but to communicate relative strength and context more clearly.

## Slide 12 — Main interpretation

The main interpretation is that passwords and MFA represent different forms of guidance fragmentation.

Password guidance shows the coexistence of updated standards and legacy policy. MFA guidance shows broad agreement at the top level, but weakly tiered communication underneath.

This leads to an important distinction: **substantive convergence is not the same as communicative convergence**. Sources may broadly agree on security direction while still presenting users with a fragmented advice environment.

## Slide 13 — Design implication: hierarchical disclosure

The practical design implication is hierarchical disclosure.

The argument is not that all public guidance must be identical. Different sources serve different audiences and assurance levels. However, guidance should make hierarchy and context more explicit.

For MFA, sources could distinguish between acceptable fallback methods, better everyday options, and best or phishing-resistant options. For passwords, guidance could make long passwords or passphrases the preferred baseline while clearly caveating or retiring legacy rules such as arbitrary composition requirements or routine expiry.

This would reduce the inferential burden currently placed on users and practitioners.

## Slide 14 — Limitations and next steps

The study is a bounded documentary audit, not a census of all public security advice.

It is limited to an English-language corpus and selected jurisdictions. It also does not directly measure user behaviour, self-efficacy, cognitive load, or fatigue. Its contribution sits earlier in the chain: identifying and classifying where the guidance environment is contradictory, ambiguous, or under-specified.

Future work could expand the corpus, add multi-coder reliability, validate the taxonomy behaviourally, and test whether hierarchical disclosure improves user understanding and decision-making.

## Slide 15 — Closing and questions

The closing message is that contradictory security guidance is part of the human-centred security problem.

If users are expected to act on advice, then the advice environment itself needs to be coherent enough to support action. With a bounded corpus, a taxonomy, and simple metrics, contradiction and ambiguity in public guidance can be mapped systematically.

The main takeaway is:

**Contradictory security guidance is a human-aspects problem that can be audited systematically.**
