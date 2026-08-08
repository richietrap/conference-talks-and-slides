# BSides Basingstoke 2026
## Resilience Is Not a PDF: Proving Recovery Before the Incident

This folder contains the public materials for my talk at **BSides Basingstoke 2026**.

The talk focuses on a practical question that sits underneath business continuity, disaster recovery, supplier assurance, and operational resilience: **can an organisation prove that recovery will work when a disruption is severe, messy, and cross-dependent?**

## Contents

- **Slides:** [`slides/Resilience_Is_Not_a_PDF_BSides_Basingstoke_2026.pdf`](slides/Resilience_Is_Not_a_PDF_BSides_Basingstoke_2026.pdf)
- **Explanatory notes:** [`notes/resilience-is-not-a-pdf-explanatory-notes.md`](notes/resilience-is-not-a-pdf-explanatory-notes.md)

## Talk summary

Most organisations can produce a recovery plan. A plan, however, describes intent; it does not by itself prove capability.

Using recent resilience incidents and regulatory pressure as context, the talk introduces a deliberately simple **Map - Test - Prove** model:

- **Map** the critical service and the dependencies that can break it.
- **Test** severe but plausible failure scenarios at a safe level of realism.
- **Prove** what happened through recovery evidence, identified gaps, ownership, and retesting.

The central idea is:

**Practical resilience is not the document you can produce. It is the recovery you can prove.**

## Main themes

- moving from recovery claims to recovery evidence
- mapping services rather than relying only on asset inventories
- identifying identity, data, supplier, cloud, people, and process dependencies
- scaling resilience testing safely from tabletop exercises to controlled live validation
- testing identity failure, silent data corruption, and supplier failure
- building a small, maintainable recovery evidence pack
- creating a repeatable improvement and retest loop

## Why the notes are separate

The notes in this folder are **reader-facing explanatory notes**, which guides readers through the presentation.

They follow the slide flow and provide enough context for people who did not attend the session.

## Event

- **Event:** BSides Basingstoke
- **Date:** 31 July 2026
- **Speaker:** Richard Dosumu

## Usage

Please refer to the repository-level licence and usage terms before reusing, adapting, or redistributing these materials.
