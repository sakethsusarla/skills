---
name: update-doc
description: Update any documentation with concise, articulate prose. Enforces anti-bloat writing rules for docs, wikis, guides, and policies. Extends to design docs via update-design-doc skill.
---

# Update Documentation

This skill provides generic principles for updating any documentation file with concise, articulate prose. It enforces writing discipline that prevents bloat, jargon, and slop from creeping into documents that serve as references for future readers.

## When to Use

**Trigger conditions:**
- User asks to "update docs" or "make this more articulate"
- Writing or editing any authoritative document (README, guide, policy, spec)
- Need to ensure writing remains clear and free of filler
- A document has become verbose or jargon-heavy

**Not for:**
- Creating new documents from scratch (use appropriate creation skill)
- Code comments or inline documentation
- Casual notes or temporary files
- Documents where verbosity is intentional (legal contracts, detailed tutorials)

## Anti-Bloat Writing Rules

These rules apply to **any** documentation update. Check every proposed edit against these principles:

### 1. Write Decisions, Not Deliberation

Record what was chosen, not the journey to reach it.

❌ **Bad:** "We considered using Redis but chose in-memory buffers because they're simpler and we don't need persistence for v1."

✅ **Good:** "Single shared ring buffer of 100 entries per room."

**Rationale belongs elsewhere:** If rationale is needed, put it in an ADR, ticket comment, or separate investigation note — not in the authoritative document.

### 2. Every Sentence Must Carry Weight

Remove anything that doesn't add information or change understanding.

**Eliminate:**
- Filler phrases: "it is important to note", "basically", "essentially"
- Hedging language: "might", "could potentially", "perhaps"
- Meta-commentary: "this section will discuss...", "as mentioned earlier"
- Obvious implications: Don't explain what readers can infer

❌ **Bad:** "It should be noted that the buffer wraps around when it becomes full, which means that the oldest entries are eventually overwritten."

✅ **Good:** "Buffer overwrites oldest entry when full."

### 3. Prefer Concrete Specifics Over Abstract Generalities

Name things precisely. Avoid vague qualifiers.

❌ **Bad:** "The system uses appropriate data structures for efficient storage."

✅ **Good:** "Single circular buffer (100 entries) with actor-tagged records."

❌ **Bad:** "Performance is significantly improved."

✅ **Good:** "Read latency reduced from 20ms to <1μs."

### 4. Remove Anything Inferable From Context

Trust the reader's intelligence. Don't restate what adjacent sections already say.

❌ **Bad:** "The server validates the request before applying changes. This validation happens on the server side, not the client."

✅ **Good:** "Server validates requests before applying changes."

### 5. Use Active Voice and Strong Verbs

Make the subject perform the action.

❌ **Bad:** "Changes are applied by the server after validation."

✅ **Good:** "Server validates and applies changes."

❌ **Bad:** "State is persisted to the database on generation advances."

✅ **Good:** "Server persists state on generation advances."

### 6. Minimal Modifiers

Avoid adjectives and adverbs unless they change meaning. Delete redundant intensifiers.

❌ **Bad:** "The system is very fast and highly reliable."

✅ **Good:** "System responds in <50ms with 99.9% uptime."

❌ **Bad:** "Significantly reduces memory usage."

✅ **Good:** "Reduces memory from 70 KB to 10 KB."

## The Update Process

### Step 1: Identify the Target Document

Ask the user which file to update. If unspecified, search for likely candidates based on context:
- `docs/*.md` for project documentation
- `README.md` for top-level docs
- Any `.md` file recently modified or mentioned in conversation

Confirm the target with the user before proceeding.

### Step 2: Read the Current State

Read the target document to understand:
- Existing structure and sections
- Current content and tone
- What needs changing

### Step 3: Clarify What Changed

Ask the user:
1. Which sections need updating?
2. What specific information should be added/removed/changed?
3. Are there any sections to delete entirely?

If the user just made a decision or completed work, you can infer the answers. Summarize back for confirmation.

### Step 4: Plan Surgical Edits

Identify the minimal set of edits needed:
- Which lines/sections to replace
- Which sentences to delete
- Which new paragraphs to insert

Show the user your planned edits. Format as:
```
Section X: Replace "old text" with "new text"
Section Y: Delete paragraph starting with "..."
Section Z: Add after line N: "new content"
```

### Step 5: Apply Anti-Bloat Rules

For each planned edit, verify it passes all six anti-bloat rules above. If any edit fails, rewrite it until it passes.

**Common violations to catch:**
- Including rationale or alternatives considered
- Using vague qualifiers ("significantly", "substantially", "dramatically")
- Explaining obvious mechanics
- Passive voice constructions
- Redundant modifiers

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
- A future reader would understand without additional context
- No "slop" (generic filler, hedge words, unnecessary qualifiers)

If any section fails this check, revise it before proceeding.

### Step 8: Confirm with User

Show the user a summary of changes made. Ask:
- Does this capture the information accurately?
- Is the language articulate and free of bloat?
- Would this be useful for a future reader?

If the user requests changes, iterate. If satisfied, the update is complete.

## Examples

### Example 1: Removing Ambiguity

**User request:** "The docs say 'uses efficient caching' but we decided on a specific LRU cache. Fix this."

**Process:**
1. Read current doc
2. Find "uses efficient caching"
3. Replace with: "LRU cache (max 1000 entries, 5-minute TTL)"
4. Check against anti-bloat rules (concrete, no hedging)
5. Apply edit

### Example 2: Trimming Verbose Section

**User request:** "This paragraph is too wordy. Make it concise."

**Original:**
> "It is important to understand that the system basically works by first validating the incoming request on the server side, and then essentially applying the requested changes to the current state. This validation step is really crucial because it ensures that only valid changes are actually persisted to the database."

**Revised:**
> "Server validates requests before applying changes."

**Check:** Removed filler ("important to understand", "basically", "essentially"), passive voice, obvious implications.

### Example 3: Updating After Decision

**User request:** "We decided to use MatchSignal for log retrieval. Update the transport section."

**Process:**
1. Read transport section
2. Find relevant paragraph
3. Replace vague language with specific decision
4. Remove any "we considered X but chose Y" deliberation
5. Apply edit

## Common Mistakes to Avoid

❌ **Including research findings or alternatives considered**
- Authoritative documents record decisions, not the journey
- Research belongs in tickets, investigation notes, or ADRs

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
- ✅ "HTTP RPC via MatchSignal retrieves logs"

## Integration with Other Skills

- **update-design-doc**: Uses this skill's anti-bloat rules, plus design-specific workflow
- **close-ticket**: Applies these writing principles when drafting closure comments
- **expectations**: Helps decide where to record decisions (this skill updates the doc once location is chosen)

## Quality Checklist

Before considering the update complete:

- [ ] Only decisions/facts are recorded (no deliberation)
- [ ] Every sentence carries weight (no filler, no hedging)
- [ ] Language is concrete and specific (no abstractions)
- [ ] Nothing inferable from context is stated
- [ ] Active voice throughout
- [ ] Minimal modifiers (adjectives/adverbs)
- [ ] No jargon without definition
- [ ] Future reader could understand without additional context
- [ ] Changes are minimal and surgical (no wholesale rewrites)
- [ ] Document remains internally consistent
