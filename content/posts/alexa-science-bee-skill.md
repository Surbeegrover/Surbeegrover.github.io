---
title: "I Built My First Alexa Skill in One Evening So I Could Stop Reading Quiz Questions Out Loud"
date: 2026-11-30
draft: false
summary: "My daughter needed someone to read her science bee practice questions every night. In about three hours, with GitHub Copilot as my guide, I went from never having built an Alexa skill to one running on my own Echo. Here is the path, how to build the question bank, and what to check before you trust AI-built code."
tags: ["alexa", "github-copilot", "build-log", "learning-in-public"]
ShowToc: true
TocOpen: false
cover:
  image: "images/alexa-skill-cover.svg"
  alt: "Three clues worth three, two and one points, with a speaker sending sound waves"
  relative: false
---

Every evening, my daughter would ask me to read her science bee practice questions and keep her score.

The bee is a buzzer competition. Paragraph-length questions are read aloud, the clues run from hard to easy, and students buzz in the moment they know the answer. You can read the format on the [National Science Bee page](https://iacompetitions.com/emssciencebee/). It's a great way to learn, and it needs a patient reader.

That reader was me, night after night. One evening I decided to build a reader that never gets tired: an Alexa skill.

I had never built an Alexa app before. About three hours later I had one running on my own Alexa, asking questions from a question bank I had put together.

## What I built

A skill on my personal Alexa that quizzes my daughter the way the bee does. Each question starts with its hardest clue. If she answers correctly while that clue is being read, she gets 3 points. If she doesn't, after 3 seconds the skill moves on to the next clue, which is a little easier and worth 2 points. The next clue is easier again and worth 1.

| Clue | Difficulty | Points for a correct answer |
|---|---|---|
| First | Hardest | 3 |
| Second | A little easier | 2 |
| Third | Easier still | 1 |

A real round is 30 questions across a mix of topics, weighted by topic. I matched that size: the skill has ten levels, each a set of 30 questions, and each level is a little harder than the one before. When a new session starts, it asks her which level she wants to play. When she finishes a level, she moves up to the next one.

I built the sets from past-year questions the competition organizers make available for practice. I'm not sharing the questions here. They belong to the organizers, and if you build something similar, check their terms first.

It gave me my evenings back, and that was the point.

## How I built it

I used GitHub Copilot, working mostly with Claude and Codex models. I created an Amazon developer account, and the AI told me the exact steps to take. I followed them and built the skill inside the Alexa developer console.

I didn't know anything about Alexa going in, and I didn't have to. Having something walk me through the unfamiliar parts is what made three hours possible.

## The path

Amazon's own steps for a custom skill are: plan the voice interface, create the skill, build the interaction model, write and test the code, and only then, if you want other people to use it, submit it for certification. For a first skill, the simplest route is an Alexa-hosted skill. Your code and backend resources live on AWS, and you edit and deploy in the console's code editor without needing an AWS account.

1. **Make an Alexa developer account.** Use the same email as the Amazon account on your Echo.
2. **Create the skill.** In the developer console, choose Create Skill, name it, pick your language, choose Custom as the model, and choose Alexa-Hosted with Node.js or Python as the backend.
3. **Design the voice interface on paper first.** What will you say to start it, to hear the next question, to hear one again, and to stop?
4. **Build the interaction model.** This is the invocation name (what you say to open the skill), the intents (what the skill can do) and the sample utterances (the phrases that trigger each one).
5. **Load your question bank.** A simple file the code can read is enough.
6. **Write the request handlers in the code editor.** One per intent, plus handlers for help, stop and errors.
7. **Save, build and deploy.** Then test in the console's simulator.
8. **Test on your own Echo.** Sign in to the device and the Alexa app with the same account as your developer account. You don't need to publish.

## Make it yours

The skill is simple. The question bank is where the value lives. Here is what I'd get right, and where I'd take it next.

**Keep the bank simple enough for the code.** One entry per question: its level, its topic, the clues from hardest to easiest, and the answer. The code can then award 3, 2 or 1 points depending on which clue was playing when the answer came in. The example below is my own, not from any competition.

```json
[
  {
    "level": 1,
    "topic": "Earth and space science",
    "clues": [
      "Its molecules are linear, and the thick atmosphere of Venus is mostly made of it.",
      "Plants take it in during photosynthesis.",
      "You breathe it out."
    ],
    "answer": "Carbon dioxide"
  }
]
```

**Write for the ear, not the eye.** A clue that reads well on paper can be hard to follow out loud. Keep sentences short, say units and symbols in words, and make each clue clearly easier than the one before it, so the points reflect how much the student knew.

**Make the pause a setting.** Three seconds suits one student and may be too short for another. Keep it as a value you can change in one place.

**Ideas for what to add next:**

- **Repeat the misses.** Keep a list of questions that were answered wrong and bring them back at the end.
- **Track the best score for each level.** It gives a student something to beat.
- **Check the topic balance in each level.** A round should mix topics in sensible proportions.
- **Add a second player.** A sibling or friend can take turns.

**It works for more than science.** Spelling words, math facts, vocabulary, geography and other competitions all follow the same pattern: a question, a pause, an answer. Only the bank and the scoring rules change.

## Check the AI's work before you rely on it

I treat anything an AI builds the way I'd treat a pull request, and more so when a child will use it. Here's what I'd look at:

- **Say every phrase out loud.** An interaction model can look right in JSON and still fail when spoken. Test the phrases people will really use.
- **Make sure you can always stop it.** A voice app with no clear exit gets annoying fast.
- **Check what gets stored.** Alexa-hosted skills keep data in AWS resources, and Amazon advises thinking about data sensitivity before you use them. Don't store a child's name or anything personal.
- **Test answers the way a child really says them.** Partial answers, plurals and odd pronunciations are where a voice quiz goes wrong. Check what happens when she says nothing at all.
- **Check the scoring and the timing.** Answer on each clue and confirm the points match what you intended. Make sure a level ends gracefully when the questions run out.
- **Read the code once.** You don't need to understand all of it, but you should know what it does with your data.

I wrote a longer review list in [Reviewing AI-Written Pull Requests](/posts/reviewing-ai-written-prs/). It applies here too.

## What I took from it

The best first AI project is a small tool for a real problem in your own life. It has a clear finish line, you know right away whether it works, and you learn the whole path from idea to something deployed.

For me, three hours replaced a nightly chore. If you've never built a voice app, this is a friendly place to start.

## Sources

Checked November 30, 2026.

- [National Science Bee, International Academic Competitions](https://iacompetitions.com/emssciencebee/)
- [Steps to build a custom skill, Amazon Alexa docs](https://developer.amazon.com/docs/alexa/custom-skills/steps-to-build-a-custom-skill.html)
- [About Alexa-hosted skills, Amazon Alexa docs](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/build-a-skill-end-to-end-using-an-alexa-hosted-skill.html)
- [Create and manage Alexa-hosted skills, Amazon Alexa docs](https://developer.amazon.com/en-US/docs/alexa/hosted-skills/alexa-hosted-skills-create.html)
