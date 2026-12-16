---
name: research-and-reason
description: Orchestrates autonomous research followed by grill-style reasoning to transform findings into design decisions. Use when you need both evidence gathering AND contextual synthesis. Combines research + reason skills into a coherent workflow.
---

# Research and Reason

Orchestrator skill that sequences `research` and `reason` into a two-stage workflow with strict handoff contracts.

## When to Use

Use when you need to move from "what exists" to "what should I do" in one flow:
- Investigate a technical topic AND understand design implications
- Research best practices AND reason through trade-offs for your context
- Gather evidence AND synthesize actionable conclusions

**Do NOT use when:**
- You only need facts (use `/research` alone)
- You already have the findings and want to reason (use `/reason` alone)

## Workflow Contract

### Stage 1: Research

**Invocation:** Dispatches `task` tool with `agent_type: "research"`

**Scope:** Autonomous investigation against primary sources
- Subagents explore different angles
- Each subagent focuses on narrow aspect (APIs, examples, performance, etc.)
- No user interaction during this stage

**Output contract:** Single Markdown file at `~/.copilot/session-state/[session-id]/research/[topic].md` containing:
- Structured findings with source citations
- Confidence assessment (high/medium/low per claim)
- Identified gaps requiring further investigation

**Gating condition:** Stage 2 does not begin until research report is complete and saved.

### Stage 2: Reasoning

**Pre-requisite — Load Project Context:**
Before starting the dialogue, read relevant project documentation to ground the reasoning in existing design decisions:
- Check for DESIGN.md, architecture docs, or ADRs mentioned in the issue/ticket
- Read wireframes, color palettes, or interface specs that constrain the solution
- Identify what's already specified vs. what needs decision-making

This ensures questions reference actual project constraints, not generic best practices.

**Invocation:** Loads `reason` skill with the research report path and the loaded project context as input

**Scope:** Interactive reasoning dialogue owned by `reason` — the user is a decision-maker, not a learner:
- One calibration round probes expertise and comfort per finding area (evidence-grounded, grilling-style)
- Findings presented strictly one at a time, each with a recommended decision grounded in the report AND project constraints
- Every settled finding recomputes the remaining findings' order, wording, and questions
- Teaching is a user-chosen add-in, never a default behavior

**Input contract:** Research report must exist and its findings must be cited during dialogue. Pass the loaded project context along so questions reference actual constraints, not generic best practices.

**Output:** The primary output is a confirmed decisions summary — each decision, the chosen answer, a one-line rationale.

**CRITICAL CONSTRAINT — Confirmed Decisions Before Any Documentation Updates:**
- Stage 2 MUST complete the full `reason` dialogue (calibration → findings rounds → decisions summary → user confirms shared understanding) BEFORE considering any project file updates
- Project file updates (e.g., `docs/DESIGN.md`) are forbidden during Stage 2 unless:
  1. The user has confirmed the decisions summary
  2. The reasoning dialogue has revealed specific gaps or contradictions in existing documentation
  3. The user explicitly requests documentation updates after confirming the summary
- If documentation updates seem warranted, offer them as a separate follow-up action AFTER the reasoning dialogue completes

## Reasoning, Not Teaching

Stage 2's engine is `reason`, not `teach-me`. The dialogue exists to settle decisions, not to run a tutoring cycle — there is no teach → check → practice → reflect loop, no Feynman checks, and no lesson artifacts.

Teaching survives in exactly two forms:
- A user-chosen add-in: `reason`'s calibration round ends with an opt-in question for light teaching in low-comfort areas
- An explicit escape hatch: "teach me X properly" → invoke `/teach-me` as a separate follow-up

Calibration still comes first — never assume expertise. But its purpose is to pitch findings at the right level, not to locate teaching gaps.

## Implementation

This skill is pure orchestration — it contains no research or reasoning logic itself. It follows this strict sequence:

1. Dispatch research via `task` tool (`agent_type: "research"`)
2. Wait for completion notification
3. Read research report from session state
4. **Load project context** — read DESIGN.md, wireframes, color palettes, ADRs, or other docs referenced in the issue/ticket
5. Load `reason` skill with the report path and the loaded project context as input
6. `reason` runs the full Stage 2 dialogue: calibration round → findings rounds (one finding at a time) → decisions summary
7. ONLY after the user confirms the decisions summary, evaluate whether documentation updates are needed
8. If updates are warranted and the user confirms, invoke appropriate update skill (e.g., `/update-doc`, `/update-design-doc`)

For underlying capabilities, see bundled `research/SKILL.md` and `reason/SKILL.md`.

## Anti-Patterns Specific to This Skill

❌ **Jumping from research directly to documentation updates**
- The reasoning dialogue is where trade-offs are understood and decisions emerge
- Skipping Stage 2 means decisions were never confirmed by the user

❌ **Treating documentation updates as the primary goal**
- The deliverable is confirmed decisions, not updated files
- Documentation updates may or may not follow; they're a separate concern

❌ **Skipping project context loading**
- DESIGN.md, wireframes, color palettes, and ADRs constrain valid solutions
- Questions must reference actual project constraints, not generic best practices
- Read relevant docs before starting the reasoning dialogue

❌ **Bombarding with multiple findings at once**
- `reason` presents ONE research finding at a time, recomputing the rest after each settled decision
- Cognitive load matters — don't dump the entire report in one turn

❌ **Assuming expertise without calibrating**
- `reason`'s calibration round probes expertise and comfort before any finding is presented
- Its purpose is pitching findings at the right level, not locating teaching gaps
