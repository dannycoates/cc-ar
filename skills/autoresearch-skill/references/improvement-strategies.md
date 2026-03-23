# Skill Improvement Strategies

A catalog of improvement strategies for the autoresearch skill loop, organized
by category. Use these as a menu of options when proposing hypotheses during
the improvement loop.

## Category 1: Trigger Description

Improvements to when and how reliably the skill activates.

### Expand trigger phrases
Add specific user phrases that should trigger the skill but currently don't.
Review the criteria and test prompts to identify missing trigger language.

**Example**: A TypeScript skill missing "configure path aliases" as a trigger
when path alias support is a criterion.

### Disambiguate triggers
Clarify boundaries with overlapping skills. Add negative trigger phrases
("NOT for X") when confusion is likely.

### Add domain-specific triggers
Include jargon, abbreviations, and alternative phrasings that domain experts
use naturally.

## Category 2: Content Coverage

Improvements to what the skill teaches.

### Add missing topic
Identify a topic required by the criteria that has no coverage. Create a new
section in SKILL.md or a new reference file.

### Deepen existing topic
A topic exists but at insufficient depth. Add concrete patterns, code examples,
or decision guidance.

### Add edge cases
Cover scenarios that are uncommon but important to the criteria. Often the
highest-impact improvement for skills that already cover the basics.

### Add examples
Include concrete, runnable code examples or configuration snippets. Examples
are high-signal, low-noise content for Claude.

### Add decision guidance
When multiple approaches exist, add guidance on when to use each. Decision
trees, comparison tables, or "use X when Y" rules.

## Category 3: Structure and Organization

Improvements to how content is organized.

### Progressive disclosure rebalance
Move detailed content from SKILL.md to references/ (if SKILL.md is too long)
or promote key content from references/ to SKILL.md (if important content is
buried).

**Rule of thumb**: SKILL.md handles the "what to do" workflow; references/
handle the "how exactly" details.

### Section reorder
Reorder sections so the most commonly needed content appears first. Prioritize
by frequency of use across test prompts.

### Create new reference file
Split a large reference file into focused topics, or extract a section of
SKILL.md into a dedicated reference.

### Consolidate references
Merge small, related reference files that are always used together.

### Add cross-references
Ensure SKILL.md points to all reference files, and reference files point back
to related content.

## Category 4: Clarity and Precision

Improvements to how clearly instructions are communicated.

### Clarify ambiguous instructions
Identify instructions that could be interpreted multiple ways. Add constraints,
examples, or explicit "do X, not Y" guidance.

### Convert prose to structured format
Replace dense paragraphs with tables, numbered steps, or bullet lists.
Structured content is faster to scan and less prone to misinterpretation.

### Add anti-patterns
Explicitly state what NOT to do. Anti-patterns ("Common Mistakes") are
often more actionable than positive guidance.

### Improve code examples
Ensure code examples are complete (not snippets that require guessing),
correct (actually work), and annotated (key lines explained).

## Category 5: Simplification

Removing unnecessary content -- often the highest-value changes.

### Remove redundant content
Identify content that says the same thing in different words. Keep the clearest
version.

### Remove outdated content
Content that references deprecated APIs, old patterns, or superseded
approaches. Replace with current best practices or delete.

### Reduce preamble
Remove introductory text that doesn't provide actionable guidance. Lead with
instructions, not context-setting.

### Flatten nesting
Simplify deeply nested section hierarchies. If a subsection has only one
paragraph, merge it into the parent.

## Strategy Selection Heuristic

When choosing which strategy to apply next:

1. **Start with coverage gaps**: If any criterion scores 1-2, prioritize
   adding missing content (Category 2).
2. **Then improve depth**: If criteria score 3, deepen coverage or add
   examples (Category 2).
3. **Then optimize structure**: If content exists but isn't effective,
   reorganize (Category 3).
4. **Then refine clarity**: If organization is good but scores plateau,
   improve precision (Category 4).
5. **Always consider simplification**: At any point, removing unhelpful
   content can improve scores by reducing noise (Category 5).
6. **Trigger improvements last**: Only focus on Category 1 if the skill
   isn't activating when it should.

## Combining Strategies

After individual strategies plateau, try combinations:

- **Add topic + Add examples**: New content with immediate illustration
- **Deepen topic + Create reference file**: Expand coverage without bloating SKILL.md
- **Remove redundancy + Restructure sections**: Simplify while reorganizing
- **Add decision guidance + Add anti-patterns**: Help Claude choose correctly
  by showing both right and wrong approaches

## When Stuck (Plateau Recovery)

If 3+ consecutive iterations are discarded:

1. **Re-read the lowest-scoring criterion's rubric levels carefully** --
   often the gap between level 3 and 4 is very specific.
2. **Look at the evaluator's SUGGESTION field** from recent evaluations.
3. **Try a radical restructure** -- completely rewrite a section rather than
   incremental edits.
4. **Try the opposite** -- if you've been adding content, try removing.
   If you've been restructuring, try deepening.
5. **Focus on a different criterion** -- the current one may be near its
   ceiling given the skill's scope.
