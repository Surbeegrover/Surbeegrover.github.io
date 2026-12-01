# Claude Code custom skills — setup guide

Claude Code can load custom skills stored in `~/.claude/skills/<skill-name>/SKILL.md` (personal) or `.claude/skills/<skill-name>/SKILL.md` (project).

Example: `~/.claude/skills/challenge/SKILL.md`

```markdown
---
name: challenge
description: Stress-test a proposal by finding weaknesses and hidden assumptions.
---

Challenge my approach. Find three weaknesses, hidden assumptions and realistic ways it could fail. Be constructive, not agreeable.
```

Restart/reload as required by your Claude Code version, then invoke `/challenge`. Repeat for other labels using their full instructions from the universal library.

These are **custom** skills, not native commands; installing the Markdown reference library by itself does not create them. See https://code.claude.com/docs/en/skills.
