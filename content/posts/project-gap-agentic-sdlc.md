---
title: "The project gap in agentic SDLCs"
date: 2026-11-30
draft: false
summary: "Agents fail on existing projects because of what they were never given, not what they can't do. Where that knowledge has to live, and why it's a portfolio problem and not a prompt problem."
tags: ["context-engineering", "agentic-ai", "sdlc", "grounding"]
series: ["Context engineering"]
series_weight: 1
ShowToc: true
TocOpen: false
cover:
  image: "images/project-gap-cover.svg"
  alt: "Four channels of knowledge feeding an agent, with a dashed box marking the missing project knowledge"
  relative: false
---

When an agent fails on an existing codebase, the post-mortem usually blames the model or the prompt. After designing agentic SDLCs across several projects, I think the cause is usually somewhere else. The knowledge the work depended on was never in a place the agent could reach.

I call that the project gap. This post defines it, shows where it comes from, and explains why I treat it as an architecture problem. The next posts go through how to close it.

## Four channels, one blind spot

Knowledge reaches an agent through four channels. Each one has a different failure mode.

![Four channels feed an agent: model weights, always-on context, retrieved context and enforcement by tooling. The project gap is the knowledge none of them carry.](/images/project-gap-four-channels.svg)

| Channel | What it carries | Where it breaks |
|---|---|---|
| Model weights | Broad public knowledge up to a training cutoff | Frozen. No private code, no recent library versions, none of your decisions |
| Always-on context | Instructions and facts loaded on every run | Competes for a finite attention budget. Every line is a constraint on every task |
| Retrieved context | Specs, docs and code pulled in when a task needs them | Depends on the agent knowing to look, and on retrieval returning the right thing |
| Enforced by tooling | Lint rules, types, tests, CI gates, permissions | Deterministic, but it only covers what you can check mechanically |

The conversation about AI-assisted engineering tends to stop at the second channel: write a good instruction file. That's one lever out of four, and it's the one with the most side effects.

The project gap is the set of facts your work depends on that none of these channels currently carry. A model upgrade only touches the first channel. It makes the model's guesses better. It doesn't turn guesses into knowledge.

## What the gap looks like when it fails

These are the patterns I design controls for. They're failure modes I expect, not measured rates.

| Symptom | Root cause | Control |
|---|---|---|
| Code fits the language but not the codebase: wrong helper, drifting patterns | Conventions exist as team habit only | Encode them in lint and architecture tests. Keep a short always-on note for the rest |
| Invented or outdated API calls | The library is private or newer than the cutoff, and its interface isn't within reach | Pin versions. Make the interface retrievable. Gate on compile and type checks |
| Correct code, wrong business behavior | The domain rule was never written down | Executable examples and acceptance tests owned by someone who knows the domain |
| Rejected designs come back | Decisions were made but the reasons weren't recorded | Decision records the agent can retrieve |
| The reviewer agent agrees with the builder agent | Shared context means shared blind spots | Give the reviewer independent inputs, and don't rely on model judgment alone |
| Critical facts never get used | They sat in optional context the agent had to decide to fetch | Move critical facts to always-on or enforce them. Don't depend on the agent choosing to look |
| Contradictory behavior between runs | Guidance written by different people with no precedence | Explicit layers, owners and precedence rules |

Most of these fail quietly. A weak model produces code that's obviously wrong. A strong model produces code that looks right, which is why the gap is expensive. The cost shows up in review, in test, or after deploy.

## Why more context isn't the fix

The instinct is to load everything on every run. I design against that, for three reasons.

Attention is finite. As context grows, the model gets worse at using any single piece of it, so important facts get diluted. Agents also follow what they're given, literally. A rule that applies to one task in ten still costs you on the other nine. And a lot of what teams write down is already in the repository. A directory listing or a README summary adds tokens and no knowledge.

So the target is the smallest set of high-signal facts: things the agent can't derive by reading the code, delivered through the channel that fits how the fact gets used.

![For each SDLC stage from plan to deploy: what the agent needs that it cannot derive from the code, and which channel should deliver it.](/images/project-gap-context-by-stage.svg)

## It's a portfolio problem

Across several projects, the same facts don't repeat. Some are shared, and some are specific to one system. Treating them as one pile of prompts is how teams end up with copies that drift apart.

I think about three layers:

- **Practice level:** engineering standards, security rules, review and testing expectations. Shared, slow-changing, owned centrally.
- **Project level:** architecture, domain model, conventions, decisions. Specific, changes with the system, owned by the project team.
- **Task level:** the spec, acceptance criteria and the files that matter. Short-lived, produced per piece of work.

![Three layers of context from practice to project to task, each with an owner and a rate of change. The more specific layer wins on conflict.](/images/project-gap-three-layers.svg)

Each layer needs an owner, a change process and a precedence rule for conflicts. Context behaves like documentation: it drifts. Stale context is worse than none, because the agent trusts it. That means context is a versioned artifact with a lifecycle, and it needs a way to be tested. The simplest test I know is a small set of representative tasks per project that you re-run whenever the model or the context changes, so you can see whether quality moved.

## Where this series goes

This is the plan, and I may reorder it as I write.

1. **Finding the gap.** How to pull tacit project knowledge out of heads and into a form an agent can use.
2. **Placement.** What belongs in always-on context, what should be retrieved, what should be enforced, and how retrieval design changes the answer.
3. **Layers and ownership.** Running context across multiple projects without it drifting.
4. **Verification.** Evals and gates that show whether context is working.
5. **In practice.** How I run this in my own projects.

I've been building an SDLC with context engineering built into it, and the later posts come from that work.
