---
name: update-design-doc
description: Update authoritative design documents (DESIGN.md, ARCHITECTURE.md, etc.) with decisions made during a session. Extends the generic update-doc skill with design-specific workflow and document discovery. Use when updating design docs after grilling sessions or architectural decisions. Not for creating new docs from scratch.
---

# Update Design Document

This skill updates authoritative design documents with decisions made during development sessions. It extends the **update-doc** skill's anti-bloat writing rules with design-document-specific workflow steps.

**Prerequisite:** This skill assumes familiarity with the [update-doc](../update-doc/) skill's anti-bloat writing rules. Those rules apply here without repetition.

## When to Use

**Trigger conditions:**
- User says "update DESIGN.md" or "update the design doc"
- User wants to record architectural decisions in documentation
- A grilling session or decision process has concluded and needs to be captured
- User mentions making docs "articulate" or avoiding "bloat"

**Not for:**
- Creating new design documents from scratch
- Writing implementation code
- Recording meeting notes or brainstorming sessions
- Updating README files (unless they serve as the project's design doc)
- Generic documentation updates (use [update-doc](../update-doc/) instead)

## Anti-Bloat Rules

This skill inherits all six anti-bloat rules from the [update-doc](../update-doc/) skill:

1. Write decisions, not deliberation
2. Every sentence must carry weight
3. Prefer concrete specifics over abstract generalities
4. Remove anything inferable from context
5. Use active voice and strong verbs
6. Minimal modifiers

Refer to the update-doc skill for detailed explanations and examples of each rule.

## Design-Document-Specific Workflow

### Step 1: Identify the Target Document

If the user specified a file path, use it. Otherwise, search for likely candidates in this order:
- `docs/DESIGN.md`
- `docs/ARCHITECTURE.md`
- `DESIGN.md`
- `ARCHITECTURE.md`
- Any `*.md` file in `docs/` that appears to be a design document

Present options to the user and confirm which file to update.

### Step 2: Read the Current State

Read the target document to understand:
- Existing structure and sections
- Current decisions already recorded
- Writing style and tone used

### Step 3: Clarify What Changed

Ask the user:
1. Which sections need updating?
2. What specific decisions were made?
3. Are there any sections to remove entirely?

If the user just finished a grilling session, you can infer the answers from that conversation. Summarize the decisions back to the user for confirmation.

### Step 4: Plan Surgical Edits

Identify the minimal set of edits needed:
- Which lines/sections to replace
- Which sentences to delete
- Which new paragraphs to insert

Show the user your planned edits before applying them. Format as:
```
Section X: Replace "old text" with "new text"
Section Y: Delete paragraph starting with "..."
Section Z: Add after line N: "new content"
```

### Step 5: Apply Edits Against Anti-Bloat Rules

For each planned edit, verify it passes the anti-bloat checks from update-doc skill. If any edit fails, rewrite it until it passes.

**Common violations to catch:**
- Including rationale or alternatives considered (belongs in ADRs, not DESIGN.md)
- Using vague qualifiers ("significantly", "substantially", "dramatically")
- Explaining obvious mechanics
- Carrying research process into the decision record

### Step 6: Execute Edits

Use `edit` tool calls to make the changes. Batch independent edits together in one response.

**Important:**
- Never use `create` on an existing file (data loss risk)
- Make precise replacements, not wholesale rewrites
- Preserve existing formatting and structure unless explicitly changing it

### Step 7: Verify Articulation

After applying edits, read the updated sections and verify:
- No jargon-heavy passages remain
- Language is direct and clear
- A future agent reading this would understand the decision without additional context
- No "slop" (generic filler, hedge words, unnecessary qualifiers)

If any section fails this check, revise it before proceeding.

### Step 8: Confirm with User

Show the user a summary of changes made (git diff if available). Ask:
- Does this capture the decisions accurately?
- Is the language articulate and free of bloat?
- Would this be useful for a future session?

If the user requests changes, iterate. If satisfied, proceed to commit.

### Step 9: Commit (if applicable)

If the document is in a git repository:
```bash
git add <file>
git commit -m "docs(<scope>): <concise description of what changed>"
```

Use conventional commits format. Keep the commit message focused on what changed, not why or how.

## Examples

### Example 1: Updating Action Log Architecture

**User request:** "Update DESIGN.md to reflect our decision about action logs — single shared buffer, MatchSignal for retrieval, no pagination"

**Process:**
1. Read current DESIGN.md
2. Identify sections mentioning action logs
3. Plan edits:
   - Replace "Per-player and global action logs (last 100 each)" with "Single shared action log (last 100 entries, filterable by player)"
   - Update transport strategy to mention MatchSignal API
   - Add entry format with `tick` field
   - Document circular buffer overflow behavior
4. Check each edit against anti-bloat rules
5. Apply edits
6. Show diff to user for confirmation

### Example 2: Removing Ambiguity

**User request:** "The DESIGN.md says 'per-player and global' but we decided on just one global log. Fix this."

**Process:**
1. Find all references to "per-player" logs
2. Replace with language clarifying single shared buffer with filtered views
3. Ensure consistency across all sections
4. Verify no contradictory statements remain

## Common Mistakes to Avoid

❌ **Including research findings or alternatives considered**
- DESIGN.md records decisions, not the journey to reach them
- Research belongs in ticket artifacts or separate investigation notes

❌ **Rewriting entire sections when only a few lines changed**
- Be surgical — replace only what's necessary
- Preserve existing good prose

❌ **Using passive voice or weak verbs**
- ❌ "State is persisted by the server"
- ✅ "Server persists state"

❌ **Adding explanatory padding**
- ❌ "It should be noted that the buffer wraps around when full"
- ✅ "Buffer overwrites oldest entry when full"

❌ **Carrying uncertainty into the document**
- ❌ "The system might use HTTP RPC or possibly WebSocket messages"
- ✅ "HTTP RPC via MatchSignal retrieves logs from live match state"

## Integration with Other Skills

- **update-doc**: Provides the foundational anti-bloat writing rules this skill extends
- **grilling**: After a grilling session concludes, use this skill to capture the settled decisions
- **domain-modeling**: When domain terms are resolved, update GLOSSARY.md using similar principles
- **expectations**: If a decision or gotcha emerges during work, this skill helps determine where to record it

## Quality Checklist

Before considering the update complete:

- [ ] Only decisions are recorded (no deliberation, no alternatives)
- [ ] Every sentence carries weight (no filler, no hedging)
- [ ] Language is concrete and specific (no abstractions)
- [ ] Nothing inferable from context is stated
- [ ] Active voice throughout
- [ ] Minimal modifiers (adjectives/adverbs)
- [ ] No jargon without definition
- [ ] Future agent could understand this without additional context
- [ ] Changes are minimal and surgical (no wholesale rewrites)
- [ ] Document remains internally consistent
