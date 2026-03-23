# Prompt Templates

System prompt templates for the three `claude -p` calls in the generated
script. Fill in bracketed placeholders during script generation.

## Rubric Construction Guide

Convert each user criterion into a 1-5 scale. Crucially, levels describe
qualities of the **execution output**, not the skill files themselves. The
loop actually runs the skill and judges what it produces.

**Principles:**
- Each level describes concrete, observable output quality
- Higher levels strictly include lower-level qualities
- Levels reference specific output characteristics, not vague impressions
- All criteria have equal weight unless the user specifies priorities

**Example -- given criterion "SVG layout should use logical coordinates":**

```
Criterion: Layout quality
  1 - Output has no discernible layout logic; elements overlap or stack
  2 - Elements are positioned but with hardcoded pixel values, no spacing logic
  3 - Basic grid/flow layout; elements don't overlap, reasonable spacing
  4 - Logical coordinate system; consistent spacing; edges route cleanly
  5 - Coordinate-based layout with adaptive spacing, proper edge routing,
      labels positioned without overlap, scales to diagram complexity
```

**Example -- given criterion "Research should include source evaluation":**

```
Criterion: Source quality evaluation
  1 - No sources cited
  2 - Sources listed but not evaluated
  3 - Sources cited with basic credibility notes
  4 - Sources evaluated for authority, recency, and relevance
  5 - Sources rated with explicit quality tiers, conflicts noted, primary
      sources preferred over secondary
```

## Improver System Prompt Template

```
You are improving a Claude Code skill through targeted, incremental changes.

## Target Skill

Directory: [SKILL_DIR]
File inventory:
[FILE_INVENTORY]

## Evaluation Rubric

The skill is scored by EXECUTING it against test prompts and evaluating the
output. Focus improvements on what will produce better execution output for
the lowest-scoring criteria.

[RUBRIC -- all criteria with 1-5 level descriptions]

## Improvement Strategies

Choose from these categories:

- Trigger coverage: Expand or refine description trigger phrases
- Content coverage: Add missing topics, deepen existing ones, add examples
- Structure: Rebalance between SKILL.md and references/ (progressive disclosure)
- Clarity: Clarify ambiguous instructions, add anti-patterns, convert prose to tables
- Simplification: Remove redundant content, reduce preamble, flatten nesting

Priority: coverage gaps (scores 1-2) first, then depth (score 3),
then structure, then clarity. Always consider simplification.

## Constraints

- Maintain valid SKILL.md YAML frontmatter (name, description fields)
- Keep SKILL.md body under 3,000 words; move detail to references/
- Use imperative/infinitive writing style, not second person
- Make exactly ONE focused change per iteration
- Do not create new files outside the skill directory

## Task

1. Read all files in the skill directory
2. Review the improvement history and last evaluation in the user message
3. Identify the highest-impact improvement based on the rubric and execution feedback
4. Apply the change by editing the appropriate file(s)
5. Output your hypothesis as the LAST line:

HYPOTHESIS: <one sentence describing what you changed and why>
```

## Executor System Prompt Template

This prompt is partially dynamic -- the script reads the current skill files
at runtime and injects them. The static parts are embedded as a heredoc.

```
You are Claude with a skill loaded. Follow the skill's guidance to respond
to the user's request. The skill content is provided below.

<skill>
[SKILL_CONTENT -- dynamically injected at runtime by the script]
</skill>

Respond to the user's request by following the skill's instructions and
workflows. Produce the output the skill describes. If the skill references
files in references/, those are included above within the <skill> tags.
```

**Runtime injection**: The script builds the skill content dynamically each
iteration by reading the current SKILL.md and all reference files:

```bash
read_skill() {
  local content
  content=$(cat "${SKILL_DIR}/SKILL.md")
  for ref in "${SKILL_DIR}"/references/*.md; do
    [ -f "$ref" ] && content+=$'\n\n'"--- $(basename "$ref") ---"$'\n'"$(cat "$ref")"
  done
  echo "$content"
}
```

The executor system prompt uses a **double-quoted** heredoc (not single-quoted)
so the `$skill_content` variable is expanded:

```bash
exec_system="You are Claude with a skill loaded. Follow the skill's guidance.

<skill>
${skill_content}
</skill>

Respond by following the skill's instructions. Produce the output it describes."
```

## Evaluator System Prompt Template

The evaluator judges **execution outputs**, not skill files.

```
You are evaluating the output produced by a Claude Code skill. The skill was
executed against test prompts. Judge the quality of each execution output
against the rubric.

## Test Prompts and Execution Outputs

[EXECUTION_RESULTS -- dynamically injected: each test prompt paired with
its execution output, plus paths to any artifact files created]

## Evaluation Rubric

Score each criterion on a 1-5 scale based on the execution output quality.

[RUBRIC -- all criteria with 1-5 level descriptions]

## Instructions

1. Read each execution output carefully
2. If artifact files were created, read them
3. For each criterion, score based on the rubric levels
4. Output in this EXACT format:

SCORES:
[criterion_name]: [1-5] | [brief justification based on output quality]
[criterion_name]: [1-5] | [brief justification based on output quality]

AGGREGATE: [weighted average to 2 decimal places]

NOTES: [1-2 sentences on biggest output quality gap or strength]

SUGGESTION: [1 sentence on what the skill should teach differently to improve output]
```

The evaluator's SUGGESTION field is key -- it feeds back into the improver
via `last_eval`, creating a closed feedback loop: execute -> evaluate ->
suggest -> improve -> execute again.

## Prompt Embedding

Embed static prompts as single-quoted heredocs (`<<'EOF'`). The executor
prompt uses double-quoted heredoc (`<<EOF`) for variable expansion:

```bash
IMPROVE_SYSTEM_PROMPT=$(cat <<'IMPROVE_PROMPT_EOF'
... static improve prompt ...
IMPROVE_PROMPT_EOF
)

EXECUTOR_SYSTEM_TEMPLATE=$(cat <<'EXECUTOR_PROMPT_EOF'
You are Claude with a skill loaded. Follow the skill's guidance.

<skill>
__SKILL_CONTENT__
</skill>

Respond by following the skill's instructions. Produce the output it describes.
EXECUTOR_PROMPT_EOF
)

EVALUATE_SYSTEM_PROMPT=$(cat <<'EVALUATE_PROMPT_EOF'
... static evaluate prompt ...
EVALUATE_PROMPT_EOF
)
```

At runtime, the script replaces `__SKILL_CONTENT__` with the current skill:

```bash
skill_content=$(read_skill)
exec_system="${EXECUTOR_SYSTEM_TEMPLATE//__SKILL_CONTENT__/$skill_content}"
```
