---
title: "Where agent context belongs: always-on, retrieved or enforced"
date: 2026-11-30
draft: false
summary: "The same fact can help an agent or get in its way, depending on where you put it. How I split project knowledge between standing guidance, retrieval and enforcement, and a short test for deciding."
tags: ["context-engineering", "agentic-ai", "sdlc", "knowledge-base"]
series: ["Context engineering"]
series_weight: 3
ShowToc: true
TocOpen: false
cover:
  image: "images/placement-cover.svg"
  alt: "Three placements, always-on, retrieved and enforced, feeding an agent"
  relative: false
---

Once you know what an agent is missing about your project, the next question is where each piece goes. Put a fact in the wrong place and one of three things happens. The agent never sees it, it crowds out something more important, or it goes stale.

I treat placement as a design decision, not an afterthought.

## Three places a fact can live

| Place | What belongs there | How it fails |
|---|---|---|
| Always-on | Short guidance that applies to nearly every task | It competes for attention on every run. A rule that applies to one task in ten still costs you on the other nine |
| Retrieved | Knowledge tied to a stage, a kind of work or one story | It only helps if the right thing is pulled at the right time |
| Enforced | Anything a tool can check | It covers only what you can check mechanically |

The mistake I'd watch for most is a critical fact sitting in the retrieved tier. If the agent has to decide to go and fetch it, sooner or later it won't. Critical facts belong in always-on or, better, in a check.

## How I split it

On my projects, the standing layer is policies for how we work at the SDLC level, plus some instructions. Guardrails sit next to them, and those are enforced, so they don't depend on the agent remembering anything.

Everything specific to the work is retrieved. For every story, the agent pulls:

- The parent feature and epic.
- The sibling and child items.
- Attachments and notes.
- Transcripts of the refinement meetings.

What else it pulls depends on the state of the story. Once a story is in testing, it also pulls the code pull requests. And it pulls domain skills and SDLC skills based on what the story needs, instead of loading them all up front.

I don't place each fact by hand. When I give the ingestion step a new source, it has built-in skills to work out what the source is, how to distill it, and where the result should go so it can be retrieved properly. Getting it to do that took many tries, retries and improvements.

Story context lives in a story folder while the work is in development and testing. The shared knowledge base changes only after the pull requests are approved and merged.

![A story folder holds the context for work in development and testing: the parent feature and epic, sibling and child items, attachments and notes, and refinement transcripts, plus code pull requests once the story is in testing. Only after the pull requests merge does the knowledge base change. Skills are pulled in by need.](/images/placement-story-lifecycle.svg)

The logic is simple. A knowledge base should describe what's real. A change that's still in review can be reworked or rejected, and anything an agent learns from it is wrong the moment that happens.

## The artifact: a placement test

When I'm unsure where a fact goes, I'd run it through these questions in order:

![A decision flow. If a tool can check it, enforce it. If it applies to nearly every task, make it always-on and keep it short. If it applies to a stage or kind of work, retrieve it by stage or skill. If it is specific to one story, keep it in the story folder. Otherwise, probably leave it out.](/images/placement-decision.svg)

The order matters. Enforcement comes first because a check is the only placement that doesn't depend on the agent's attention. Here are some examples of how it plays out. They're illustrations, not a list of my rules.

| Fact | Placement | Why |
|---|---|---|
| No credentials or secrets in committed code | Enforced | A secret scanner can block it in the pipeline, so it never depends on the agent remembering |
| How we name branches and write commit messages | Always-on | It applies to every task and takes two lines |
| The plain-language meaning of a business term | Retrieved with the domain skill | Only some stories need it |
| Acceptance criteria for this story | Story folder | It's specific to one piece of work |
| Why an earlier design was dropped | Retrieved from a decision record | It matters when someone proposes that design again |
| A summary of the directory layout | Leave it out | The agent can read it from the repository |

## What to check

Mine took many rounds to get right, and I'd expect anyone's to. These are the checks I'd run:

- Run a sample story and read exactly what was pulled. Compare it with what a good engineer would want on their desk.
- If the agent misses the same fact twice, move it up a tier: from retrieved to always-on, or from always-on to a check.
- Keep the always-on set small. If it keeps growing, something in it belongs in retrieval.
- Check that each stage gets what it needs and nothing it doesn't. A testing stage without the pull requests is blind, and a build stage with every meeting transcript from the last year is just noisy.

## The takeaway

Start by enforcing whatever a tool can check. Keep the always-on layer short. Let everything else be pulled by story, by stage and by skill, and keep unmerged work out of the shared knowledge base until it's real.

Running this across several projects raises the next question: who owns each layer, and what happens when two of them disagree. That's what I'll write about next.
