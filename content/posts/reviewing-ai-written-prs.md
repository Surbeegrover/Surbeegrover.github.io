---
title: "Reviewing AI-Written Pull Requests: Ten Questions"
date: 2026-11-30
draft: false
summary: "AI-written code can look more finished than it is. These ten questions focus a reviewer on what actually goes wrong, and the copy-paste template at the end puts them in every pull request."
tags: ["code-review", "ai-engineering", "checklist"]
series: ["Governing AI-built software"]
series_weight: 3
ShowToc: true
TocOpen: false
cover:
  image: "images/ai-pr-review-cover.svg"
  alt: "Ten review checkboxes in two columns, with one flagged"
  relative: false
---

AI-written code often arrives looking finished. It's formatted, commented and confident, and that's the problem. The usual review reflex of skimming for style and obvious mistakes lets a lot through.

These ten questions are what I'd ask on any pull request where an AI wrote or heavily edited the code. They're short on purpose, so people will actually use them.

## The ten questions

**1. Can I say what this change is for in one sentence?**
If the description is generated, check that it matches the diff. A confident summary of the wrong change is common.

**2. Does the diff do only what was asked?**
Look for unrelated refactors, renamed things, reformatted files and deleted code. Extra changes are where surprises hide and where reviews get tired.

**3. Do the tests check behavior, or just repeat the code?**
A test that mirrors the implementation passes even when both are wrong. Ask what the test would catch if the logic were broken.

**4. Was any test deleted, skipped or loosened to make the build pass?**
Check the test diff by itself. A weakened assertion is a quiet way to get a green check.

**5. Does everything it uses actually exist?**
Look for functions, flags, configuration keys and packages that sound right but aren't real, or aren't in the version you use.

**6. Are new dependencies necessary, maintained and acceptable to us?**
Check lockfile changes. A new package for one small helper is worth a question.

**7. What happens on the unhappy path?**
Look at empty input, nulls, timeouts, retries and partial failures. Generated code tends to be strongest on the happy path.

**8. Does it touch anything security-sensitive?**
Authentication, secrets, input handling, logging of personal data, permissions. Give these extra time regardless of who wrote them.

**9. Does it fit how this codebase already does things?**
Look for a second version of a helper that already exists, a new pattern where an old one works, or naming that doesn't match.

**10. Have I run it, and could we maintain it in six months?**
Run the change at least once. Then ask whether the next person could understand and fix it without the tool that wrote it.

## Smells worth a second look

| Smell | Why it matters |
|---|---|
| Comments that describe what the code was supposed to do | The code and comment can disagree |
| Broad try/catch that swallows errors | Failures disappear instead of showing up |
| Changes in files unrelated to the task | Scope crept, and nobody asked for it |
| A large diff with a small description | The description may not cover everything |
| Tests that all pass on the first run | Check they can fail |
| Lockfile churn | A dependency changed that nobody discussed |

## Make it automatic: a pull request template

Put this in `.github/pull_request_template.md` so every pull request starts with the questions.

```markdown
## What and why
<!-- One sentence: what changed and what it's for -->

## AI involvement
- [ ] None
- [ ] AI-assisted (tool and model: ______ )
- [ ] Mostly AI-written, reviewed line by line

## Reviewer checks
- [ ] Diff matches the description and nothing extra
- [ ] Tests check behavior, and none were deleted, skipped or loosened
- [ ] Everything it uses exists in our versions
- [ ] New dependencies are justified
- [ ] Unhappy paths handled
- [ ] Security-sensitive areas given extra time
- [ ] Fits existing conventions and helpers
- [ ] I ran it
```

## One more thing

A checklist doesn't replace judgment, and it shouldn't turn review into a ritual. If a question never finds anything on your team, drop it. If a type of mistake keeps slipping through, add a question for it. The best version of this list is the one your team has shaped.
