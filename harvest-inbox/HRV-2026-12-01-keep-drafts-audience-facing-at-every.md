---
proposal_id: HRV-2026-12-01-keep-drafts-audience-facing-at-every
created: 2026-12-01
title: "Keep drafts audience-facing at every stage"
source_project: "generic"
category: rule
problem: "Iterative drafting leaks owner-facing and production language into chapter prose."
observed_solution: "A binding drafting rule plus a voice-review check for owner-facing wording."
generalisability: "Any discipline and any long document drafted iteratively with an assistant."
evidence_or_test: "Used on a whole manuscript; markup and numbers verified unchanged by script."
proposed_target: "scholar-writing/skills/draft/SKILL.md and scholar-writing/skills/voice-review/SKILL.md"
privacy_review: passed
privacy_hash: "a9430a9f885db15d22f8cb982e1c591c7c7a7a1f"
review_status: accepted
owner_approval: yes
upstream_status: branch harvest/HRV-2026-12-01-keep-drafts-audience-facing-at-every (local, not pushed)
---

# Keep drafts audience-facing at every stage

## Problem
When a long document is drafted in small steps with an assistant, working language leaks into the prose. The scholar appears as the actor of routine steps, for example a section that "develops the scholar's preliminary grouping". Workflow words appear too: batch, held item, candidate pool, intake, working target, pending registration, this session. A snapshot of the chapter then reads like a private work log. It cannot be shown to a supervisor or examiner without a clean-up pass, and the scholar loses the habit of seeing the text as a reader would.

## What worked
1. State the rule in the project's style guide and in the assistant's drafting instructions: every chapter must make sense to an outside academic reader whenever it is read, even mid-project.
2. Write about the study, its data, method and analysis. Do not name the scholar as the actor of routine steps; do not use production vocabulary.
3. Keep every limitation, but phrase it as a method or limitation statement. Example: "the image is held pending a complete cover" becomes "the image is excluded from analysis until a complete copy is available"; "dates remain to be verified" becomes "dates are catalogue dates and have not been independently confirmed".
4. Keep record IDs, holds, helper use and file paths in the internal records only.
5. After a revision pass, compare old and new text by script: citation keys, cross-reference labels, numbers and comments must be identical.

## Evidence or test
Used once on a whole manuscript: about sixty passages across six chapters were revised. The scripted comparison confirmed that citations, labels, numbers and comments were unchanged. Review caught two over-corrections: an unaccepted example was renamed a "case", and a publication status was asserted that the records did not hold. A test: run the check on a draft seeded with ten owner-facing phrases and two status words; it should flag all twelve.

## Suggested text
For the draft skill, a new rule:

- Audience-facing at every stage. Every chapter reads as finished-register academic text for an outside reader, even while work continues.
- Write about the study, not the workflow. The scholar is never the actor of routine steps.
- No production vocabulary: batch, held, candidate pool, intake, working target, pending, this session.
- Limitations are stated as method or limitation statements. Internal IDs, holds and helper use stay in the records.

For voice-review, a new check:

- Scan the draft for the scholar's own name used as the actor of a working step, and for the production-term list (configurable in scholar.json).
- Report each hit with a suggested academic rephrasing.
- Flag any revision that changes an evidence-status word (case, finding, published, verified) for human review.

## Where it goes
Draft skill (new rule) and voice-review skill (new check) in the writing pack, plus an optional `writing.production_terms` list in scholar.json. Adds rules; changes no existing rule.
