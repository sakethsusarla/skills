---
name: ticket-closure-comment
description: Draft a closure comment for a completed ticket/issue. Captures what was decided or implemented, key trade-offs, and artifact links in a durable summary. Generates the comment text for user review — does NOT post it. Use when closing issues, finishing tickets, or documenting completed work. Requires explicit user invocation.
---

# Ticket Closure Comment

This skill drafts a closure comment for completed tickets that captures the outcome in a durable, scannable format. The comment serves future readers who want to understand what happened without re-reading the entire thread.

**Important:** This skill only generates the comment text. It does NOT post anything to GitHub or any issue tracker. The user must manually post the generated comment.

## When to Use

**Trigger conditions:**
- User explicitly says "draft closure comment" or "write closing comment"
- User asks to summarize what was done on a ticket
- Work is verified complete and user wants to document the outcome before closing

**Not for:**
- Automatically posting comments (this skill never posts)
- Writing commit messages or PR descriptions
- Creating status updates mid-work
- Archiving or deleting tickets

## Closure Comment Template

All closure comments follow this structure:

```markdown
## Outcome

<2-3 sentences describing what was decided, built, or resolved. Focus on the result, not the process.>

## Key Decisions

- <Decision 1>: <brief rationale if non-obvious>
- <Decision 2>: <brief rationale if non-obvious>
- <Decision 3>: <only include if there were meaningful trade-offs>

## Artifacts

- [<Artifact name>](<link>): <what it is>
- [<Artifact name>](<link>): <what it is>
- [PR #N](<link>): <brief description of changes>

## Notes

<Any important context for future readers: edge cases discovered, assumptions made, follow-up work identified. Keep brief.>
```

### Section Guidelines

**Outcome:**
- State what was accomplished, not how you got there
- Use past tense ("Decided X", "Built Y", "Resolved Z")
- 2-3 sentences maximum
- No implementation details

**Key Decisions:**
- List only decisions that involved trade-offs or ambiguity
- Include brief rationale only if the choice wasn't obvious
- Omit routine decisions (e.g., "Used TypeScript" needs no explanation in a TS project)
- 3-5 bullets typical; more only if truly warranted

**Artifacts:**
- Link to everything created or changed: design docs, ADRs, PRs, research notes
- Use descriptive link text (not "click here")
- Include GitHub issue/PR links using full `owner/repo#N` format for cross-repo references
- Order by importance (most relevant first)

**Notes:**
- Optional section for edge cases, gotchas, or follow-ups
- Only include if genuinely useful for future readers
- Keep to 2-3 bullets maximum
- Don't use this for implementation details (those belong in code/PRs)

## Process

### Step 1: Gather Context

Ask the user:
1. Which ticket/issue is being closed? (provide number or link)
2. What was the core question or problem?
3. What was decided or built?

If the user just finished working on the ticket in the current session, you can infer answers from conversation history. Summarize back for confirmation.

### Step 2: Identify Artifacts

Search for artifacts created during this work:
- Check git log for recent commits
- Look for files created or modified
- Check for PRs opened
- Review any research notes or investigation files

Use `list_artifacts_and_references` tool if available to find recorded artifacts.

Present found artifacts to user for confirmation and ask if anything is missing.

### Step 3: Draft Closure Comment

Using the template above, draft the closure comment. Apply writing principles from the [update-doc](../update-doc/) skill:

**Concise and direct:**
- ❌ Bad: "After extensive research and consideration of multiple alternatives, we ultimately determined that..."
- ✅ Good: "Chose in-memory ring buffer over database writes."

**Decision-focused:**
- Record what was chosen, not what was considered
- Rationale only if the choice was non-obvious

**Future-reader oriented:**
- Write for someone scanning this months later
- Assume they haven't read the full thread
- Make it self-contained

**No implementation details:**
- ❌ Bad: "Modified `match.go` lines 42-67 to add signal handler"
- ✅ Good: "Implemented MatchSignal handler for log retrieval"

### Step 4: Review Against Template

Verify the draft includes:
- [ ] Outcome section (2-3 sentences)
- [ ] Key Decisions section (only meaningful trade-offs)
- [ ] Artifacts section (all relevant links)
- [ ] Notes section (only if needed)
- [ ] No implementation details
- [ ] No deliberation or alternatives considered
- [ ] Concrete, specific language
- [ ] Links use correct format (`owner/repo#N` for cross-repo)

### Step 5: Show Draft to User

Present the drafted closure comment to the user. Ask:
- Does this accurately capture what was done?
- Are all important artifacts linked?
- Is anything critical missing?
- Should any section be expanded or trimmed?

### Step 6: Iterate if Needed

If the user requests changes:
- Revise the draft accordingly
- Re-check against template
- Show updated version

If satisfied, the draft is ready for manual posting.

### Step 7: Provide Draft for Manual Posting

**This skill does NOT post the comment.** 

Provide the final draft to the user with instructions:
1. Copy the comment text above
2. Paste it into the issue/ticket comment field
3. Post manually

Optionally suggest: "Consider closing the issue after posting if all work is complete."

## Examples

### Example 1: Decision Ticket Closure

**Context:** Issue #23 about action-log retrieval path was resolved after grilling session.

**Draft:**

```markdown
## Outcome

Decided on single shared 100-entry ring buffer for action logs with HTTP RPC retrieval via Nakama's MatchSignal API. Player-specific views are filtered projections at read time.

## Key Decisions

- Single global buffer (not per-player): Simpler implementation, lower memory (~10 KB vs ~70 KB), filtering cost negligible (< 1 μs)
- MatchSignal API for retrieval: Official mechanism for HTTP RPC → live match state, thread-safe, no persistence required
- No pagination: ≤100 entries is ~15 KB payload, trivial for modern networks
- Circular overflow: Oldest entries overwritten when buffer full; response includes metadata (`total_count`, `buffer_full`, `oldest_tick`)

## Artifacts

- [docs/DESIGN.md](https://github.com/sakethsusarla/tm-resource-tracker/blob/main/docs/DESIGN.md): Updated with action log architecture
- [Research: Log retrieval feasibility](file:///home/saketh/Repos/tm-resource-tracker/tickets/23/log-retrieval-research.md): Technical analysis of MatchSignal API and alternatives
- [PR #24](https://github.com/sakethsusarla/tm-resource-tracker/pull/24): DESIGN.md updates

## Notes

- Buffer starts tracking from match creation (includes join events, lifecycle events)
- Existing generation-change persistence provides reasonable crash recovery; no additional batch persistence added for v1
```

### Example 2: Implementation Ticket Closure

**Context:** Issue #12 about implementing resource validation was completed.

**Draft:**

```markdown
## Outcome

Implemented universal resource validation bounds in Go runtime module. All resource edits now validated server-side before application.

## Key Decisions

- Universal bounds only (no corporation-specific rules): Aligns with v1 scope excluding card tracking
- Server-authoritative validation: Client optimistic updates revert if validation fails
- MC production floor at -15: Allows negative production for corporations like Helion, but prevents unbounded decreases

## Artifacts

- [server/runtime/validation.go](https://github.com/sakethsusarla/tm-resource-tracker/blob/main/server/runtime/validation.go): Validation logic
- [PR #15](https://github.com/sakethsusarla/tm-resource-tracker/pull/15): Implementation and tests

## Notes

- Production rates have no upper cap (matches TM rules)
- Current resources clamped to ≥ 0 (can't go negative)
- Moderator edits bypass same validation rules but logged distinctly for audit
```

## Common Mistakes to Avoid

❌ **Including implementation details**
- ❌ Bad: "Added `validateResource()` function in `validation.go` line 23"
- ✅ Good: "Server validates all resource edits against universal bounds"

❌ **Listing every file changed**
- Link to the PR instead; let readers inspect the diff if needed
- Only call out specific files if they're particularly important

❌ **Explaining the decision process**
- ❌ Bad: "We debated between Redis and in-memory buffers for several hours before settling on..."
- ✅ Good: "Chose in-memory buffers for simplicity and performance"

❌ **Omitting artifact links**
- Always link to what was created or changed
- Use absolute URLs, not relative paths

❌ **Using vague language**
- ❌ Bad: "Made some improvements to the validation system"
- ✅ Good: "Implemented server-side resource validation with universal bounds"

## Integration with Other Skills

- **update-doc**: Applies anti-bloat writing principles when drafting the comment
- **update-design-doc**: If the ticket resulted in design doc changes, ensure those updates follow anti-bloat principles before drafting closure
- **grilling**: After a grilling session concludes with decisions, use this skill to capture the outcome
- **expectations**: If decisions or gotchas emerged during work, determine whether they belong in the closure comment or elsewhere (GLOSSARY.md, ADRs, etc.)

## Quality Checklist

Before providing the draft to the user:

- [ ] Outcome section is 2-3 sentences, states what was done
- [ ] Key Decisions lists only meaningful trade-offs (3-5 bullets)
- [ ] All artifacts are linked (design docs, PRs, research notes)
- [ ] No implementation details (code changes, file paths, line numbers)
- [ ] No deliberation or alternatives considered
- [ ] Language is concrete and specific
- [ ] Links use correct format for cross-repo references
- [ ] Notes section included only if genuinely useful
- [ ] User has confirmed accuracy and completeness
- [ ] Draft provided for manual posting (skill did NOT post)
