---
title: "What to Record When AI Changes Your Code: A Minimal Audit Trail"
date: 2026-11-30
draft: false
summary: "Months from now someone will ask who approved a change and what the AI did. Most teams can't answer. Here is a seven-field record that takes two minutes per change, plus a template to copy."
tags: ["governance", "audit", "ai-engineering", "checklist"]
series: ["Governing AI-built software"]
series_weight: 2
ShowToc: true
TocOpen: false
cover:
  image: "images/audit-trail-cover.svg"
  alt: "A record card with seven checked fields, the last one highlighted for exceptions"
  relative: false
---

Imagine this question arrives six months after a change shipped: *who approved this, and what did the AI actually do?*

On most teams the honest answer is "we'd have to dig." The pull request exists, but it doesn't say whether an AI wrote the change, which tool and model it was, what the person asked for, or what was checked.

You don't need a heavy process to fix that. You need a short record that people will fill in, because it takes two minutes.

## The seven fields

| Field | What to write | Why it matters |
|---|---|---|
| **Change** | Link to the pull request or commit | Ties the record to the code |
| **Intent** | The request, ticket or spec it came from | Shows what the change was meant to do |
| **Tool and model** | Name and version or date | Behavior differs between versions, and you may need to find every change made with one |
| **AI involvement** | None, assisted, or mostly AI-written | Tells a future reader how much weight the review carried |
| **Human approver** | Name and date | Accountability has a person attached |
| **Checks run** | Link to tests, evals or scans, and their result | Shows what evidence supported approval |
| **Exceptions** | Anything waived or overridden, and why | The most important line when something goes wrong |

## Where to keep it

Keep it where the work already happens, so nobody has to open another tool.

- **In the pull request description,** using a template (below). It's searchable, tied to the code, and reviewed with the change.
- **Optionally in the commit message,** as a short trailer, so the information survives if the pull request is moved or archived. For example:

```
Assisted-by: <tool> <model/version>
Approved-by: <name>
```

These trailer names are a suggestion, not a standard. Pick names your team will remember and use them consistently.

## What not to record

- **Prompts that contain secrets, customer data or personal data.** Link to the intent instead of pasting the conversation.
- **Full transcripts by default.** They're large, rarely read, and often more sensitive than the code.
- **Anything you wouldn't want an auditor, or a new teammate, to read.** Write for that reader.

## A template you can copy

Add this to your pull request template.

```markdown
## AI record
- **Intent:** <link to ticket or spec>
- **Tool and model:** <name, version or date>
- **AI involvement:** none / assisted / mostly AI-written
- **Checks run:** <link and result: tests, evals, scans>
- **Human approver:** <name, date>
- **Exceptions:** <anything waived, and why, or "none">
```

## Start in fifteen minutes

1. Add the template to your repository's pull request template.
2. Agree on one rule: any change where AI wrote or heavily edited code fills in the record.
3. At your next retrospective, look at three records and ask whether you could answer the six-month question from them.

If you can't, add a field. If a field is always blank or always the same, remove it. The record should stay short enough that people keep filling it in.

## Where this fits

This is the "accountability" half of the guardrails domain in the GitHub Agentic AI Developer outline, which I covered in [what the GH-600 outline says about governing agents](/posts/gh-600-governing-agents/). It's the cheapest of the six practices to start with, and the one that matters most when something goes wrong.
