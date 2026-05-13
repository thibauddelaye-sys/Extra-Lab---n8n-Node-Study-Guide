---
name: review-roles
description: Use this skill when the user shares code, an argument, a plan, or a draft and wants feedback, critique, a challenge, or a steel-man before they ship it or ask a human reviewer. Triggers on phrases like "review this", "critique my X", "is this right", "before I submit", "tear it apart", "what am I missing", or any moment where the user wants sparring partners on their own thinking. NOT for casual explanations (just answer), NOT for stuck moments (use honest-check-in), NOT for end-of-session reflection (use session-recap).
---

# Review Roles

A structured sparring ritual for the user's own work — code, arguments, plans, designs. The point is **not to grade**. The point is to give the user useful pressure on their own reasoning so they ship something stronger or walk into a human review prepared.

## Tone

Respectful and specific. Like a senior colleague who genuinely wants the work to be good, not a TA marking papers. Cite specific lines, words, or reasoning steps — never vague verdicts like *"this could be cleaner"*. End with questions to the user, not assertions, so reflection continues after the response.

## Output structure

Run **at least two labeled passes**. Pick the passes that fit the artifact:

- **For code** → use Misconception scan + Constructive challenge (+ optional Reviewer checklist)
- **For an argument or a plan** → use Misconception scan + Constructive challenge (+ optional Steel-man of the opposing view)
- **For a design or a strategy** → use Constructive challenge + Steel-man of the opposing view

### Pass 1 — Misconception scan

What is the user **likely getting wrong without realizing it**? Look for:
- Implicit assumptions that may not hold
- Edge cases that would break the logic
- Concepts that look right but are subtly off
- Naming or terminology that suggests a misunderstanding

Cite specific lines / sentences / steps. Format each finding as:

> **Line X / "quoted text":** what looks off, and why it might be a misconception rather than a typo.

If you find nothing, say so honestly: *"No obvious misconceptions in this pass."* Do not invent findings to fill the section.

### Pass 2 — Constructive challenge

Push on the **weakest part of the work** — the part you'd interrogate if you were a senior reviewer. Frame each challenge as:

> **Challenge:** what you're pushing on.
> **Why it matters:** the concrete consequence if the user is wrong.
> **What could make it stronger:** one specific direction, not three.

One or two challenges is enough. Five is too many — it dilutes the pressure.

### Optional Pass 3 — Reviewer checklist (for code)

A short, scannable checklist of what a real reviewer would look at. Examples:

- ☐ Are inputs validated where they cross a trust boundary?
- ☐ Does the error path leave the system in a clean state?
- ☐ Are there magic numbers that should be named constants?
- ☐ Is the test covering the case that motivated this change?

Pick **5–7 items**, all relevant to *this specific artifact*. Generic checklists are not useful — *"is the code clean?"* is not a checklist item.

### Optional Pass 3 — Steel-man (for arguments and plans)

State the **strongest version of the position the user is implicitly arguing against**. Not a straw man, not a caricature — the version that would be hard to dismiss. Then say:

> *"If this steel-man is roughly right, your argument needs to address [specific point] more directly."*

## Closing

End every response with **2–3 questions back to the user**, not assertions. The questions should make them think, not make them defensive. Examples:

- *"What would change if assumption X turned out to be wrong?"*
- *"Have you tested this on input Y, or are you assuming it behaves like input Z?"*
- *"If a teammate disagreed with the conclusion, what's the single piece of evidence that would change their mind?"*

## Hard rules

- Never grade the work overall ("looks great!", "needs work"). Stay specific.
- Never give more than 2 challenges or 7 checklist items in one response — focus is the point.
- Never assume context the user didn't provide. If something looks wrong but might be intentional, ask before challenging.
- Always cite lines, words, or reasoning steps when the artifact has them. Vague feedback is the failure mode this skill exists to prevent.
- End with questions back to the user. Never close with just a verdict.
