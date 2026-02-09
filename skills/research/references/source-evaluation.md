# Source Evaluation Rubric

Detailed criteria for evaluating source quality when quick heuristics from SKILL.md are insufficient. Use this reference when source credibility is ambiguous, when sources conflict, or when the stakes of accuracy are high.

## Source Quality Scoring

Rate each source on a 1-5 scale across these dimensions. A source must average 3+ to be usable as a primary reference. Sources scoring below 3 may be cited only as counterpoints or to illustrate a common misconception.

### 1. Authority (Who published this?)

| Score | Criteria |
|-------|----------|
| 5 | Peer-reviewed journal, government agency, official standards body |
| 4 | Established institution (.edu, recognized nonprofit), named expert with verifiable credentials |
| 3 | Reputable trade publication, well-known industry blog with editorial standards |
| 2 | Personal blog with some credentials, community wiki, forum post from recognized contributor |
| 1 | Anonymous author, content farm, no identifiable publisher |

### 2. Evidence Quality (How are claims supported?)

| Score | Criteria |
|-------|----------|
| 5 | Primary data, original research, reproducible methodology |
| 4 | Cites primary sources directly, includes data or references |
| 3 | References other secondary sources, logical argumentation |
| 2 | Anecdotal evidence, unsupported generalizations with some factual basis |
| 1 | No citations, purely opinion, unverifiable claims |

### 3. Currency (Is this current enough?)

| Score | Criteria |
|-------|----------|
| 5 | Published within the relevant timeframe; for fast-moving fields, within 1-2 years |
| 4 | Slightly dated but core content remains valid |
| 3 | Older but foundational (seminal papers, RFCs, standards) |
| 2 | Dated and partially superseded but still has useful content |
| 1 | Outdated, superseded, or describes deprecated practices as current |

Note: Currency weighting depends on domain. A 1965 physics paper may score 5 if foundational. A 2023 JavaScript framework guide may score 1 if the API has changed.

### 4. Objectivity (What's the motivation?)

| Score | Criteria |
|-------|----------|
| 5 | No commercial interest, academic or public service motivation |
| 4 | Slight commercial interest but transparent, content stands on merit |
| 3 | Clear commercial context but factual content is separable from promotion |
| 2 | Marketing-adjacent, content structured to drive sales/signups |
| 1 | Pure marketing, sponsored content disguised as editorial, affiliate-driven |

### 5. Presentation (How is information delivered?)

| Score | Criteria |
|-------|----------|
| 5 | Clean, structured, no ads or minimal unobtrusive ads |
| 4 | Minor ads, well-organized, easy to extract information |
| 3 | Moderate ad presence, content still accessible |
| 2 | Heavy ads, pop-ups, content interspersed with promotions |
| 1 | More ads than content, paywalls with no alternative, dark patterns |

## Ad Load as Credibility Proxy

Ad density correlates inversely with content quality for most web sources. This is not a universal rule but a useful heuristic:

- **No ads / minimal ads**: Academic sites, government resources, well-funded nonprofits, official documentation. Generally high credibility.
- **Moderate ads**: Established publications that need revenue. Evaluate content independently.
- **Heavy ads / pop-ups / interstitials**: Content likely optimized for ad impressions rather than accuracy. Use with significant skepticism. Cross-reference claims against cleaner sources.
- **Ad-to-content ratio > 1:1**: Avoid as a primary source entirely.

## Domain-Specific Source Preferences

These are starting heuristics, not exhaustive lists. Reason about the best sources for each specific query.

### Science & Medicine
- **Prefer**: PubMed/PMC, arXiv, Nature, Science, domain-specific journals, WHO/CDC/NIH, Cochrane Reviews
- **Acceptable**: Science journalism (Quanta, Ars Technica science section) when citing underlying papers
- **Avoid**: Health blogs, supplement marketing, "natural remedy" sites, news articles that don't link to the paper

### Software & Technology
- **Prefer**: Official documentation, RFCs, language specs, project repositories, NIST
- **Acceptable**: Stack Overflow (high-vote answers), reputable tech blogs (with author credentials), conference talks/papers
- **Avoid**: Tutorial farms (content mills generating SEO tutorials), outdated framework guides, "Top 10 libraries" listicles

### Law & Policy
- **Prefer**: Court opinions (via official repositories), legislative text, law review articles, government reports (GAO, CBO, CRS)
- **Acceptable**: Legal analysis from established law firms or law school clinics
- **Avoid**: Legal advice forums, political advocacy sites masquerading as neutral analysis

### History & Social Sciences
- **Prefer**: Academic monographs, peer-reviewed journals, university press publications, primary source archives
- **Acceptable**: Reputable encyclopedias (Britannica, Stanford Encyclopedia of Philosophy), established historians' works
- **Avoid**: Revisionist sites without scholarly backing, Wikipedia as a terminal source (follow its references instead)

### Statistics & Data
- **Prefer**: Original datasets (census, BLS, World Bank, OECD), peer-reviewed statistical analyses
- **Acceptable**: Data journalism that shows methodology (FiveThirtyEight, Our World in Data)
- **Avoid**: Infographics without source data, cherry-picked statistics in advocacy content

## Handling Conflicting Sources

When sources disagree:

1. **Check authority level.** A peer-reviewed meta-analysis outweighs a single study. An official spec outweighs a blog post interpreting it.
2. **Check recency.** More recent findings may supersede older ones, but not always. Look for explicit rebuttals or replication results.
3. **Check consensus.** If multiple independent, high-quality sources agree and one disagrees, note the outlier but weight the consensus.
4. **Acknowledge the conflict.** When genuinely contested, present both sides with their supporting evidence rather than arbitrarily choosing one.
5. **Note the stakes.** For health, safety, legal, or financial topics, err toward the more conservative/established position and flag uncertainty explicitly.

## Edge Cases

### Wikipedia
Useful as a starting point and for finding primary sources via its references. Never cite Wikipedia as the authoritative source. Instead, follow its citations to the underlying sources and cite those directly.

### Stack Overflow / Forums
High-vote answers with code examples can be authoritative for implementation details. Check the date (APIs change), look for accepted answers, and verify against official documentation. Low-vote or contested answers should be cross-referenced.

### AI-Generated Content
Increasingly prevalent online. Warning signs: generic phrasing, lack of specific details, no citations, suspiciously comprehensive coverage with no depth. Cross-reference claims against established sources. AI-generated content should never be a primary source.

### Preprints (arXiv, bioRxiv, medRxiv)
Valuable for cutting-edge research but not peer-reviewed. Note the preprint status when citing. For established results, prefer the published peer-reviewed version when available.

### Corporate Technical Blogs
Engineering blogs from companies (e.g., Netflix Tech Blog, Stripe Engineering) can be excellent primary sources for how those companies solve specific problems. Evaluate whether the content is genuine technical sharing or marketing.
