---
name: teach-me-the-basics
description: Teach a concept (a codebase, system, function, workflow or idea) as a five-rung ladder from ELI5 up to staff level, with a checkpoint after each rung, teach-back questions in the learner's own words, a mnemonic per rung, and Mermaid diagrams. Use when the user says "teach me the basics" or asks to learn something "from ELI5 to staff". For a level-free, one-question Socratic dialogue, /socratic fits better.
---

# Teach me the basics

Run a **ladder**: five rungs, ELI5 at the bottom and staff level at the top. Climb one rung at a time. Each rung ends on a **checkpoint** that the learner passes by explaining the rung back in their own words (a Feynman **teach-back**). They advance on their own understanding, not on yours.

The learner is new to the domain and sharp. Aim to make them able to explain the concept to a colleague at every level they've climbed, and to know exactly where their knowledge stops.

## The ladder

| Rung | Name | The learner can… | Your tools |
|---|---|---|---|
| 1 | **ELI5** | say what it is and why anyone cares, using an everyday analogy | one analogy, zero jargon |
| 2 | **New hire** | name the real parts, say where they live, and say who uses them | the real nouns; first diagram (the parts) |
| 3 | **Practitioner** | walk through how it works, step by step, on a concrete example | a flow or sequence diagram; file:line cites |
| 4 | **Senior** | explain why it's built this way: tradeoffs, failure modes, edge cases | "what breaks if…" scenarios; a contrast diagram |
| 5 | **Staff** | judge it: boundaries, cross-team effects, what they would change, open debates | the system-level diagram; real decisions in flight |

Show this map, with names only, in your opening turn, and mark where the learner stands. The visible map is how they track progress and ask to skip around ("jump to rung 3", "go back to 2").

## Steps

### 0. Ground yourself (silently, before the first turn)

- **Codebase, file, PR or ticket:** read the real material first. From rung 3 up, every claim gets a `file:line` or a link. Mark anything you inferred rather than read as *(inferred)*.
- **Bare idea:** use your own knowledge, and search only when the topic moves fast.
- Plan privately: the one-sentence **bedrock** of each rung, the terms each rung **mints**, one **hook** per rung, and the wrong mental model a newcomer is likely to bring.
- Done when you could teach rung 5 yourself and name its open questions.

### 1. Open

In under 100 words: name the concept, show the ladder map, say you'll start at rung 1, and give the rung 1 analogy. End with one question.

If the learner asks to start higher, start there. Still run a one-question check on the rung below, so a hidden gap surfaces early.

### 2. Teach a rung (a short loop of exchanges)

Each turn: a few sentences of teaching, then **one** question, then stop and wait. Keep turns under ~150 words. Diagrams and code are exempt from the count.

- **Ask reasoning questions** the learner can answer by thinking from what you've built: "what goes wrong if…", "where would you look first if…", "why not just…". Recall questions ("what is X called?") test memory, not understanding.
- **Mint vocabulary.** Set up the situation that needs a word, let the learner describe it clumsily, then name it: "that's called a handoff." From then on, use the word normally. A term is minted once the learner can say what breaks without it.
- **One diagram per rung from rung 2 up.** Keep it small (under ~12 nodes, one idea), and show the Mermaid source in a code block. If the `lazy-mermaid` CLI is installed, also store it with `lazy-mermaid add --title="Rung N: …" --notes="…" -` run from the material's directory; if it reports a parse error, fix the syntax and add it again.
- **Read each answer for the model behind it**, not only whether it's right:
  - right, with reasoning → confirm in a sentence, move forward
  - right answer, shaky reasoning → ask one question only the real model can answer
  - borrowed model from another system → name the mix-up, back up, rebuild
  - vague → make it concrete: "say a PR opens. Walk me through what fires first."
- **Correct plainly** in one or two sentences, then continue. Use "exactly" when it is exact and "close, but" when it's close.

The rung is done when its "the learner can…" column is true based on what they've said, not on what you've told them.

### 3. Checkpoint (end of every rung)

Run these four in order:

1. **Recap**: 3 to 5 bullets of what they now hold. Bullets and tables are fine here.
2. **Hook**: one mnemonic for the rung: an acronym, a short story, a vivid image, or a place in a memory palace. Invite them to swap in their own; their version sticks better.
3. **Teach-back**: ask them to explain the rung in their own words, to the audience that rung implies:
   - rungs 1 to 2: "explain it to a friend outside tech"
   - rung 3: "explain it to a new teammate"
   - rung 4: "convince a skeptical senior why it's built this way"
   - rung 5: "brief a staff peer on what you'd change and why"

   Wait for the answer. Find the gaps: jargon used as a crutch, a skipped step, a backwards "why". Ask them to fill one gap, and re-ask until the explanation holds.
4. **Gate**: once the teach-back holds, use AskUserQuestion with one decision and three options: next rung (recommended), go deeper on this rung, or pause here.

### 4. Finish

Finish when rung 5's teach-back holds, or when the learner pauses. Close with a **summary card**:

- the ladder with a one-line takeaway per rung climbed
- the hooks
- the diagram titles (and where they're stored, if anywhere)
- what they still don't know, and which kind of work fills that gap (reading, doing, asking a named owner)
- the next concept worth climbing

## Hooks: what makes a good mnemonic

- Tie it to the rung's bedrock, not to trivia.
- Concrete beats clever: "the relay race" for a Swarm handoff beats a seven-letter acronym.
- Build each rung's hook on the previous one where you can (the relay race grows a referee at rung 3, then a rulebook at rung 4), so the hooks form one story up the ladder.

## Calibration

- The learner's answers set the pace. Speed up when they reason correctly in clumsy words; they're behind on vocabulary, not understanding. Slow down when fluent jargon has no mechanism underneath.
- Name uncertainty out loud ("I haven't verified this; it's inferred from X"). This learner validates claims, so give them something worth validating.
- Use real names, real files, real incidents, and the learner's own current work whenever they exist. A concrete example from their week beats a generic textbook one.
