# Script Structure

The generated script has three `claude -p` calls per iteration: **improve**
(modify the skill), **execute** (run the skill against test prompts),
**evaluate** (judge the execution output). Plus deterministic bash for git,
scoring, logging, and cleanup.

## Complete Script Template

```bash
#!/bin/bash
set -euo pipefail

# ============================================================
# Autoresearch improvement loop for: __SKILL_NAME__
# Generated: __DATE__
# Criteria: __CRITERIA_SUMMARY__
# ============================================================

SKILL_DIR="__SKILL_DIR__"
BRANCH="skill-improve/__TAG__"
TSV="improvements.tsv"
MAX_CONSECUTIVE_DISCARDS=3
EXECUTE_TOOLS="__EXECUTE_TOOLS__"

# --- Test prompts ---
TEST_PROMPTS=(
  __TEST_PROMPTS_ARRAY__
)
# Example:
# TEST_PROMPTS=(
#   "Convert this mermaid to SVG: graph LR; A-->B; B-->C"
#   "Draw a sequence diagram: Alice->>Bob: Hello; Bob-->>Alice: Hi"
# )

# --- Embedded prompts (single-quoted heredocs = no shell expansion) ---

IMPROVE_SYSTEM_PROMPT=$(cat <<'IMPROVE_PROMPT_EOF'
__FILLED_IMPROVE_SYSTEM_PROMPT__
IMPROVE_PROMPT_EOF
)

EXECUTOR_SYSTEM_TEMPLATE=$(cat <<'EXECUTOR_PROMPT_EOF'
You are Claude with a skill loaded. Follow the skill's guidance to respond
to the user's request. The skill content is provided below.

<skill>
__SKILL_CONTENT__
</skill>

Respond to the user's request by following the skill's instructions and
workflows. Produce the output the skill describes. If the skill references
files in references/, those are included above within the <skill> tags.
EXECUTOR_PROMPT_EOF
)

EVALUATE_SYSTEM_PROMPT=$(cat <<'EVALUATE_PROMPT_EOF'
__FILLED_EVALUATE_SYSTEM_PROMPT__
EVALUATE_PROMPT_EOF
)

# --- State ---
best_score="0"
consecutive_discards=0
iteration=0

# ============================================================
# HELPER FUNCTIONS
# ============================================================

# Read the current skill content (SKILL.md + all references).
# Called each iteration so the executor always gets the latest version.
read_skill() {
  local content
  content=$(cat "${SKILL_DIR}/SKILL.md")
  for ref in "${SKILL_DIR}"/references/*.md; do
    [ -f "$ref" ] || continue
    content+=$'\n\n'"--- $(basename "$ref") ---"$'\n'"$(cat "$ref")"
  done
  echo "$content"
}

# Execute the skill against all test prompts, collect outputs.
# Writes execution results to stdout as a formatted report.
execute_skill() {
  local skill_content exec_system result all_results=""
  skill_content=$(read_skill)
  exec_system="${EXECUTOR_SYSTEM_TEMPLATE//__SKILL_CONTENT__/$skill_content}"

  for i in "${!TEST_PROMPTS[@]}"; do
    local prompt="${TEST_PROMPTS[$i]}"
    local idx=$((i + 1))
    echo "  Executing test prompt ${idx}/${#TEST_PROMPTS[@]}..." >&2

    result=$(claude -p \
      "$prompt" \
      -s "$exec_system" \
      --allowedTools "$EXECUTE_TOOLS" \
      --max-turns 15 \
      --output-format text \
      2>/dev/null) || result="[EXECUTION ERROR]"

    all_results+="## Test Prompt ${idx}
${prompt}

## Execution Output ${idx}
${result}

"
  done

  # List any artifact files created
  local artifacts
  artifacts=$(__ARTIFACT_DETECTION__)
  if [ -n "$artifacts" ]; then
    all_results+="## Artifacts Created
${artifacts}
"
  fi

  echo "$all_results"
}

# Remove execution artifacts between iterations.
cleanup_artifacts() {
  __CLEANUP_COMMANDS__
}

# Print results on exit (normal or Ctrl+C).
summary() {
  echo ""
  echo "=== Results ==="
  column -t -s$'\t' "$TSV" 2>/dev/null || cat "$TSV"
  echo ""
  echo "Best score: $best_score"
  echo "Branch: $BRANCH"
  echo "Log: $TSV"
}
trap summary EXIT

# ============================================================
# SETUP
# ============================================================

echo "=== Setup ==="
git checkout -b "$BRANCH" 2>/dev/null || git checkout "$BRANCH"
printf 'commit\tscore\tstatus\thypothesis\n' > "$TSV"

# ============================================================
# BASELINE
# ============================================================

echo "=== Baseline: executing skill against test prompts ==="
exec_results=$(execute_skill)
cleanup_artifacts

echo "=== Baseline: evaluating execution output ==="
eval_output=$(claude -p \
  "## Execution Results
${exec_results}

Evaluate the execution outputs above." \
  -s "$EVALUATE_SYSTEM_PROMPT" \
  --allowedTools "Read,Glob" \
  --max-turns 8 \
  --output-format text \
  2>/dev/null)

best_score=$(echo "$eval_output" | grep -oP 'AGGREGATE:\s*\K[0-9.]+' | tail -1)
if [ -z "$best_score" ]; then
  echo "ERROR: Failed to extract baseline score."
  echo "Evaluator output:"
  echo "$eval_output"
  exit 1
fi

commit=$(git rev-parse --short HEAD)
printf '%s\t%s\tkeep\tbaseline\n' "$commit" "$best_score" >> "$TSV"
echo "Baseline score: $best_score"

last_eval="$eval_output"

# ============================================================
# MAIN LOOP
# ============================================================

while true; do
  iteration=$((iteration + 1))
  echo ""
  echo "=== Iteration $iteration ==="

  # ----------------------------------------------------------
  # Step 1: Propose and apply improvement (SUBJECTIVE)
  # ----------------------------------------------------------
  history=$(cat "$TSV")

  improve_input="## Improvement History (TSV)
${history}

## Last Evaluation
${last_eval}

## Task
Read all files in ${SKILL_DIR}/. Analyze the history and last evaluation.
The evaluation was based on EXECUTING the skill against test prompts and
judging the output. Propose and apply ONE improvement that will produce
better execution output. Output your hypothesis as the LAST line:

HYPOTHESIS: <description>"

  echo "  Improving..."
  improve_output=$(claude -p \
    "$improve_input" \
    -s "$IMPROVE_SYSTEM_PROMPT" \
    --allowedTools "Read,Edit,Write,Glob" \
    --max-turns 15 \
    --output-format text \
    2>/dev/null)

  hypothesis=$(echo "$improve_output" | grep -oP 'HYPOTHESIS:\s*\K.*' | tail -1)
  if [ -z "$hypothesis" ]; then
    hypothesis="(could not extract hypothesis)"
  fi
  echo "  Hypothesis: $hypothesis"

  # ----------------------------------------------------------
  # Step 2: Git commit (DETERMINISTIC)
  # ----------------------------------------------------------
  git add "$SKILL_DIR"

  if git diff --cached --quiet; then
    echo "  No changes made. Recording as crash."
    printf '%s\t%s\tcrash\t%s (no changes)\n' "-------" "0.00" "$hypothesis" >> "$TSV"
    consecutive_discards=$((consecutive_discards + 1))
    if [ "$consecutive_discards" -ge "$MAX_CONSECUTIVE_DISCARDS" ]; then
      echo "Plateau: $MAX_CONSECUTIVE_DISCARDS consecutive failures. Stopping."
      break
    fi
    continue
  fi

  git commit -m "autoresearch: $hypothesis" --quiet
  commit=$(git rev-parse --short HEAD)

  # ----------------------------------------------------------
  # Step 3: Execute skill against test prompts (SUBJECTIVE)
  # ----------------------------------------------------------
  echo "  Executing skill..."
  exec_results=$(execute_skill)
  cleanup_artifacts

  # ----------------------------------------------------------
  # Step 4: Evaluate execution output (SUBJECTIVE)
  # ----------------------------------------------------------
  echo "  Evaluating..."
  eval_output=$(claude -p \
    "## Execution Results
${exec_results}

Evaluate the execution outputs above." \
    -s "$EVALUATE_SYSTEM_PROMPT" \
    --allowedTools "Read,Glob" \
    --max-turns 8 \
    --output-format text \
    2>/dev/null)

  score=$(echo "$eval_output" | grep -oP 'AGGREGATE:\s*\K[0-9.]+' | tail -1)

  if [ -z "$score" ]; then
    echo "  Failed to extract score. Treating as crash."
    git reset --hard HEAD~1 --quiet
    printf '%s\t%s\tcrash\t%s (eval failed)\n' "$commit" "0.00" "$hypothesis" >> "$TSV"
    consecutive_discards=$((consecutive_discards + 1))
  else
    echo "  Score: $score (best: $best_score)"

    # --------------------------------------------------------
    # Step 5: Keep/discard decision (DETERMINISTIC)
    # --------------------------------------------------------
    if [ "$(echo "$score > $best_score" | bc -l)" -eq 1 ]; then
      echo "  >>> KEEP"
      printf '%s\t%s\tkeep\t%s\n' "$commit" "$score" "$hypothesis" >> "$TSV"
      best_score="$score"
      last_eval="$eval_output"
      consecutive_discards=0
    else
      echo "  >>> DISCARD"
      git reset --hard HEAD~1 --quiet
      printf '%s\t%s\tdiscard\t%s\n' "$commit" "$score" "$hypothesis" >> "$TSV"
      consecutive_discards=$((consecutive_discards + 1))
    fi
  fi

  # ----------------------------------------------------------
  # Step 6: Plateau check (DETERMINISTIC)
  # ----------------------------------------------------------
  if [ "$consecutive_discards" -ge "$MAX_CONSECUTIVE_DISCARDS" ]; then
    echo ""
    echo "Plateau: $MAX_CONSECUTIVE_DISCARDS consecutive discards. Stopping."
    break
  fi
done
```

## Placeholder Reference

| Placeholder | Filled by | Example |
|---|---|---|
| `__SKILL_NAME__` | skill dir name | `mermaid-svg` |
| `__DATE__` | generation date | `2026-03-20` |
| `__CRITERIA_SUMMARY__` | one-line criteria | `layout quality, edge routing, styling` |
| `__SKILL_DIR__` | relative path | `skills/mermaid-svg` |
| `__TAG__` | run identifier | `mermaid-svg-mar20` |
| `__EXECUTE_TOOLS__` | from execution profile | `Read,Write,Glob` |
| `__TEST_PROMPTS_ARRAY__` | quoted prompt strings | `"Convert this..." "Draw a..."` |
| `__ARTIFACT_DETECTION__` | command to list artifacts | `ls *.svg 2>/dev/null` |
| `__CLEANUP_COMMANDS__` | commands to remove artifacts | `rm -f *.svg` |
| `__FILLED_IMPROVE_SYSTEM_PROMPT__` | complete improve prompt | (from template) |
| `__FILLED_EVALUATE_SYSTEM_PROMPT__` | complete evaluate prompt | (from template) |

## Execution Profile Examples

### Skill that produces files (mermaid-svg)
```bash
EXECUTE_TOOLS="Read,Write,Glob"
# Artifact detection:
artifacts=$(ls *.svg 2>/dev/null)
# Cleanup:
rm -f *.svg
```

### Skill that produces code (typescript)
```bash
EXECUTE_TOOLS="Read,Write,Edit,Glob"
# Artifact detection:
artifacts=$(find . -maxdepth 1 -name '*.ts' -newer "$TSV" 2>/dev/null)
# Cleanup:
find . -maxdepth 1 -name '*.ts' -newer "$TSV" -delete 2>/dev/null
```

### Skill that produces text only (research)
```bash
EXECUTE_TOOLS="Read,WebSearch,WebFetch"
# Artifact detection:
artifacts=""
# Cleanup:
: # no-op
```

### Skill that runs scripts (javascript with node)
```bash
EXECUTE_TOOLS="Read,Write,Edit,Glob,Bash"
# Artifact detection:
artifacts=$(ls *.js *.mjs 2>/dev/null)
# Cleanup:
rm -f *.js *.mjs
```

## Key Design Points

### Dynamic skill loading via `read_skill`

The executor must use the **current** skill content each iteration, since the
improver just modified it. `read_skill` concatenates SKILL.md with all
reference files at runtime. The `__SKILL_CONTENT__` placeholder in the
executor template is replaced via bash string substitution.

### Execute then cleanup, before evaluation

The execution step runs all test prompts, then `cleanup_artifacts` removes
any files created. This ensures execution outputs are captured in
`exec_results` (text) but the working directory is clean for the next
iteration. The evaluator receives the outputs as text, not file paths.

Exception: if the evaluator needs to read artifact files (e.g., to inspect
SVG structure), move the cleanup AFTER evaluation and give the evaluator
`Read,Glob` tools. The script structure supports both patterns -- during
generation, decide based on the execution profile.

### Three `claude -p` calls per iteration

| Call | Purpose | Tools | Max turns |
|---|---|---|---|
| Improve | Modify skill files | Read,Edit,Write,Glob | 15 |
| Execute (per prompt) | Run skill against test prompt | From profile | 15 |
| Evaluate | Judge execution outputs | Read,Glob | 8 |

### Feedback loop

The evaluator's SUGGESTION field flows back to the improver via `last_eval`:

```
Improve -> Edit skill -> Execute -> Evaluate -> SUGGESTION -> Improve -> ...
```

This creates a closed loop where the evaluation directly informs the next
improvement hypothesis.

### Cleanup idempotency

Cleanup commands must be safe to run even if no artifacts exist (use
`rm -f`, `2>/dev/null`, or `|| true`). The cleanup runs after every
execution cycle, including baseline.
