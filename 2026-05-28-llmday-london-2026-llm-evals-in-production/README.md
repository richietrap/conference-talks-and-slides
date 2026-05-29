

```md
# LLMday London 2026  
## LLM Evals in Production: How to Know When Your Model Is Lying to You

This folder contains the public materials for my talk at **LLMday London 2026**.

The talk explores a practical framework for evaluating LLM-powered applications in production, with a focus on detecting failures in correctness, grounding, format compliance, safety, refusal quality, and regression before users encounter them.

## Contents

- **Slides:** `slides/LLM_Evals_in_Production_LLMday_London_2026.pdf`
- **Explanatory notes:** `notes/llm-evals-in-production-explanatory-notes.md`

## Talk summary

Large language models can sound fluent, confident, and authoritative while still being wrong, ungrounded, or quietly broken.

This talk argues that many production LLM failures are not only model failures, but **measurement failures**. It introduces a lightweight evaluation approach that teams can start using without needing a large evaluation platform from day one.

The central idea is simple:

**Treat evals like CI/CD for LLM behaviour.**

## Main themes

- why traditional metrics often fall short in production settings
- the difference between fluent output and trustworthy behaviour
- a six-layer evaluation framework for production LLM systems
- how to build a lightweight eval harness
- common evaluation mistakes, including over-trusting LLM-as-judge and testing only happy-path inputs

## Why the notes are separate

The notes in this folder are written as **reader-facing explanatory notes**, not as a raw speaker script.

They are intended to make the ideas easier to revisit after the event while keeping the public materials clean, readable, and useful for people who were not in the room.

## Event

**Event:** LLMday London  
**Year:** 2026  
**Speaker:** Richard Dosumu

## Usage

Please check the repository-level licence and usage terms before reusing or redistributing these materials.