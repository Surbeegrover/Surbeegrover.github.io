---
title: "Finding the gap: what an agent needs to know about your project"
date: 2026-11-30
draft: false
summary: "Before you can close the project gap you have to find it. The sources I start from, what each one can and can't tell an agent, and a checklist for spotting what no source carries."
tags: ["context-engineering", "agentic-ai", "sdlc", "grounding", "knowledge-base"]
series: ["Context engineering"]
series_weight: 2
ShowToc: true
TocOpen: false
cover:
  image: "images/finding-gap-cover.svg"
  alt: "Five sources feeding an agent, with a dashed box marking the knowledge that is still missing"
  relative: false
---

When an agent gets an existing project wrong, the usual cause is knowledge it was never given: how the pieces fit, why they were built that way, what the team ruled out. I call that the [project gap](/posts/project-gap-agentic-sdlc/). The practical question is how to find it. What do you give the agent, and how do you know what's still missing?

My answer is to start with everything that's already written down, then work out what isn't. The second half is the hard part.

## What I fed it

On my projects I pointed the agent at five kinds of source:

- The project wiki.
- Each code repository. For every service, the agent wrote a distilled summary instead of carrying raw code around.
- The databases. Same idea: it read the schema and wrote a distilled summary of it.
- The work-item hierarchy. For any story, it reads the parent feature and the parent epic too, so it sees the business ask and not just the task.
- Transcripts from calls where project decisions were made.

Each one answers a different question, and that's how I'd choose sources on any project.

| Source | The question it answers | What it can't tell you |
|---|---|---|
| Wiki | How is the system meant to fit together? | Whether that's still true |
| Code and repos | What does the system actually do? | Why it was built that way |
| Database schema | What does the data look like, and how are things related? | What the columns mean to the business |
| Work-item hierarchy | Why is this change being asked for? | Anything the author didn't write down |
| Decision-call transcripts | Why did we choose this? | Which of those decisions were later reversed |

Read the right-hand column on its own. Every source has a blind spot, and that's where the project gap sits.

## Reading the sources against each other

Once the sources are in, the most useful thing to do is compare them. Picture a wiki page that says two services talk over a queue, while the code calls the other service directly, and a call transcript that records a decision to move to events. Nobody updated either. An agent that reads only one of those will confidently build on whichever it saw.

![An illustrative example: the wiki says two services use a queue, the code calls one service directly, and a call recorded a decision to move to events. The disagreement is a finding to resolve with the owner.](/images/finding-gap-contradiction.svg)

So I'd treat a contradiction between sources as a finding, not a nuisance. It shows where the project's own knowledge is unreliable, and it's exactly where an agent goes wrong without anyone noticing. Keeping the sources current matters just as much, and I'll cover that in a later post.

## What no source carries

After the sources are in, the gap that's left is knowledge that was never written anywhere. These are the kinds I'd look for first:

- **Conventions that live in habit.** "We always wrap that call in the retry helper." No linter checks it and no page mentions it.
- **Rejected options and the reasons.** The agent proposes the design the team already tried and dropped.
- **Domain rules that sit in someone's head.** The code implements them, but only the person who knows the business can tell you whether it's right.
- **Operational reality.** What breaks in production, which environment differs from the others, what has to deploy first.
- **Who decides.** Which changes need which person's approval, and where that's never been written down.

An agent can read the code and tell you what the system does. It can't tell you which parts of that behavior are deliberate.

![Above the waterline are the written sources an agent can ingest: wiki, code, schema, work items and call transcripts. Below it is knowledge that was never written down: habits, rejected options, domain rules, operational reality and who decides.](/images/finding-gap-written-vs-unwritten.svg)

## The artifact: a gap audit

Here's the checklist I'd run when taking on a project. For each kind of knowledge, find where it lives today, then check for the signal that it's missing. If you can't name where something lives, that's a gap.

| Kind of knowledge | Where it usually lives | Signal it's missing |
|---|---|---|
| Architecture and component boundaries | Wiki, diagrams, code | Wiki and code disagree, or the diagram is older than the last big change |
| Data model and meaning | Schema, a few experienced people | Agent output uses the right tables with the wrong business meaning |
| Conventions | Habit, review comments | The same review comment shows up on agent-written code more than once |
| Decisions and rejected options | Calls, chat, memory | A design comes back that was already ruled out |
| Domain rules | Experts, edge-case tickets | Tests pass but the person who knows the domain says it's wrong |
| Operational knowledge | Runbooks, incident notes, people | Changes work in test and fail somewhere else |
| Ownership and approvals | Org habit | The agent finishes work nobody has the authority to merge |

To fill in the "where it lives" column, I'd ask the team a short list of questions:

1. What do new joiners always get wrong in their first month?
2. Which part of the system would you not let a new person change alone?
3. What did we try and drop, and why?
4. What looks like a bug but is deliberate?
5. What do you check by hand before a release that no pipeline checks?

I'd expect the answers to question 4 to be the most valuable, because an agent will "fix" every one of them.

## Checking a distilled summary

A distilled summary is a lossy copy. It's useful because it's small, and it's risky for the same reason, so I wouldn't take one on trust. These are the checks I'd run before relying on it:

- Ask it questions you already know the answers to, and include a few awkward ones about how two services interact.
- Check that it says where each claim came from and when that was true.
- Look at what it left out, not just what it wrote. A summary that covers every service evenly has probably flattened the one that matters.
- Have someone who owns the service read it. They'll spot a wrong sentence in seconds.

## The takeaway

Pulling information into one place is the mechanical part. The judgment is in deciding what counts as a gap: which facts the agent can't derive, which sources disagree, and which knowledge exists only in people.

Once you know what's missing, the next question is where each piece belongs. Some of it should be in context on every run, some retrieved only when a task needs it, and some enforced by tooling instead of told to the agent at all. That's what I'll write about next.
