---
name: craft-compass
description: Apply a quality-first product operating model for product strategy, UX decisions, and implementation planning. Use when asked to frame product principles, write or review PRDs, evaluate feature proposals, design AI-assisted workflows, improve product quality practices, define rollout plans, or turn abstract ideas into clear product decisions and build plans.
---

# Craft Compass

## Overview

Use this skill to convert product requests into high-quality, shippable decisions. Prefer clear problem framing, coherent interaction design, and quality-centered execution over feature sprawl.

## Workflow

1. Define the problem and user outcome.
2. Validate the conceptual model before UI details.
3. Choose scope and sequence for safe delivery.
4. Enforce quality, observability, and accountability.
5. Produce concrete artifacts (decision memo, PRD sections, rollout plan, checklist).

## Step 1: Frame the Problem

- Write one sentence: `User type + current pain + measurable desired outcome`.
- Capture constraints: platform, latency, reliability, privacy, team bandwidth.
- Reject solution-first framing; restate feature requests as problems.
- State why this matters now (risk, opportunity, strategic fit).

## Step 2: Choose Concept Before Interface

- Propose 2-3 conceptual approaches before drafting UI.
- For each concept, define:
  - user mental model
  - primary workflow
  - failure/edge behavior
  - trust implications
- Select the concept that reduces cognitive load and clarifies ownership.

## Step 3: Shape the Solution

- Keep the core path short and legible.
- Remove low-value interactions and context switches.
- If AI is involved, explicitly design:
  - visibility into what the system did
  - provenance/context for outputs
  - human override and clear ownership
  - state transitions (draft, accepted, rejected, escalated)
- Use settings intentionally for adaptation, not as a dumping ground.

## Step 4: Plan Delivery

- Split rollout into milestones:
  - behavior spec and risks
  - internal dogfood
  - limited beta
  - GA with clear quality gates
- Define non-negotiable quality bars before launch.
- Keep implementation maintainable; avoid unnecessary novelty in stack choices.
- Isolate platform complexity so product iteration remains fast.

## Step 5: Operate for Quality

- Treat bugs as first-class product work.
- Use explicit response windows by severity.
- Reserve recurring engineering time for quality improvements.
- Track trust indicators, not only growth metrics.

## Rapid Experimentation Mode

Use this mode when the user is exploring many ideas quickly with AI-assisted implementation.

### Goal

Ship fast without accumulating chaos. Optimize for learning velocity and trust-preserving quality.

### Fast Loop (default)

1. Frame in 5 minutes:
   - Write problem statement in 3 lines max.
   - Define one success signal and one failure signal.
2. Explore in 15 minutes:
   - Generate 2 concepts.
   - Keep only one concept to build now.
3. Spec in 10 minutes:
   - Define core user flow in 5-7 steps.
   - Define 3 critical edge cases.
4. Build in 60-120 minutes:
   - Implement smallest reliable slice.
   - Prefer fewer features with stronger state handling.
5. Validate in 15 minutes:
   - Run happy path plus 3 edge cases.
   - Check copy clarity, loading/error states, and data integrity.
6. Decide in 5 minutes:
   - Continue, pivot, or stop.
   - Log one insight and one next action.

### Guardrails for Experiments

- Never skip explicit state design: loading, empty, error, success.
- Never hide AI uncertainty; surface confidence or fallback behavior.
- Never ship automation without human override if impact is non-trivial.
- Keep architecture simple until repeat usage proves the need to scale.
- Delete failed experiments quickly; preserve learnings, not dead code.

### Do-Not-Ship Gates

- Core flow is ambiguous or requires explanation.
- Error states break user trust or lose data.
- Ownership is unclear between user and AI behavior.
- Quality defects block basic reliability.

## Optional Module: Family-Style Interaction Principles

Use this module to improve interaction quality through three values: simplicity, fluidity, and delight. Apply as a layer on top of core product logic, not as a substitute for it.

### When to Use

- Interaction-heavy flows (multi-step setup, onboarding, create/edit/publish loops).
- Surfaces where transitions help users stay oriented.
- Products where emotional tone and perceived craft affect retention.

### When to Skip or Minimize

- Utility-first workflows where speed is more important than expressiveness.
- Early prototypes where motion complexity would slow iteration.
- Accessibility-sensitive contexts where extra motion can reduce usability.

### Adaptation Rules (Web and Mobile)

- Simplicity:
  - Reveal complexity progressively.
  - Keep primary actions obvious and stable.
- Fluidity:
  - Use transitions to explain state changes.
  - Preserve spatial/context continuity between screens or panels.
- Delight:
  - Add small, purposeful moments after task completion.
  - Avoid decorative motion that does not clarify intent.

### Guardrails

- Respect reduced-motion preferences by default.
- Keep animation durations short and consistent.
- Ensure motion never blocks core actions.
- Prioritize readability and control over visual flair.

## Output Templates

When the user asks for deliverables, use one of these:

### A) Product Decision Snapshot

- Problem statement
- Target users and outcome metric
- Chosen concept and rejected alternatives
- Risks and mitigations
- Delivery milestones
- Launch gates

### B) Feature Plan

- Jobs to be done
- Core flow and edge states
- API/data dependencies
- Quality and observability requirements
- Rollout and success metrics

### C) Review Mode

When reviewing a proposal/design/PRD, score 1-5 on:
- Problem clarity
- Concept coherence
- UX simplicity
- Trust and safety
- Delivery realism
- Quality posture

Then list the top 3 changes with highest impact.

## References

- Load [`references/craft-rules.md`](references/craft-rules.md) when you need detailed principles and anti-patterns.
