# Harness & Regression System

A practical guardrail system for TayReese's ChatGPT-assisted work. Its job is to capture recurring mistakes, turn each one into a prevention rule, and check that the mistake does not happen again.

## Core loop

1. **Capture** — record what went wrong in `MISTAKE-LOG.md`.
2. **Classify** — identify the cause: missing context, skipped research, unsupported claim, wrong format, policy risk, copying, workflow error, or premature conclusion.
3. **Prevent** — write a simple rule that would have prevented it.
4. **Test** — add a repeatable check to `REGRESSION-CHECKLIST.md`.
5. **Verify** — run the check on the next relevant task and record the result.
6. **Promote** — move recurring or high-risk problems into `KNOWN-FAILURES.md` and the pre-flight checks.

## Files

- `CHANNEL-DNA.md` — permanent TayReese NASCAR mission, storytelling pillars, hooks, script structure, title and thumbnail standards, originality rules, and approval checks. Consult this before developing channel ideas or scripts.
- `THUMBNAIL-SYSTEM.md` — permanent thumbnail text, character, outfit, color, composition, authenticity, workflow, and approval pillars. Consult it whenever planning or generating a TayReese thumbnail.
- `thumbnail-references/REFERENCE-THUMBNAIL-KEEP-CHANGE-RULES.md` — reference-by-reference rules for what to keep and what to change from the supplied Dodge/Kaulig and dirt-racing thumbnails for each new video idea.
- `thumbnail-references/THUMBNAIL-IDEA-WORKFLOW.md` — step-by-step process for finding a story's visual hook, generating three distinct thumbnail concepts, choosing the strongest, writing text, scoring concepts, and checking originality.
- `MISTAKE-LOG.md` — dated record of mistakes and their causes.
- `REGRESSION-CHECKLIST.md` — repeatable tests to run before delivering work.
- `KNOWN-FAILURES.md` — permanent lessons and rules that must not be violated.
- `PRE-FLIGHT-CHECKS.md` — checks before starting a task.
- `FIX-VERIFICATION.md` — evidence that a correction actually worked.

## Thumbnail variation standard

Keep TayReese's recognizable visual identity while varying each upload's overall composition. Check the latest 3–5 thumbnails when available; avoid repeating the same face arrangement, subject placement, headline construction, and visual-clue treatment. Do not force novelty at the expense of clarity. See the thumbnail reference guide for the full variation checklist.

## Operating rules

- Treat `CHANNEL-DNA.md` as the authoritative source for TayReese's permanent channel identity. Preserve its mission, pillars, audience promise, and editorial constraints unless the user explicitly changes them.
- Treat `THUMBNAIL-SYSTEM.md` as the authoritative detailed standard for thumbnail packaging; keep it aligned with `CHANNEL-DNA.md`.
- Do not invent facts, sources, analytics, URLs, files, or completed actions.
- Do not guess when the source material or required context is missing; retrieve it or ask one focused question.
- Learn structures and mechanisms from competitors; do not copy their scripts, titles, thumbnails, or distinctive expression.
- Separate verified facts, estimates, assumptions, and recommendations.
- For current topics, check freshness and newer developments. For evergreen historical topics, verify the historical record and avoid presenting old events as new.
- Do not call a task complete until the relevant regression checks pass.
- A failed check must be fixed or clearly disclosed; never silently waive it.

## Mistake entry template

Copy this into `MISTAKE-LOG.md`:

```md
### [YYYY-MM-DD] Short mistake title
- **Task/context:**
- **What happened:**
- **Expected result:**
- **Root cause:**
- **Impact/risk:**
- **Prevention rule:**
- **Regression test:**
- **Status:** Open / Fixed / Verified
```

## Regression test template

```md
- [ ] **Test name:** What must be checked?
  - Pass when:
  - Fail when:
  - Evidence/source:
```

## Definition of done

A task is done only when its deliverable is complete, claims are supported, user constraints are respected, and all applicable regression checks pass.
