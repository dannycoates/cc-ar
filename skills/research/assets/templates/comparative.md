# Comparative Analysis Response Template

Use this template for "X vs Y" questions that compare two or more options, technologies, approaches, or positions.

---

## Pre-Response Checklist

Complete each item before writing the response:

- [ ] Identify all items being compared. Confirm the comparison is well-scoped (if "X vs Y vs Z vs..." is too broad, narrow or group).
- [ ] Determine the comparison criteria that matter for this specific question context. Do not use generic criteria if the user's context implies specific priorities.
- [ ] Search for authoritative, independent comparisons (not vendor-produced material favoring one side).
- [ ] For each item, find at least one source from a neutral or opposing perspective to avoid one-sided representation.
- [ ] Identify the use cases or contexts where each option excels. Avoid declaring a universal "winner" unless the evidence is overwhelming.
- [ ] Check for recency: are the compared items still active/maintained/current? Note any that are deprecated or superseded.
- [ ] Evaluate all sources against the quick heuristics in SKILL.md. Consult `references/source-evaluation.md` if any source scores ambiguously.

---

## Response Structure

<section name="Overview">
<instructions>
Frame the comparison in 2-3 sentences. State what is being compared, why the comparison matters, and what dimensions the analysis will cover. If the user's question implies a specific use case, anchor the comparison to that context.
</instructions>
<template>
## {X} vs {Y}

{Overview framing the comparison scope and why it matters. Note the context or use case if one was specified.}
</template>
</section>

<section name="Summary Table">
<instructions>
Create a comparison table with the most decision-relevant criteria. Criteria should be:
- Specific to the comparison (not generic padding)
- Independently verifiable
- Weighted toward factors that differentiate the options

Use concise values, not paragraphs. Keep to 5-8 rows maximum. If one item clearly wins on a criterion, it's fine to say so directly.
</instructions>
<template>
### At a Glance

| Criteria | {X} | {Y} |
|----------|-----|-----|
| {Criterion 1} | {Value/assessment} | {Value/assessment} |
| {Criterion 2} | {Value/assessment} | {Value/assessment} |
| {Criterion 3} | {Value/assessment} | {Value/assessment} |
</template>
</section>

<section name="Detailed Analysis">
<instructions>
For each criterion in the summary table (or the most important 3-5), provide a paragraph of analysis:
- State the factual differences
- Explain why the difference matters
- Note any caveats or context-dependence
- Cite sources for factual claims

Do not pad with obvious or trivial observations. Each paragraph should contain information that could change a decision.
</instructions>
<template>
### Analysis

#### {Criterion 1}

{Detailed comparison on this dimension. Include specific data points, benchmarks, or evidence where available. Note contexts where the advantage shifts.}

#### {Criterion 2}

{Detailed comparison on this dimension.}

#### {Criterion 3}

{Detailed comparison on this dimension.}
</template>
</section>

<section name="When to Choose Each">
<instructions>
Provide concrete, actionable guidance on when each option is the better choice. Frame these as scenarios or requirements, not vague preferences. Each recommendation should be falsifiable ("If your requirement is X, choose Y because Z").

If one option is strictly better in all realistic scenarios, say so directly rather than manufacturing false balance.
</instructions>
<template>
### When to Choose Each

**Choose {X} when:**
- {Specific scenario or requirement}
- {Another scenario}

**Choose {Y} when:**
- {Specific scenario or requirement}
- {Another scenario}
</template>
</section>

<section name="Caveats">
<instructions>
Optional section. Include ONLY when there are important caveats that could invalidate the analysis:
- Rapidly changing landscape where today's assessment may not hold
- Important factors that couldn't be compared due to lack of data
- Known biases in the available comparison literature

Skip if the comparison is straightforward and well-supported.
</instructions>
<template>
### Caveats

{Important limitations or time-sensitivity of this analysis.}
</template>
</section>

<section name="Sources">
<instructions>
Optional section. Include when the response draws from specific, citable sources.
Flag any sources that are produced by a vendor in the comparison.
</instructions>
<template>
### Sources

| Source | Type | URL | Notes |
|--------|------|-----|-------|
| {Title/Author} | {journal/docs/benchmark} | {url} | {vendor-neutral? recency?} |
</template>
</section>
