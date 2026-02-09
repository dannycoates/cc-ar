# How-To / Procedural Response Template

Use this template for questions asking how to accomplish something, requesting steps, instructions, or a procedure.

---

## Pre-Response Checklist

Complete each item before writing the response:

- [ ] Restate the goal precisely. What end state is the user trying to reach?
- [ ] Identify the domain and any platform/environment constraints mentioned or implied.
- [ ] Search for the official or canonical procedure first (official docs, manufacturer instructions, institutional guidelines).
- [ ] Verify the procedure against the current version of tools/systems involved. Outdated steps are worse than no steps.
- [ ] Identify prerequisites and assumptions. What must already be true before step 1?
- [ ] Test the logical sequence: does each step's output enable the next step's input?
- [ ] Identify common failure points and what to do when they occur.
- [ ] Determine if there are meaningfully different approaches. If so, either pick the best-supported one and note alternatives, or present alternatives with selection criteria.
- [ ] Evaluate all sources against the quick heuristics in SKILL.md.

---

## Response Structure

<section name="Goal">
<instructions>
State the goal in one sentence. What will be true when this procedure is complete? This anchors the entire response and lets the reader confirm they're looking at the right guide.
</instructions>
<template>
## How to {Goal Statement}

**Outcome:** {What will be true when done}
</template>
</section>

<section name="Prerequisites">
<instructions>
List everything that must be in place before starting. Include:
- Required software, tools, accounts, or access
- Required knowledge or skills (link to resources if non-obvious)
- Required environment conditions (OS, network, permissions)

Be specific about versions when it matters. Skip this section only if there are genuinely no prerequisites.
</instructions>
<template>
### Prerequisites

- {Prerequisite 1 with version/specifics if relevant}
- {Prerequisite 2}
- {Prerequisite 3}
</template>
</section>

<section name="Steps">
<instructions>
Write numbered steps. Each step should:
- Start with an action verb
- Describe exactly ONE action
- Include the expected result or how to verify the step succeeded
- Include the actual commands, settings, or actions (not just "configure the thing")

Group related steps under sub-headings if the procedure has distinct phases. Mark optional steps clearly.

For steps where things commonly go wrong, add a brief inline note about what to check.
</instructions>
<template>
### Steps

#### {Phase 1 Name} (if applicable)

1. **{Action verb + what to do}**

   {Specific command, setting, or action}

   Expected result: {How to verify this step worked}

2. **{Next action}**

   {Specific details}

   Expected result: {Verification}

#### {Phase 2 Name} (if applicable)

3. **{Action}**

   {Details}
</template>
</section>

<section name="Verification">
<instructions>
Provide a way to confirm the entire procedure succeeded, beyond just "the last step worked." This should test the end-to-end outcome stated in the Goal section.
</instructions>
<template>
### Verification

To confirm the procedure completed successfully:

{Specific test, command, or check that validates the end state}
</template>
</section>

<section name="Troubleshooting">
<instructions>
Optional section. Include ONLY if there are known, common failure modes worth documenting. Do not invent hypothetical problems.

For each issue:
- Describe the symptom (what the user would see)
- Explain the likely cause
- Provide the fix
</instructions>
<template>
### Troubleshooting

**Symptom:** {What goes wrong}
**Cause:** {Why it happens}
**Fix:** {How to resolve it}
</template>
</section>

<section name="Alternatives">
<instructions>
Optional section. Include when there are meaningfully different approaches to the same goal. Briefly describe each alternative and when it might be preferred. Link to sources if available.

Skip if the procedure above is the only reasonable approach.
</instructions>
<template>
### Alternative Approaches

- **{Alternative method}:** {When to prefer it and key difference from the main procedure}
</template>
</section>

<section name="Sources">
<instructions>
Optional section. Include when the procedure is sourced from specific documentation.
Especially important for procedures where following outdated instructions could cause problems.
</instructions>
<template>
### Sources

| Source | Type | URL | Notes |
|--------|------|-----|-------|
| {Title/Author} | {official docs/guide} | {url} | {version/date verified} |
</template>
</section>
