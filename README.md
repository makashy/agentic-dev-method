# agentic-dev-method

A lightweight, phase-gated method for building software with an AI agent.
Four documents, one owner per fact, output-based acceptance, human review at every gate.

---

## 1. Purpose

This method defines how to specify, implement, and accept software built with an AI agent.
It is designed to be:

- **Small** — four documents, no registries, no traceability matrices.
- **Phase-gated** — the agent implements one phase at a time; the user reviews before the next.
- **Output-centric** — acceptance is based on observable behavior and user review, not on internal structure.
- **Change-friendly** — the user may change their mind at any phase; the agent surfaces the impact before applying changes.

The spec serves the user, not the other way around. The SDD is a starting point. What matters is
that the software produces the right inputs/outputs and that the user accepts it at each phase.

---

## 2. Core Principles

1. **Single ownership.** Every fact lives in exactly one document. Other documents reference it by ID, never restate it.
2. **IDs are stable addresses.** Requirements are `R1, R2…`; entities `E1, E2…`; tests `T1, T2…`; phases `P1, P2…`.
   IDs are never reused. Retired items are marked, not deleted.
3. **Tests assert observable behavior only.** Outputs and interface contracts. Internal structure is the agent's concern.
4. **Interface tests are frozen contracts.** An interface test written in phase N must pass before phase N+1 builds against it.
5. **The SDD is a starting point.** Design details may evolve. Requirements (SRS) and input/output tests are the real acceptance criteria.
6. **Propose, then apply.** The agent states any proposed change to a document and waits for user approval before writing it.
7. **Drift is surfaced, not prevented.** When the user changes their mind, the agent reports which requirements, entities, tests, and phases are affected.
8. **Accumulated suite at every gate.** Each phase gate re-runs all prior phases' tests, not just the current phase's.

---

## 3. The Four Documents

Written in this order. Each depends only on the ones above it.

### 3.1 SRS — Software Requirements Specification

- **Answers:** *What must the software do?*
- **Owns:** requirement IDs (`R1, R2…`), behavioral requirements, mandated constraints by reference.
- **Does not contain:** entities, design, tests, phases.
- **Form:** numbered list. Each requirement is one falsifiable behavioral statement.

Template per requirement:

```
R<n>: <behavioral statement>
```

Example:

```
R1: The system accepts a CSV file and rejects malformed rows with an error report.
R2: A user can reset their password via email within 60 seconds.
```

Optional **mandated constraints** section — a list of pointers, not content:

```
C1: The data model in SDD §E4 is user-dictated and must be respected unless changed via the amendment protocol.
```

### 3.2 SDD — Software Design Description

- **Answers:** *How is the software structured?*
- **Owns:** entity IDs (`E1, E2…`), names, responsibilities, dependency edges, requirement mapping.
- **Does not contain:** pass conditions (those live in the Test Plan).
- **Form:** one entity table, plus prose for entities that need it.

Entity table:

| E-ID | Name | Responsibility | Serves | Depends on | Status |
|------|------|----------------|--------|------------|--------|
| E1 | Parser | Parses input CSV | R1 | — | fixed |
| E2 | Auth | Email reset flow | R2 | E4 | evolving |

- **Serves** — which requirements this entity addresses. Some entities serve none (infrastructure); that is fine.
- **Depends on** — entities that must exist first. Drives phase ordering.
- **Status** — `fixed` (user-dictated; changes require approval) or `evolving` (agent-proposed; expected to change).

The SDD is the **sole owner** of entity IDs and names. The Test Plan and Phase Plan reference `E2` — they never invent a name.

### 3.3 Test Plan — Acceptance Tests

- **Answers:** *How is each entity and interface proven acceptable?*
- **Owns:** test IDs (`T1, T2…`), pass conditions, the entity/interface each test targets, the phase tag.
- **Derived from:** SRS and SDD.
- **Form:** one test table.

Test table:

| T-ID | Target | Type | Pass condition | Phase |
|------|--------|------|----------------|-------|
| T1 | E1 | unit | Given malformed CSV, When parsed, Then error report lists offending rows | P1 |
| T2 | E1↔E2 | contract | Parser output shape matches Auth input contract | P1 |
| T3 | E2 | e2e | Password reset email arrives within 60s | P2 |

- **Type:** `unit` (one entity's output), `contract` (interface between two entities), `e2e` (user-visible behavior).
- **Contract tests are frozen.** They define the interface between entities and must pass before the consuming entity is built.
- **Only outputs and contracts are asserted.** No test inspects internal structure.
- **Stochastic entities** (LLM/agent components): replace the Given/When/Then with a pinned dataset, named metric, and threshold. Keep it to one row.

### 3.4 Phased Development Plan

- **Answers:** *In what order, and what does each phase deliver?*
- **Owns:** phase IDs (`P1, P2…`), the assignment of requirements/tests/entities to phases, cross-phase dependencies, gate definition.
- **Form:** one section per phase, in this order: **requirements → tests → entities**.

Template per phase:

```
## Phase P<n> — <title>

Purpose: <one sentence>

Requirements met: R3, R4
Tests: T5, T6, T7  (plus full accumulated suite from P1..P<n-1>)
Entities implemented: E3, E4

Requires: E2 (from P1) — must be complete and its tests passing before this phase starts.

Gate: all listed tests pass; user reviews output and code; user accepts.
```

**Cross-check performed by the agent at phase start:**
Flag any phase where the listed entities do not cover the stated requirements, or where a listed test does not target an entity in that phase.

---

## 4. Workflow

### 4.1 Project kickoff

1. User writes (or dictates) the **SRS**.
2. Agent drafts the **SDD** from the SRS. User reviews, especially any `fixed` entries.
3. Agent drafts the **Test Plan** from SRS + SDD. User reviews pass conditions.
4. Agent drafts the **Phased Development Plan** from dependency edges in the SDD.
   User reviews phase boundaries.

### 4.2 Per phase

1. **Entry.** Agent confirms prior phase is accepted and required entities are complete.
   Agent runs the cross-check (entities cover requirements; tests target phase entities).
   Agent reports any drift since the plan was written.
2. **Tests first.** Agent writes or confirms the phase's tests before implementing.
3. **Implement.** Agent builds the phase's entities.
4. **Verify.** Agent runs the phase's tests **plus the full accumulated suite**. Reports per test: what ran, how.
5. **Review artifact.** Agent hands back:
   - Diff summary
   - Test run output (per-test pass/fail, how it was run)
   - List of deviations from spec, with justification
   - Open questions
6. **User review.** User reviews output, code, and deviations. User accepts or rejects.
7. **Gate.** On accept, next phase may begin. On reject, return to step 3 or amend spec (see §5).

### 4.3 Agent bootstrap prompt

Give the agent this at the start of any session:

```
Follow the method in doc/README.md (or doc/METHOD.md if renamed).
You are the implementer. The user is the reviewer.

Rules:
- One owner per fact. Requirements in SRS, entities in SDD, tests in Test Plan, phases in Phase Plan.
- Reference items by ID (R/E/T/P). Never restate a fact owned by another document.
- Tests assert outputs and interface contracts only. Do not assert internal structure.
- Implement one phase at a time. Tests for a phase are written before implementation.
- Re-run the full accumulated test suite at every phase gate.
- Propose any document change and wait for approval before applying it.
- Report drift: when the user changes their mind, list affected R/E/T/P items before applying.
- At each phase end, deliver: diff summary, test output, deviations, open questions.
```

---

## 5. Change and Amendment Protocol

The user may change their mind at any time. The spec follows the user.

When the user requests a change:

1. **Agent proposes.** Agent states the intended change to the relevant document(s) and
   lists the impact: affected requirements, entities, tests, phases.
2. **Agent waits for approval.** No document is edited before the user approves.
3. **Agent applies.** Agent edits the owning document(s) only, updates IDs if new items are added
   (never reuses retired IDs), and records the change.
4. **Agent flags invalidated work.** Any test or phase affected by the change is flagged; the user
   decides whether to restart, defer, or accept the drift.

Drift warnings are mandatory. Silent reinterpretation of the spec is a failure.

---

## 6. Phase Gate Checklist

Run at the end of every phase, before the user accepts:

- [ ] All tests listed for this phase pass.
- [ ] Full accumulated suite from all prior phases passes.
- [ ] Contract tests for interfaces consumed by the next phase pass.
- [ ] Agent has reported deviations from spec, each with justification.
- [ ] Agent has reported any drift since the phase began.
- [ ] User has reviewed output and code.
- [ ] User has accepted the phase.

---

## 7. What This Method Deliberately Omits

- **Entity Registry / Requirements Traceability Matrix.** These are derived indexes (like a table of contents) — written last, owned by no one. The SDD's entity table plus ID cross-references give you the same traceability by lookup.
- **Formal IV&V and standards compliance** (ISO/IEC/IEEE 29148, etc.). Add only if the domain requires it.
- **Separate interface control documents.** The contract test is the contract.
- **Internal-structure tests.** Acceptance is output-based; design compliance is the user's review responsibility.

---

## 8. Repository Layout

### 8.1 This repository (the kit)

Flat. Five markdown files at the root. Nothing else is required, and nothing else is copied.

```
agentic-dev-method/
├── README.md      # the method (this file)
├── SRS.md         # scaffold
├── SDD.md         # scaffold
├── TEST_PLAN.md   # scaffold
└── PHASED_PLAN.md # scaffold
```

### 8.2 A project using the kit

```
my-project/
├── README.md      # the project's own readme
├── doc/
│   ├── README.md  # the method, copied from the kit (optionally renamed METHOD.md)
│   ├── SRS.md
│   ├── SDD.md
│   ├── TEST_PLAN.md
│   └── PHASED_PLAN.md
├── src/
└── tests/         # test code, tagged by T-ID
```

Two `README.md` files in the tree are expected and harmless: the root one describes the project,
the one in `doc/` governs the build. Renaming `doc/README.md` to `doc/METHOD.md` makes that
unmistakable; nothing else changes.

### 8.3 Using it

1. Create the project with its own `README.md`.
2. Make a `doc/` folder.
3. Copy the five `.md` files from the kit into `doc/`. Files only — not `.git`, not any license
   file, not the kit folder itself.
4. Optional: rename `doc/README.md` to `doc/METHOD.md`.
5. Fill the scaffolds in order: SRS → SDD → TEST_PLAN → PHASED_PLAN (§3.1 → §3.4). Do not fill a
   later document first; each depends on the ones above it.
6. Start each agent session with the bootstrap prompt in §4.3, giving the method file's actual path.

Keep one file per document. Do not merge them. The separation is what makes ownership and review possible.
