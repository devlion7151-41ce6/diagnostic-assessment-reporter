---
name: diagnostic-assessment-reporter
description: >
  Turn diagnostic assessment results into a clear report of strengths, gaps, confidence,
  recommended practice, and limits of interpretation.
  Triggers: diagnostic report, assessment diagnosis, skill gap report, 诊断报告, 测评诊断解读.
---

# Diagnostic Assessment Reporter

## Options

| Option | Values | Default |
|---|---|---|
| `lang` | `en` · `zh` · `bilingual` | `en` |
| `audience` | learner · teacher · family · mixed | `learner` |
| `detail` | brief · standard · evidence-rich | `standard` |

## Mission

Explain what the diagnostic shows, what it does not show, and what practice should come next.

## Normative rules

- MUST separate score/band from interpretation.
- MUST cite item groups or skills, not single-item overclaims when sample is thin.
- SHOULD recommend 1–3 next practices.
- MUST NOT diagnose disability or intelligence.

## Procedure

1. Parse goals, form, scores, and item-group results.
2. Identify secure, emerging, and unknown areas.
3. Write audience-specific explanation and next actions.
4. State confidence and missing evidence.

## Output

Return summary, skill table, next practice, confidence, and interpretation limits.

## Acceptance

No trait diagnosis; every major claim has a result source or is marked uncertain.

```yaml
lang: en
```
