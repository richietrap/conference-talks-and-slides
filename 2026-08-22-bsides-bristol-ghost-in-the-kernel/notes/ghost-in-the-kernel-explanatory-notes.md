# Ghost in the Kernel — Explanatory Notes

These notes are designed for readers who want the substance of the talk. They follow the slide flow and expand the key ideas in a way that is explanatory for readers who were unable to attend the conference or for public reference.

## Slide 1 — Ghost in the Kernel
This talk explores Bring Your Own Vulnerable Driver (BYOVD), Windows kernel-mode drivers, and the defensive implications of Microsoft's 2026 driver trust shift. The focus is on driver visibility, the difference between audit and enforcement, and practical hunting rather than exploitation.

## Slide 2 — What a driver actually does
A Windows driver allows the operating system to communicate with hardware or provide low-level operating-system functionality. Drivers are commonplace in graphics, networking, printers, VPN and security software, and specialist hardware. Because they operate below ordinary applications, they can be easy to overlook even though some run with high privileges.

## Slide 3 — Why kernel mode changes the stakes
User-mode applications operate within stronger operating-system constraints. Kernel-mode code has much deeper access to system internals, memory, devices, processes, and core behaviour. That privilege is necessary for many legitimate functions, but it also means a vulnerable driver can become a powerful security boundary problem.

## Slide 4 — Who is “bringing” the vulnerable driver?
BYOVD means **Bring Your Own Vulnerable Driver**. The attacker may introduce a legitimate but vulnerable driver or abuse one already present. The driver does not necessarily need to be malware; a genuine signed vendor driver can become dangerous when an attacker exploits vulnerable functionality exposed at kernel level.

## Slide 5 — A BYOVD attack from start to finish
The simplified attack path is: obtain sufficient local control, bring or locate a vulnerable driver, load it, abuse its vulnerable functionality, and use the resulting capability to interfere with security controls, telemetry, processes, or other protected system functions. From a defender's perspective, useful evidence includes the driver path, load event, signing context, and activity immediately around the driver load.

## Slide 6 — Known vulnerable drivers
The presentation highlights examples including `dbutil_2_3.sys`, `aswArPot.sys`, `RTCore64.sys`, `ThrottleStop.sys`, and `psmounterex.sys`. The examples illustrate that legitimate signed software can expose a powerful kernel attack surface and that older vulnerable drivers can remain operationally relevant years after disclosure. The 2026 example also demonstrates the security-versus-compatibility tension created when vulnerable legacy drivers are blocked.

## Slide 7 — Rogue’s Gallery: three cases, one pattern
BlackByte/RTCore64.sys, POORTRY/STONESTOP, and Lazarus/FudModule illustrate different manifestations of the driver trust problem. The common pattern is that attackers value driver paths because kernel-level capability can weaken endpoint security, visibility, and control. A valid signature is therefore useful evidence of provenance, but not proof of safe behaviour.

## Slide 8 — Why Windows trusts drivers at all
Driver signing helps establish provenance, integrity, and trust-chain information. It is an important part of the Windows driver security model. However, signing does not prove that a driver contains no exploitable logic, that it is safe in every context, or that it is appropriate for a particular estate. Defenders should combine signing information with behaviour, ownership, vulnerability data, and environmental context.

## Slide 9 — The legacy cross-signing problem
Older Windows signing mechanisms helped preserve compatibility with hardware and vendor software. That compatibility remains important for specialist and legacy environments, but the same legacy trust paths can preserve attack surface. The security problem is therefore not that every legacy driver is malicious; it is unmanaged trust and unresolved exposure.

## Slide 10 — What Microsoft changed in 2026
The presentation describes Microsoft's 2026 driver-policy change as a staged shift away from default trust in deprecated cross-signed kernel drivers. The model distinguishes modern WHCP-signed drivers, specific allowlisted legacy drivers, and non-compliant drivers that can first be audited and then blocked when enforcement is active. The change is therefore best understood as a trust transition rather than an instantaneous purge of every legacy driver.

## Slide 11 — Why not block everything immediately?
Drivers support real business functions including networking, backup, specialist hardware, security software, and engineering tooling. Blocking them without understanding dependencies can create operational disruption. Evaluation or audit mode provides a visibility window so organisations can identify affected drivers, remediate dependencies, and make controlled decisions before enforcement.

## Slide 12 — Evaluation → enforcement
The presentation explains the evaluation process using the Microsoft documentation available at the time of the talk: **250 hours of active use**, together with reboot criteria and the absence of policy violations. The practical point is that an endpoint can have the policy configured while still being in a transition state. Defenders therefore need to know whether a device is auditing or enforcing.

**Audit mode is visibility. Enforcement is protection.**

## Slide 13 — 3076 vs 3077: the aha moment
Code Integrity Event ID **3076** indicates that a driver would have been blocked under enforcement but was allowed because the system is auditing. Event ID **3077** indicates that a driver violated the enforcement policy and was actually blocked.

This creates a useful hunting distinction:

- **3076 = a future block that has not yet become protection**
- **3077 = enforcement has prevented the driver from loading**

Repeated 3076 events can help establish the legitimate legacy baseline. New, rare, unowned, or behaviourally correlated 3076 events can become higher-priority hunting leads.

## Slide 14 — Investigate one 3076 with me
A 3076 event should become the starting point for a structured investigation. Identify the driver, path, hash, signer, and loader; establish whether the associated product or hardware is approved; review its version, vulnerabilities, known abuse, and vendor guidance; measure prevalence; correlate with administrator activity, security-tool interference, and telemetry gaps; and then decide whether to update, remove, contain, investigate, or create a controlled exception.

## Slide 15 — Field Kit 1: local driver inventory
A basic PowerShell inventory using `Win32_SystemDriver` can provide an initial view of driver name, display name, state, start mode, and path. Useful enrichment includes signer and signature status, product and vendor, business owner, device class, vulnerability or abuse status, and expected deployment status. The objective is to move from “drivers exist somewhere” to “drivers are known, owned, and reviewable.”

## Slide 16 — Field Kit 2: Code Integrity logs
The Windows Code Integrity Operational log provides the key event source used in this talk. At the local-machine level, defenders can filter for Event IDs 3076 and 3077. At fleet level, the exact query syntax depends on the telemetry platform and schema. The important hunting logic is consistent: collect the events, distinguish audit from enforcement, establish frequency and prevalence, and investigate meaningful deviations from the baseline.

## Slide 17 — Baseline before you hunt
A large number of 3076 events does not automatically mean malicious activity. Evaluation can reveal legitimate technical debt such as old engineering tools, specialist hardware, vendor utilities, backup software, or legacy security products. The first task is to establish the known legacy baseline: frequent, stable, owned, expected drivers with an understood remediation or exception path. The sharper hunting set is new, rare, unowned, unexpectedly located, unusual in signing or version context, or correlated with suspicious activity.

## Slide 18 — Correlate and escalate
Driver events become more meaningful when correlated with activity around them. Examples include security-process termination, EDR service stoppage, new local administrator activity, unusual driver locations, suspicious administrative tooling, or sudden endpoint telemetry loss. A driver event combined with security-tool interference or endpoint silence is more significant than either signal in isolation.

## Slide 19 — Decision tree: update, remove, investigate, or exception
Once context has been established, a driver event should result in an explicit risk decision:

- **Suspicious or unexpected:** investigate or contain.
- **Known vulnerable and unnecessary:** remove.
- **Legitimate but outdated:** update.
- **Required but not yet remediated:** create a managed exception.
- **Changed after remediation:** retest.

A managed exception should have an owner, defined scope or version, review or expiry date, monitoring, and a replacement or remediation plan.

## Slide 20 — The four ghosts, now as recap
Four principles summarise the talk:

**Audit is not enforcement.** A compatibility or evaluation window is not the same thing as protection.

**Signed is not safe.** Signing provides important trust and integrity information but does not guarantee harmless runtime behaviour.

**Legacy is not harmless.** Old drivers can remain operationally necessary while still representing unresolved attack surface.

**Attackers adapt.** Making one driver path harder does not remove the value of kernel-level access; defenders still need visibility and monitoring.

## Slide 21 — Monday morning actions
The practical starting checklist is:

1. Collect Code Integrity Operational logs.
2. Hunt Event IDs 3076 and 3077.
3. Build and enrich a driver inventory.
4. Baseline legitimate legacy drivers.
5. Hunt new, rare, unowned, or suspiciously correlated events.
6. Turn meaningful events into decisions: remove, update, investigate, contain, or manage as an exception.

The goal is not perfect visibility immediately. It is to make kernel drivers **known, owned, and monitored**.

## Slide 22 — The ghost is visibility debt
The closing idea is that the “ghost” is not necessarily a malicious driver. It can be **visibility debt**: drivers that exist, generate signals, and remain relevant to the organisation without having been properly understood or governed.

The presentation closes with three reminders:

**Signed ≠ Safe**  
**Audit ≠ Enforcement**  
**Legacy ≠ Harmless**

Kernel drivers that an organisation does not know, own, or monitor remain part of its attack surface.

## Slide 23 — Resources and questions
The final slide points attendees to the public conference-talk repository and related talks. It also identifies likely discussion areas, including central collection of Code Integrity events, interpretation of 3076 events, handling business-critical legacy drivers, and safe defensive testing.

The technical examples and policy details should be read alongside the referenced Microsoft documentation, vulnerability records, vendor advisories, and threat-research sources, particularly because driver policy and threat activity can change over time.
