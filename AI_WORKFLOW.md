<div align="center">

# Engineering in the AI & Agent Era

**Pairing AI agent velocity with strict architectural ownership and production discipline.**

![Workflow](https://img.shields.io/badge/Workflow-5_Phases-0F172A?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Design-Architecture_First-2563EB?style=for-the-badge)
![Guardrails](https://img.shields.io/badge/Guardrails-Strict_Types-059669?style=for-the-badge)
![Ownership](https://img.shields.io/badge/Ownership-Human_Verified-DC2626?style=for-the-badge)

</div>

> [!NOTE]
> **AI coding agents dramatically accelerate implementation, but speed without engineering discipline creates fragile systems.** This workflow pairs agent velocity with strict architectural ownership—ensuring generated code stays predictable, secure, and production-ready.

---

## Workflow Overview

```mermaid
flowchart LR
    P1["01 · Exact Requirements"] --> P2["02 · Architecture First"]
    P2 --> P3["03 · Docs & Versions"]
    P3 --> P4["04 · Scoped Execution"]
    P4 --> P5["05 · Audit & Reliability"]
    P5 -. "Iterate & Refine" .-> P4
```

| Step | Phase | Category | Core Objective |
| :---: | :--- | :--- | :--- |
| **01** | [**Exact Requirement Extraction**](#01-exact-requirement-extraction) | `Discovery` | Clarify business rules, edge cases, and acceptance criteria before writing a single prompt. |
| **02** | [**System Analysis & Architecture First**](#02-system-analysis--architecture-first) | `Architecture` | Design database schemas, API contracts, and state boundaries upfront so agents implement against a solid blueprint. |
| **03** | [**Documentation & Version Checkup**](#03-documentation--version-checkup) | `Verification` | Cross-check official docs, latest framework releases, and breaking changes instead of blindly trusting stale AI output. |
| **04** | [**Scoped Agent Execution**](#04-scoped-agent-execution) | `Execution` | Break work into small, testable tasks with strict TypeScript types and clear guardrails. |
| **05** | [**Verification & Security Audit**](#05-verification--security-audit) | `Reliability` | Review every diff, test failure paths, validate inputs, and keep human ownership over production reliability. |

---

## 01. Exact Requirement Extraction

> **Category:** `Discovery` — *Clarifying business rules, edge cases, and acceptance criteria before writing a single prompt.*

Vague prompts produce vague, over-engineered, or misaligned code. Before invoking an agent, the problem must be completely defined.

- **Define exact inputs & outputs:** Document expected user flows, payload shapes, and business constraints.
- **Identify edge cases early:** Account for empty states, concurrent updates, duplicate submissions, permissions, and failure scenarios upfront.
- **Write clear acceptance criteria:** Establish what `"done"` looks like so generated code can be objectively verified.

> [!IMPORTANT]
> **Rule:** Never prompt an agent to *"figure out the requirements"* while writing production code.

---

## 02. System Analysis & Architecture First

> **Category:** `Architecture` — *Designing database schemas, API contracts, and state boundaries upfront so agents implement against a solid blueprint.*

Agents excel at writing code within well-defined boundaries—not inventing maintainable system architecture on the fly.

- **Data model first:** Design tables, relationships, constraints, indexes, and soft-delete/lifecycle rules before generating business logic.
- **Lock API contracts:** Define endpoints, HTTP methods, request/response DTOs, and error formats before building frontend or backend consumers.
- **Enforce clear boundaries:** Separate UI state, server state, domain logic, and infrastructure concerns so changes stay localized.

> [!IMPORTANT]
> **Rule:** Architecture is owned by the engineer; implementation is accelerated by the agent.

---

## 03. Documentation & Version Checkup

> **Category:** `Verification` — *Cross-checking official docs, latest framework releases, and breaking changes instead of blindly trusting stale AI output.*

LLMs frequently hallucinate deprecated APIs, outdated config syntax, or removed package flags.

- **Verify against official docs:** Check current documentation for frameworks, ORMs, and SDKs before adopting generated patterns.
- **Audit dependency versions:** Confirm compatibility with the exact versions installed in the repository (`package.json`, `.csproj`, lockfiles, etc.).
- **Watch for breaking changes:** Explicitly provide up-to-date docs or migration notes in context when working with recent major releases.

> [!WARNING]
> **Rule:** Treat AI knowledge of library APIs as a starting point—never as the source of truth.

---

## 04. Scoped Agent Execution

> **Category:** `Execution` — *Breaking work into small, testable tasks with strict TypeScript types and clear guardrails.*

Large, open-ended prompts lead to sprawling diffs, silent regressions, and hard-to-review code.

- **Keep tasks atomic:** Scope each prompt to a single feature slice, endpoint, component, or refactor.
- **Use strict types as guardrails:** Leverage strict TypeScript types, interfaces, schemas, and compiler checks to catch mismatches immediately.
- **Constrain the blast radius:** Specify exact target files, coding conventions, and what the agent must *not* modify.
- **Iterate in tight loops:** Move sequentially through `Generate → Compile / Type-Check → Test → Commit` before starting the next task.

> [!TIP]
> **Practice:** Small, single-purpose prompts produce cleaner diffs, faster reviews, and zero silent regressions.

---

## 05. Verification & Security Audit

> **Category:** `Reliability` — *Reviewing every diff, testing failure paths, validating inputs, and keeping human ownership over production reliability.*

Generated code is **untrusted code** until reviewed, tested, and verified.

- **Line-by-line diff review:** Read every changed line to ensure clarity, maintainability, and zero unintended side effects.
- **Test failure paths, not just happy paths:** Verify invalid inputs, unauthorized requests, network errors, timeouts, and boundary conditions.
- **Security & input validation:** Audit authentication, authorization (RBAC), server-side validation, injection risks, and sensitive data exposure.

> [!CAUTION]
> **Production Ownership:** Every line merged into `main` is the engineer's responsibility—never *"the AI wrote it."*

---

## Quick Gate Checklist

<details>
<summary><strong>Click to expand the Pre-Merge Engineering Checklist</strong></summary>

- [ ] **Requirements:** Business rules, edge cases, and acceptance criteria were defined before prompting.
- [ ] **Architecture:** Schemas, API contracts, and module boundaries were designed upfront.
- [ ] **Versions & Docs:** Generated APIs and configs match the exact versions in lockfiles/manifests.
- [ ] **Scoped Execution:** Changes were built in atomic slices with strict types and passing checks.
- [ ] **Audit & Tests:** Full diff reviewed, failure paths tested, and auth/input validation verified.

</details>

---

## Core Principle

<div align="center">

### **Speed is only valuable when paired with reliability.**
*AI agents multiply output; engineering discipline ensures that output survives production.*

</div>
