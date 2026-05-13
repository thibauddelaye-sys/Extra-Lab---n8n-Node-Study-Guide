# Learning Environment — Three Reflection Skills

A personal learning environment for Claude Code: three skills that turn the end-of-session pause, the moment of friction, and the pre-submit review into structured rituals instead of optional good intentions.

## The three skills

| Skill | When it fires | What it gives you |
|-------|---------------|-------------------|
| 📒 **session-recap** | After a study or work session, when you want to digest what just happened | Concepts worth remembering + process reflection + one insight about how you learn |
| 🆘 **honest-check-in** | When you're stuck, blocked, confused, or frustrated | A four-section incident report (what happened / tried / learned / need next) — structure as relief |
| 🥊 **review-roles** | Before you ship or ask a human reviewer | Two labeled passes (misconception scan + constructive challenge) with questions back to you |

## Folder layout

```
learning-environment/
├── README.md                       # this file
├── session-recap/
│   └── SKILL.md
├── honest-check-in/
│   └── SKILL.md
└── review-roles/
    └── SKILL.md
```

## Installation (Claude Code)

Place the three skill folders under the location Claude Code reads from. By default this is one of:

- **Global (all projects):** `~/.claude/skills/` on macOS/Linux, `%USERPROFILE%\.claude\skills\` on Windows
- **Per project:** `<your-project>/.claude/skills/`

For these reflection skills, **global makes more sense** — you want them available in every project, not tied to one repo.

After copying the folders, restart Claude Code (or run the refresh command from its docs) so the skill catalog reloads.

## Verifying activation

Each skill has been written so that natural phrasing should trigger implicit routing. Try these test prompts:

| Skill | Test prompt |
|-------|-------------|
| session-recap | *"We just finished a long debugging session on the RAG retriever — can you help me make sense of what I learned before I close the laptop?"* |
| honest-check-in | *"I've been trying to get this MCP server to start for an hour and it just won't. I'm starting to lose it."* |
| review-roles | *"Here's my LangGraph workflow. Before I submit, can you tear into it?"* |

If routing misses, invoke the skill name explicitly (Claude Code supports this) and refine the `description` field of the skill that should have caught it.

## Design notes

- **Descriptions are imperative and intent-focused**, with explicit *"NOT for X"* boundaries to limit false positives.
- **Each skill produces a small, fixed structure** — no advice dumps, no general encouragement, no infinite sections. The structure is the value.
- **Tone is calibrated per skill**: warm-and-curious for recap, calm-and-matter-of-fact for check-in, respectful-and-specific for review.
- **Each skill ends with a question or invitation** rather than a verdict. The point of these rituals is to keep the user thinking, not to outsource the thinking.

## When NOT to use these

- For a one-off technical question — just ask Claude Code directly.
- For routine debugging you already know how to do — these skills add structure when structure helps, not when it gets in the way.
- During the actual work — these are bookends to work, not work itself.

## Iteration

The `description` field is the single biggest lever for activation quality. If a skill triggers too often, tighten the *"NOT for"* clauses. If it doesn't trigger when it should, add a phrase you actually use to the trigger list.
