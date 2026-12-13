---
name: research-and-reason
description: Orchestrates autonomous research followed by Socratic reasoning to transform findings into design decisions. Use when you need both evidence gathering AND contextual synthesis. Combines research + teach-me skills into a coherent workflow.
---

# Research and Reason

Orchestrator skill that sequences `research` and `teach-me` into a two-stage workflow with strict handoff contracts.

## When to Use

Use when you need to move from "what exists" to "what should I do" in one flow:
- Investigate a technical topic AND understand design implications
- Research best practices AND reason through trade-offs for your context
- Gather evidence AND synthesize actionable conclusions

**Do NOT use when:**
- You only need facts (use `/research` alone)
- You already know the facts and want to reason (use `/teach-me` alone)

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

**Invocation:** Loads `teach-me` skill with research report as context

**Scope:** Interactive Socratic dialogue grounded in research findings
- Discovery interview calibrates learner's current understanding
- Questions reference specific research findings (not generic explanations)
- Focus on design implications, not re-teaching the facts

**Input contract:** Research report must exist and be cited during dialogue. Tutor prompts include:
- "The research found X — how does that change your approach to Y?"
- "Given the three patterns documented, which aligns with your constraints?"

**Output:** The primary output is reasoned understanding of trade-offs and design decisions through interactive dialogue. Project file updates (e.g., `docs/DESIGN.md`) are **optional** — they occur only when the reasoning process reveals:
- Gaps in existing design documentation
- Contradictions between research findings and current design
- New architectural decisions that need explicit documentation

Do NOT automatically update project files; use the teach-me dialogue to determine whether updates are warranted based on what we discover together.

## Critical Teaching Principle

**Never assume prior knowledge.** Always begin Stage 2 with a discovery interview to calibrate the learner's current understanding of both the research topic AND related concepts. Even if the research report seems clear, the learner may need foundational concepts explained before they can reason about design implications.

Common assumption traps to avoid:
- Assuming familiarity with specific frameworks, libraries, or tools mentioned in the research
- Assuming the learner knows why certain patterns matter before explaining the underlying problem
- Jumping to "which option do you prefer" before ensuring the learner understands what the options actually are

The discovery interview must probe for gaps in prerequisite knowledge, not just confidence levels. If the learner says "I don't know X," treat it as a teaching opportunity, not a blocker.

## Implementation

This skill is pure orchestration — it contains no research or teaching logic itself. It:

1. Dispatches research via `task` tool (`agent_type: "research"`)
2. Waits for completion notification
3. Reads research report from session state
4. Invokes `teach-me` skill with report path as context
5. Monitors for design documentation updates

For underlying capabilities, see bundled `research/SKILL.md` and `teach-me/SKILL.md`.
