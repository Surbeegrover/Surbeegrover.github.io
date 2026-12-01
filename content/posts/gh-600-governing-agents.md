---
title: "What the GH-600 Outline Says About Governing Agents"
date: 2026-11-30
draft: false
summary: "Most agent content is about getting agents to do things. The GH-600 outline spends a quarter to a third of its weight on checking and constraining them. Here is each domain turned into a practice and a question you can ask your own team."
tags: ["certifications", "agentic-ai", "governance", "ai-engineering"]
series: ["Governing AI-built software"]
series_weight: 1
ShowToc: true
TocOpen: false
cover:
  image: "images/gh-600-cover.svg"
  alt: "Six numbered domains in a grid, with evaluation and guardrails highlighted"
  relative: false
---

Most writing about AI agents is about getting them to do more. The GitHub Agentic AI Developer certification (GH-600) is organized differently, and you can see it in the skills outline alone.

I sat the exam, so I'm not going to describe any questions. That would break the candidate agreement, and it isn't what's useful anyway. The outline is public, and it says a lot about what GitHub thinks matters. This post turns each domain into a practice and one question you can ask your own team.

## The weight tells the story

The outline lists six domains, each with a weight range (not an exact figure):

| Domain | Weight |
|---|---|
| Prepare agent architecture and SDLC processes | 15 to 20% |
| Implement tool use and environment interaction | 20 to 25% |
| Manage memory, state and execution | 10 to 15% |
| Perform evaluation, error analysis and tuning | 15 to 20% |
| Orchestrate multi-agent coordination | 15 to 20% |
| Implement guardrails and accountability | 10 to 15% |

Add up the two domains about checking and constraining agents, evaluation and guardrails, and you get roughly a quarter to a third of the outline. Because the weights are ranges, treat that as approximate. Still, it's a big share for the part of agent work that demos tend to skip.

## The six domains as practices

### 1. Prepare architecture and SDLC processes

**The practice:** decide where agents fit in your delivery process before you add them. Which stages can an agent touch, what does it receive, what does it hand back, and who reviews it?

**Ask your team:** if an agent changed our code tomorrow, could we point to the step in our process where a person would look at it?

### 2. Tool use and environment interaction

**The practice:** give an agent the least access that lets it do the job. That means scoped tokens, a sandboxed environment, an explicit list of tools it may call, and no standing access to production.

**Ask your team:** what is the worst thing this agent could do with the access it has right now?

### 3. Memory, state and execution

**The practice:** know what an agent remembers between steps and between sessions, where that memory lives, and how to reset it. Stale or poisoned context is a quiet source of odd behavior.

**Ask your team:** if an agent behaves strangely, can we see what it was holding in context and clear it?

### 4. Evaluation, error analysis and tuning

**The practice:** keep a fixed set of tasks with known good outcomes, run it whenever the agent, prompt, model or tools change, and look at failures by category instead of one at a time.

**Ask your team:** if the agent got worse next week, what would tell us?

### 5. Multi-agent coordination

**The practice:** give each agent one clear role, define the handoff between them, and decide who breaks a tie. More agents means more places for errors to compound.

**Ask your team:** when two agents disagree, who or what decides?

### 6. Guardrails and accountability

**The practice:** put human approval at the points where a mistake is expensive, keep a record of what the agent did and who signed off, and name an owner for what an agent produces.

**Ask your team:** a month from now, can we show who approved this change and what the agent did?

## A self-check you can run in ten minutes

Score each question: yes, partly or no.

| Question | Yes / partly / no |
|---|---|
| Can we point to where a person reviews agent work? | |
| Is each agent's access limited to what its job needs? | |
| Can we see and reset what an agent remembers? | |
| Do we have a repeatable test that would catch a regression? | |
| Does every agent have a clear role and a clear tiebreaker? | |
| Can we show who approved agent-made changes, and when? | |

Mostly "no" in the last two rows is the most common and most expensive gap. It's also the cheapest to start fixing, with a short checklist and a record template.

## Should you take it?

If you're putting agents into real delivery workflows, the outline is a useful curriculum even before you sit the exam. If you only want something for your profile, read the outline and decide whether the preparation is worth your time. I scored it in [my certification comparison](/posts/certification-collector-or-builder/), with the reasons.

## Source

- [GH-600 study guide, Microsoft Learn](https://learn.microsoft.com/credentials/certifications/resources/study-guides/gh-600) (weights as listed there, checked November 20, 2026)
