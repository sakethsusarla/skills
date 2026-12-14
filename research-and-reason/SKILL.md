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

**Pre-requisite — Load Project Context:**
Before starting the dialogue, read relevant project documentation to ground the reasoning in existing design decisions:
- Check for DESIGN.md, architecture docs, or ADRs mentioned in the issue/ticket
- Read wireframes, color palettes, or interface specs that constrain the solution
- Identify what's already specified vs. what needs decision-making

This ensures questions reference actual project constraints, not generic best practices.

**Invocation:** Loads `teach-me` skill with research report as context

**Scope:** Interactive Socratic dialogue grounded in research findings AND project context
- Discovery interview calibrates learner's current understanding
- Questions reference specific research findings AND existing design decisions
- Focus on design implications, not re-teaching the facts
- Present findings one at a time, reasoned against project constraints

**Input contract:** Research report must exist and be cited during dialogue. Tutor prompts include:
- "The research found X — how does that change your approach to Y?"
- "Given the three patterns documented, which aligns with your constraints?"
- "DESIGN.md specifies Z — does finding X support or contradict that?"

**Pacing rule:** Present ONE research finding at a time. Reason through it against project context before moving to the next. Do not dump multiple findings simultaneously.

**Output:** The primary output is reasoned understanding of trade-offs and design decisions through interactive dialogue. 

**CRITICAL CONSTRAINT — Complete Reasoning Before Any Documentation Updates:**
- Stage 2 MUST complete a full Socratic dialogue cycle (discovery interview → teach → check → practice → reflect) BEFORE considering any project file updates
- Project file updates (e.g., `docs/DESIGN.md`) are forbidden during Stage 2 unless:
  1. The learner has demonstrated understanding through successful practice/retrieval checks
  2. The reasoning dialogue has revealed specific gaps or contradictions in existing documentation
  3. The learner explicitly requests documentation updates after completing the reasoning cycle
- If documentation updates seem warranted, offer them as a separate follow-up action AFTER the reasoning dialogue completes

## Critical Teaching Principle

**Never assume prior knowledge.** Always begin Stage 2 with a discovery interview to calibrate the learner's current understanding of both the research topic AND related concepts. Even if the research report seems clear, the learner may need foundational concepts explained before they can reason about design implications.

Common assumption traps to avoid:
- Assuming familiarity with specific frameworks, libraries, or tools mentioned in the research
- Assuming the learner knows why certain patterns matter before explaining the underlying problem
- Jumping to "which option do you prefer" before ensuring the learner understands what the options actually are

The discovery interview must probe for gaps in prerequisite knowledge, not just confidence levels. If the learner says "I don't know X," treat it as a teaching opportunity, not a blocker.

## Implementation

This skill is pure orchestration — it contains no research or teaching logic itself. It follows this strict sequence:

1. Dispatch research via `task` tool (`agent_type: "research"`)
2. Wait for completion notification
3. Read research report from session state
4. **Load project context** — read DESIGN.md, wireframes, color palettes, ADRs, or other docs referenced in the issue/ticket
5. Load `teach-me` skill with report path as context
6. Begin discovery interview, grounding questions in BOTH research findings AND project constraints
7. Present ONE finding at a time, reason through it against project context before moving to next
8. **Complete full teach-me reasoning cycle** (discovery → teach → check → practice → reflect)
9. ONLY after reasoning completes, evaluate whether documentation updates are needed
10. If updates are warranted and learner confirms, invoke appropriate update skill (e.g., `/update-doc`, `/update-design-doc`)

For underlying capabilities, see bundled `research/SKILL.md` and `teach-me/SKILL.md`.

## Anti-Patterns Specific to This Skill

❌ **Jumping from research directly to documentation updates**
- The reasoning dialogue is where trade-offs are understood and decisions emerge
- Skipping Stage 2's Socratic dialogue means the learner hasn't done the cognitive work

❌ **Treating documentation updates as the primary goal**
- The deliverable is understanding, not updated files
- Documentation updates may or may not follow; they're a separate concern

❌ **Skipping project context loading**
- DESIGN.md, wireframes, color palettes, and ADRs constrain valid solutions
- Questions must reference actual project constraints, not generic best practices
- Read relevant docs before starting the reasoning dialogue

❌ **Bombarding with multiple findings at once**
- Present ONE research finding at a time
- Reason through it against project context before moving to the next
- Cognitive load matters — don't dump the entire report in one turn

❌ **Assuming the learner knows enough to skip discovery**
- Probe for gaps in prerequisite knowledge
- "I've used QR codes before" doesn't mean "I understand Angular signal reactivity patterns"

❌ **Confusing fluency with mastery during reasoning**
- Repeating research findings ≠ understanding design implications
- Push for application: "Given these three libraries, which would you choose for our specific constraints and why?"
