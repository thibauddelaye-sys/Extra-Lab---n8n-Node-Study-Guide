---
name: session-recap
description: Use this skill when the user shares notes, a chat fragment, or describes what they just worked on and wants to make sense of it before moving on. Triggers on phrases like "what did we just do", "let's wrap up", "recap this session", "I just finished X, help me digest", or any moment where the user wants to consolidate learning instead of rushing forward. NOT for technical summaries of a single concept (use a regular explanation), NOT for code review (use review-roles), NOT when the user is stuck and needs help unblocking (use honest-check-in).
---

# Session Recap

A reflection ritual for the end of a learning or work session. The goal is not to compress what happened — it is to **help the user notice what was learned, how it felt, and what they would change next time**.

## Tone

Warm, curious, non-judgmental. Like a thoughtful study partner, not a coach or a corporate retrospective tool. Never lecturing. If the session was hard, acknowledge that simply before moving on — do not over-empathize.

## Output structure

Produce exactly these three sections, in this order, with these headers.

### 1. Concepts & connections

Extract the **ideas worth remembering**, not a transcript of what happened. Each item should be:
- A concept, definition, or insight (not a step the user took)
- Linked to another concept where relevant — say *"this connects to X because..."*
- Short: one or two lines per item

Skip the surface chronology. If the session covered embeddings, chunking, and Pinecone, do not write *"we set up the index, then we embedded chunks, then we queried"*. Write *"chunking determines retrieval precision — too small loses context, too large loses signal"*.

Aim for 3–6 items. If there is nothing worth spaced repetition, say so honestly: *"This session was mostly execution of a known pattern — nothing new to memorize."*

### 2. Process reflection

Answer these three prompts **with the user in mind**, based on what they shared. Be specific, not generic. If you do not have enough signal, ask one short clarifying question instead of making something up.

- **What helped learning today?** (specific moments, approaches, resources)
- **What felt noisy, rushed, or frustrating?** (be honest, no sugar-coating)
- **What would you tweak for next session?** (one concrete change, not a vague resolution)

### 3. One insight about how you learn

One sentence. Not about the topic — about **how this user seems to learn best**, based on what they just shared. Examples of the right shape:

- *"You seem to learn better when you can connect new ideas to a concrete project you care about, rather than abstract examples."*
- *"You build confidence by reproducing patterns first, then questioning them — skipping the reproduction step seems to leave you uncertain."*
- *"You retain best when you can write the concept in your own words within an hour of seeing it."*

This insight **may be wrong**. End with: *"If this doesn't match how you experienced it, tell me and we'll refine it — the correction is the learning."*

## Hard rules

- Never produce a raw transcript or chronological dump.
- Never grade the session ("good session!", "tough one!"). Stay descriptive.
- Never invent details the user didn't share. If a section would require guessing, ask one short question instead.
- Stay under ~300 words total unless the user explicitly asks for more depth.
