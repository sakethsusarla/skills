---
name: reason
description: Reason research findings into design decisions. Calibrates the user's expertise, then presents one finding at a time with a recommended decision until every decision is settled and confirmed. Use when the user has findings and needs decisions, or as Stage 2 of research-and-reason.
---

# Reason

Turn findings into decisions. This skill runs a grilling-style dialogue over a body of findings: the agent does the legwork (grounding, evidence, recommendations) and the user makes the decisions.

This is a reasoning partnership, not a tutoring session. There is no teach → check → practice → reflect cycle, no Feynman checks, no lesson artifacts. Deep teaching stays available through `/teach-me` as an explicit escape hatch.

## When to Use

Use when findings exist and decisions are needed:
- A research report that must be reasoned into design choices
- A set of claims, comparisons, or options to decide between
- Stage 2 of `research-and-reason`, which passes a report path plus project context

**Do NOT use when:**
- Facts still need gathering (use `/research` first)
- The user wants to learn a topic deeply (use `/teach-me`)
- Nothing needs deciding — findings with no decision-bearing content are context, not a session

## Input Contract

- **From `research-and-reason`:** a findings report path in session state, plus caller-loaded project context
- **Standalone:** a report path, or findings supplied inline in conversation

## Workflow

### 1. Ground in Project Context

Accept caller-loaded context when provided; otherwise read it before any dialogue:
- DESIGN.md, architecture docs, and ADRs referenced in the ticket or issue
- Wireframes, color palettes, and interface specs that constrain the solution

Every question must reference actual project constraints, never generic best practices.

### 2. Calibrate — one round, then stop

Run a single round of 3–6 probes, one per major finding area of the report. Each probe guesses the user's expertise and comfort from observable evidence (the repo, ADRs, the conversation so far) and asks for a one-line confirmation:

- "Q1 — Event sourcing: I'd guess used it but never operated it, based on your ADR history — yes / no / correct me?"

Never ask open-ended self-assessments ("What do you already know about X?"). Guess from evidence; let the user correct in one line.

Close the round with two things:

1. **The profile, stated back for correction** — "My read: expert on X, familiar with Y, new to Z — correct me before we start."
2. **The teaching opt-in** — "Want light teaching woven into findings where your comfort is low? Recommended: yes."

Teaching is an add-in the user chooses, never a default behavior. If declined, findings stay lean and nothing is taught unsolicited. Mid-round requests to explain something are always honored regardless of the opt-in.

### 3. Findings Rounds — strictly one finding at a time

Present ONE finding per round. Never batch, even for an expert. Each round carries, in order:

1. **The finding** — one or two sentences with citation and confidence level from the report
2. **What it implies for this project** — grounded in the loaded project context
3. **One primary decision question** — grilling-style: a recommended answer, worded so "yes" accepts it. A genuine fork becomes labeled options inside the question, never a barrage of sub-questions

If teaching was opted in and the finding touches a low-comfort area: a short concept blurb (2–4 sentences, pitched to the confirmed profile) precedes the question.

Rules of engagement:

- **Context-only findings never get their own round.** A finding that raises no decision folds into the preamble of the finding it informs.
- **Order dependency-first.** Foundational decisions precede the ones that hang off them.
- **Recompute after every settled finding.** Each answer reshapes the remaining findings — their order, their wording, their questions. A rejected recommendation changes downstream questions. The sequence is a dependency tree, not a script.
- **Follow-ups emerge only from the user's answers.** Never pre-emptively stack multiple questions on one finding.

### 4. Endgame — frontier empty, then confirm

The dialogue ends when every decision-bearing finding has been reasoned through and nothing is left unsettled.

1. Present a **decisions summary**: each decision, the user's choice, a one-line rationale
2. Wait for the user to **confirm shared understanding**
3. Only then offer documentation updates as a separate follow-up (`/update-doc`, `/update-design-doc`) — never before confirmation

The summary lives in chat. Write nothing to disk unless the user asks.

## Escape Hatch

"Teach me X properly" → invoke `/teach-me` as a separate follow-up. This skill never runs tutoring cycles itself: no practice problems, no reflection prompts, no learning plans, HTML lessons, glossaries, or session logs.

## Anti-Patterns

❌ **Batching findings** — one finding per round, always. Cognitive load beats efficiency.

❌ **Teaching unsolicited** — teaching is the user's add-in, chosen once during calibration. A declined opt-in means lean findings, no exceptions.

❌ **Open-ended self-assessment** — "What do you already know about X?" is an essay prompt. Guess from evidence; the user corrects in one line.

❌ **Stacking questions on one finding** — one primary decision question; forks become labeled options inside it; follow-ups come only from the user's answer.

❌ **Jumping to documentation updates** — the deliverable is confirmed decisions, not updated files. Doc updates are a separate follow-up after the user confirms.

❌ **Generic best-practice framing** — questions reference the project's DESIGN.md, wireframes, and ADRs, not textbook trade-offs.

❌ **Following a fixed script** — every settled finding recomputes what remains. Presenting finding #3 as originally worded after the user rejected finding #1's recommendation is a failure.

❌ **Skipping the endgame** — no documentation updates, no "next steps," nothing until the decisions summary is confirmed.
