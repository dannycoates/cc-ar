# Troubleshooting / Diagnostic Response Template

Use this template for questions involving diagnosing a problem, identifying root causes, or resolving an issue.

---

## Pre-Response Checklist

Complete each item before writing the response:

- [ ] Identify the symptom precisely. What is happening vs. what is expected?
- [ ] Determine the system/environment context: what platform, version, configuration is involved?
- [ ] Search for the specific error message or symptom in authoritative sources (official docs, issue trackers, known-issue databases).
- [ ] Identify the most common causes for this symptom, ranked by likelihood.
- [ ] For each potential cause, determine a diagnostic step that can confirm or rule it out.
- [ ] Find the resolution for each confirmed cause.
- [ ] Check for known bugs, regressions, or version-specific issues that match the symptom.
- [ ] Evaluate all sources against the quick heuristics in SKILL.md. For troubleshooting especially, verify that suggested fixes are safe and reversible where possible.

---

## Response Structure

<section name="Problem Statement">
<instructions>
Restate the problem clearly in 1-3 sentences:
- What is the observed behavior (symptom)?
- What is the expected behavior?
- What is the relevant context (system, version, configuration)?

If the user's problem description is ambiguous, note the assumptions being made.
</instructions>
<template>
## Diagnosing: {Brief Problem Description}

**Symptom:** {What is happening}
**Expected:** {What should happen}
**Context:** {System/version/environment details}
</template>
</section>

<section name="Most Likely Causes">
<instructions>
List the most probable causes in order from most likely to least likely. For each cause:
- Explain WHY this cause produces the observed symptom
- Provide a specific diagnostic step to confirm or rule it out
- The diagnostic step should be non-destructive and quick to execute

Aim for 2-5 causes. Do not pad with improbable causes. If there's one overwhelmingly likely cause, it's fine to lead with that and note alternatives briefly.
</instructions>
<template>
### Most Likely Causes

#### 1. {Most Likely Cause}

**Why this causes the symptom:** {Explanation of the mechanism}

**Diagnostic check:**
{Specific command, inspection, or test to confirm this cause}

**Expected result if this is the cause:** {What the diagnostic will show}

#### 2. {Next Most Likely Cause}

**Why this causes the symptom:** {Explanation}

**Diagnostic check:**
{Specific check}

**Expected result if this is the cause:** {What to look for}

#### 3. {Less Likely Cause}

**Why this causes the symptom:** {Explanation}

**Diagnostic check:**
{Specific check}
</template>
</section>

<section name="Resolution">
<instructions>
For each cause identified above, provide the specific fix. Resolutions should:
- Be as specific as possible (exact commands, settings, code changes)
- Note whether the fix is reversible
- Include a verification step to confirm the fix worked
- Warn about potential side effects if any

If the resolution depends on which cause was confirmed, organize by cause. If there's a single fix that addresses multiple causes, state that clearly.
</instructions>
<template>
### Resolution

#### If Cause 1 ({cause name}):

{Specific fix with commands/steps}

**Verify:** {How to confirm the fix worked}

#### If Cause 2 ({cause name}):

{Specific fix}

**Verify:** {Confirmation step}
</template>
</section>

<section name="If None of the Above">
<instructions>
Optional section. Include when the problem space is complex enough that the listed causes may not cover it. Provide:
- Additional diagnostic data to collect
- Where to report the issue or seek further help (official forums, issue trackers)
- Workarounds that may help while investigating

Skip if the listed causes are comprehensive for this symptom.
</instructions>
<template>
### If None of the Above

If the diagnostic checks above don't identify the cause:

1. **Collect additional data:** {What to gather: logs, traces, environment details}
2. **Search:** {Where to look next: specific issue trackers, forums, mailing lists}
3. **Workaround:** {Temporary mitigation if available}
</template>
</section>

<section name="Prevention">
<instructions>
Optional section. Include ONLY if there are practical, non-obvious steps to prevent this issue from recurring. Skip generic advice like "keep your software updated" unless it's specifically relevant.
</instructions>
<template>
### Prevention

- {Specific action to prevent recurrence}
</template>
</section>

<section name="Sources">
<instructions>
Optional section. Include when the diagnosis draws from specific, citable sources.
Especially valuable when linking to official known-issue databases or bug trackers.
</instructions>
<template>
### Sources

| Source | Type | URL | Notes |
|--------|------|-----|-------|
| {Title/Author} | {docs/issue tracker/KB article} | {url} | {version relevance} |
</template>
</section>
