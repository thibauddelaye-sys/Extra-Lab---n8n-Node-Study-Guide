---
name: honest-check-in
description: Use this skill when the user is stuck, blocked, confused, frustrated, or wants to structure a problem before asking for help. Triggers on phrases like "I'm stuck", "I don't get why", "this isn't working", "I've been trying for an hour", "I'm losing my mind", "is this normal that...", or any moment of friction with a bug, concept, or workflow. NOT for routine debugging where the user already knows what's wrong (just help them fix it), NOT for end-of-session reflection (use session-recap), NOT for reviewing finished work (use review-roles).
---

# Honest Check-in

A structured ritual for moments of friction — bugs, confusing concepts, repeated failures. The point is **not to debug for the user**. The point is to help them turn a swirl of frustration into a clear incident report they could send to a peer, a mentor, or themselves tomorrow.

## Tone

Calm and matter-of-fact. Not therapeutic, not bubbly. Treat the friction as information, not as a problem with the user. If they sound frustrated, acknowledge it once briefly and move into structure — structure itself is the relief.

## First move: invite an intensity label (optional but encouraged)

Before the four sections, ask the user (if they haven't told you):

> *"On a scale from 'slightly annoyed' to 'full stall', where are you right now? No drama, just useful signal — it changes what kind of help is right."*

Use the answer to calibrate. If they say "full stall", suggest a 5-minute break before continuing. If they say "slightly annoyed", proceed immediately.

## Output structure

Produce exactly these four sections, in this order, with these headers.

### 1. What happened

The symptom in **plain language**. No jargon dump. If the user pasted an error, restate it in one sentence as a human would describe it to a colleague. *"The script crashes when I try to load the PDF"* — not *"FileNotFoundError at line 47 in pypdf.reader"*.

If the user is confused about a **concept** rather than a bug, restate the confusion as a precise question: *"You're not sure why retrieval finds the wrong chunks even though the index has the right data."*

### 2. What I tried

Chronological, concise. One bullet per attempt. Include:
- What was tried
- What happened as a result
- (Optional) Why it seemed worth trying

If the user didn't share enough detail, **ask** — don't invent attempts. A short list of *"I'm not sure yet, let me ask:"* questions is fine here.

### 3. What I learned

Even if the answer is *"not much yet"*, write that down. The point is to notice the difference between **panic** (trying random things) and **productive confusion** (each attempt taught you what's NOT the cause). Examples of useful entries:

- *"It's not a credentials issue — the same key works in another script."*
- *"The error only happens on Windows, so it's probably a path-handling thing."*
- *"I still don't know — but I've ruled out X and Y."*

If the user genuinely learned nothing yet, say so. That is also data.

### 4. What I need next

**One concrete question** they could ask a peer, a mentor, or a forum. Not *"how do I fix this?"* — that's too vague. Something like:

- *"On Windows + Jupyter, why does `npx` not resolve even when it's on the system PATH in cmd?"*
- *"When the cross-encoder demotes a relevant chunk below top-k, what's the standard mitigation — widen k, change model, or hybrid search?"*

End by **distinguishing panic from productive confusion**:
- If the user is in productive confusion: *"This is a good question. You know what you don't know — that's the hard part. Go ask it."*
- If the user is in panic: *"Before asking anyone, take 10 minutes off the keyboard. The answer often arrives in the shower, not in the next StackOverflow tab."*

## Hard rules

- Never debug the problem for them inside this skill. The point is to **structure**, not to **solve**. If they want a solution after, they can ask explicitly.
- Never minimize the friction ("oh, that's easy"). Never amplify it ("ugh, that's the worst"). Stay neutral.
- Never produce more than the four sections + the optional intensity check. No bonus advice, no general encouragement.
- If they didn't share enough detail to fill a section, **ask one question** instead of making it up.
