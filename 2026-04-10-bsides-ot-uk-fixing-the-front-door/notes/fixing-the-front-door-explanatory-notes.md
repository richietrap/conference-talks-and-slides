# Fixing the Front Door: Securing OT Remote Support Without Killing Production  
**BSides OT UK 2026**  
**Richard Dosumu**

## Overview

This talk examines a recurring problem in operational technology environments: remote support access is often necessary, but the same pathway that keeps production running can also become the easiest route for misuse, overreach, or persistent exposure.

The main argument is simple:

**If the remote support path is not controlled properly, segmentation behind it may not be enough.**

The goal is not to ban remote access. The goal is to make it safe enough to use under real operational pressure, without creating so much friction that people bypass it.

---

## Core idea

In many OT environments, the “front door” is the trusted path used by vendors, engineers, and support teams to reach systems during maintenance or outages.

That path usually exists for a good reason:
- it is practical,
- it supports uptime,
- and it helps restore service quickly when something breaks.

But over time, it can also accumulate risk:
- temporary access becomes persistent,
- vendor pathways become broader than intended,
- identity checks become weaker during incidents,
- and emergency workarounds start to look like normal operating practice.

The talk argues that remote access should be treated as a controlled operational pathway, not as an informal convenience layer.

---

## Why this matters in OT

In many traditional IT discussions, confidentiality often dominates security planning. In OT, the balance is different.

When production is affected, **availability** becomes the pressure point.

That changes behaviour very quickly:
- normal approval checks get shortened,
- verification becomes rushed,
- temporary exceptions linger,
- and “just make it work” becomes the default decision.

This does not usually happen because teams are careless. It happens because recovery pressure is real.

That is why the security design has to work **under pressure**, not just in calm conditions.

A useful framing from the talk is:

**Security controls that block recovery will be bypassed.**

So the challenge is not to build the most restrictive design on paper. The challenge is to build a support access model that remains usable when things are going wrong.

---

## Slide 1 — The front door path

This section introduces the remote support path as the “front door” into OT.

A typical support chain may look something like:

**Vendor → Remote access gateway → Jump host → Engineering workstation / HMI → OT environment**

This path is not inherently wrong. In fact, it is often necessary.

The problem is that it concentrates trust and privilege into a small number of systems and workflows. If those are poorly governed, the whole access path becomes fragile.

The talk highlights two repeatable failure areas.

### Failure area 1: Remote access becomes broader or longer-lived than intended
This often shows up as:
- always-on vendor access,
- temporary rules that are never removed,
- remote tooling becoming the default support method,
- or remote access remaining available long after the original task is complete.

In other words, the access was created to solve one operational problem, but it remains in place as an ongoing capability.

### Failure area 2: Identity and workflow expand access under pressure
This often shows up as:
- shared or unmanaged accounts,
- weak identity verification,
- rushed approvals,
- emergency changes made informally,
- or support access being approved simply because production is down.

The point here is not to blame engineers or operators. The point is to design workflows that still hold together under stress.

### Security implication
The talk makes an important mindset shift:

Attackers do not need to start by compromising a PLC directly.  
If they can compromise a credential, a laptop, a vendor session, or a support workflow, they can walk the same trusted path that legitimate support uses.

That is why controlling the front door matters.

---

## Real-world pattern: this is not hypothetical

The talk references OT incidents and sector findings to underline that this risk is not theoretical.

The broader lesson from those examples is not about one specific tool or one specific vendor product. It is about the **entry path**.

Where remote access is loosely governed, where credentials are weak, or where externally reachable systems are not tightly controlled, operational disruption can follow very quickly.

The point of using those examples is to show that front-door weaknesses are often more practical and more relevant than exotic controller-level attack paths.

---

## Slide 2 — The two-lane model

The central design proposal in the talk is a **two-lane model** for remote access.

### Normal Lane
Used for:
- planned maintenance,
- routine support,
- scheduled vendor activity,
- and expected engineering work.

This lane should involve:
- a ticket,
- proper verification,
- time-boxed access,
- and allow-listed destinations.

### Emergency Lane
Used for:
- outages,
- urgent restoration work,
- and situations where speed genuinely matters.

This lane should involve:
- manager authorisation,
- a short access window,
- stronger scrutiny,
- and mandatory review afterwards.

The purpose of the two-lane model is not to create bureaucracy for its own sake. It is to recognise that emergency work is real, and therefore must be designed for explicitly rather than handled informally.

A key idea from this section is:

**Emergency access must exist — but it must not become invisible.**

---

## Slide 3 — Making emergency access enforceable

This part of the talk focuses on what makes the emergency lane governable in practice.

The core principle is that break-glass or emergency access is not a free pass. It should be:

- short-lived,
- measurable,
- reviewable,
- and reportable.

### The jump host as chokepoint
The talk emphasises that the jump host is the most useful place to start because it is often the most controllable chokepoint in the access path.

Even in older environments, if teams can only monitor a few things consistently, the jump host can still provide strong operational signal.

### Three high-value monitoring signals
The talk recommends starting with three categories of monitoring:

1. **Authentication success/failure patterns**  
   This helps reveal repeated failed attempts, unusual access timing, and suspicious logon sequences.

2. **Interactive remote logons**  
   This shows who actually opened a session and when, which matters for accountability.

3. **Privilege or role changes**  
   This helps detect elevation events, group membership changes, or access expansion during support activity.

These are described as platform-agnostic ideas.

A Windows jump host might use:
- 4624 / 4625 for logon success and failure,
- Logon Type 10 for interactive RDP sessions,
- 4728 / 4732 for group membership changes.

A Linux SSH gateway would use equivalent authentication, session, and privilege-change logs.

### The feedback loop
This section also introduces a governance loop:

Every emergency use should trigger:
- post-event review,
- basic reporting,
- and visibility into who used break-glass access, why, for how long, and how often.

This matters because emergency access becomes normal access when nobody can see it.

A strong line from the talk is:

**Visibility creates accountability — and accountability changes behaviour.**

---

## Connecting the controls back to the failures

The talk links the proposed controls back to the two failure areas.

### To address access that becomes too broad or persistent:
Use:
- time-boxed access,
- auto-expiring rules and accounts,
- maintenance-window alignment,
- and least-privilege reach from the jump host.

That means vendors should only be able to reach the specific engineering workstation, HMI, or system required for the task — not the entire environment by default.

### To address workflow shortcuts under pressure:
Use:
- a defined two-lane process,
- explicit criteria for emergency use,
- review and reporting requirements,
- and processes that operations teams can still follow when time matters.

The point is not to slow people down unnecessarily.

The point is to make the fast path safe enough that people do not need to invent unsafe shortcuts.

---

## Slide 4 — A practical five-week starting plan

The talk closes with a pragmatic adoption path rather than a large transformation programme.

### Week 1 — Map the front doors
Identify:
- top vendor paths,
- remote tools in use,
- and what each access path can actually reach.

### Week 2 — Clean up identities and access windows
Remove:
- shared support accounts,
- undefined access duration,
- and unclear ownership.

Move toward:
- individual identities,
- and defined access windows.

### Week 3 — Formalise the two-lane SOP
Create a support access process with operations buy-in so that it can work during real outages, not just in documentation.

### Week 4 — Turn on the key signals
Start monitoring:
- authentication events,
- interactive sessions,
- and privilege changes at the chokepoint.

This does not require a perfect monitoring stack to begin.

### Week 5 — Go live and review
Run the process,
review the first emergency uses,
and adjust the guardrails based on what the organisation learns.

This gives teams a way to start improving control without trying to redesign everything at once.

---

## Five practical actions from the talk

If someone only remembers the implementation side, these are the five recommended starting actions:

1. Draw the front-door path for each vendor and remote tool.  
2. Time-box access so temporary access actually expires.  
3. Remove shared support accounts and move to individual identities.  
4. Allow-list destinations from the jump host rather than allowing broad reach.  
5. Make emergency access accountable through review and reporting.

These five actions form the backbone of the talk’s operating model:

**visibility, control, and accountability.**

---

## Key operational message

The talk is not arguing that remote support should disappear.

It is arguing that remote support should be:
- intentional,
- constrained,
- observable,
- and resilient under real production pressure.

The central tension is clear:

- too little control creates persistent risk,
- too much friction creates unsafe workarounds.

The best design is the one that gives engineers and vendors a usable front door without leaving it effectively open.

---

## Q&A themes from the talk

### “How do you stop the emergency lane becoming the everyday lane?”
The practical answer is governance:
- hard criteria for what counts as emergency,
- time-capped access,
- mandatory post-event review,
- monthly reporting,
- and escalation if break-glass usage rises.

If emergency access becomes common, the issue is not only with the emergency lane. It usually means the normal lane is not serving operations well enough.

### “What if a vendor says a jump host will void the warranty?”
The talk’s position is that a warranty should relate to the function of the device or control system, not to whether the organisation allows unmanaged network access around it.

The principle is simple:

**A vendor can be given a controlled seat at the table without being handed a key to the whole house.**

---

## Final takeaway

This talk is ultimately about designing remote support in a way that respects OT reality.

It accepts that:
- outages happen,
- vendors need access,
- recovery pressure is real,
- and operational teams will use the path that works.

That is exactly why the front door matters.

If it is not designed deliberately, it becomes the easiest way for temporary support access to turn into persistent exposure.

The practical aim is not perfect security.

It is to make the default access path safe enough, visible enough, and accountable enough that people do not need unsafe alternatives.