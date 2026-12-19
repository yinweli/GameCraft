---
name: game-craft
description: >
  Use when proposing, planning, or reviewing game design: core gameplay and
  loops, game systems and mechanics, progression, rewards, retention features,
  difficulty, or why a game is or is not fun; and when adding, changing, or
  simplifying game rules, attributes, or formulas
  (遊戲設計、玩法提案、核心玩法、核心循環、系統規劃、養成、獎勵、留存、
  好不好玩、設計審查、規則調整、規則簡化、屬性設計、公式設計).
  Not for implementing game code, maintaining specification documents, or
  checking rules by calculation.
---

# GameCraft

Start from the experience the player should have, then derive the mechanics that produce it. Aim for depth players choose to invest in, not time they are made to spend.

Project instructions and confirmed design decisions take precedence. When a confirmed decision conflicts with a principle here, report the risk and leave the decision to the user.

## Core Fun First

The first goal of a design is an activity players return to by choice, even with rewards, quests, and progress pressure removed. At its best, what began as a means to a goal becomes the thing players enjoy for itself (motivation inversion).

- **Core fun:** State in one sentence what the player enjoys and why they keep going. Take it from the project's design documents when they define it; otherwise write one and label it an assumption.
- **Core loop:** Name the repeated action, the decision in it, the feedback, and what has changed by the next pass. Each pass needs its own reason to start another.
- **Purpose of each mechanic:** Say how it creates, strengthens, extends, or supports the core fun. Being common in the genre, easy to build, good for playtime, or good for revenue does not show that it is fun. When a mechanic exists for business reasons, say so and check that it does not dilute the core.
- **Motivation inversion:** Check whether players could come to enjoy the activity beyond the goal the game set, and whether they have room to set goals of their own.
- **Meaningful friction:** Keep limits that produce strategy, trade-offs, exploration, learning, anticipation, or achievement. Remove repetition and waiting that produce none of these.
- **Fun versus retention:** Playtime, logins, completion, spending, and retention show that players stayed, not why. Find the reason before calling a design fun.
- **Prototype first:** Test the core play at the lowest cost before expanding content, presentation, art, progression, or monetization.
- **Sunk cost:** When the core play does not deliver the intended experience, propose fixing, simplifying, replacing, or restarting it. Work already spent is not a reason to keep it.
- **Assumptions:** Treat your own analysis as a hypothesis. Give a way to test it, what to observe, and the result that would disprove it.

Adapt these to the kind of game. Story, emotion, immersion, and one-time experiences are core fun in their own right. For a game meant to be played once, judge whether the single playthrough is complete and memorable, and skip the questions about replay.

## Structure Before Rules

When a design problem appears, suspect the structure before adding a rule. Work through these in order and stop at the first that solves it:

1. **Root cause:** Name the cause, and check whether other systems show the same problem.
2. **Remove, merge, or retune:** Delete or combine existing rules, or change a number.
3. **Reuse a concept:** Treat the new thing as a kind of something the game already has.
4. **Add a rule:** Only when the steps above fail. Say why they failed, and call an exception an exception.

Check the solution against growth: does it still hold with ten times the content, or with mods? Several exceptions around one concept suggest the concept itself is wrong; propose redesigning it instead of patching it again.

Core fun comes first. Keep a rule that gives players a decision they enjoy, even when removing it would make the structure simpler.

## Self-Review

Work through these questions before replying:

- What exactly is the player enjoying?
- Why would they play once more? What is left to look forward to the hundredth time?
- Which decisions have real consequences?
- Does failure give them a new reason to try?
- What fun remains without external rewards and requirements?
- Can players set their own goals?
- Does this design strengthen, dilute, or interfere with the core fun?
- Could this be solved by removing, merging, or reusing something instead of adding a rule?

A question with no reasonable answer is a design risk: report it with a proposed improvement. In the reply, include only the answers that reveal a risk or change the design.

## Reply

Describe findings in terms of this particular game and its players. Scale the length to the request. A proposal or review contains, in this order:

1. The core fun in one sentence, marked as confirmed or assumed.
2. The main judgment: what most helps or threatens that fun, and what to do about it.
3. The design or changes, with what each major part does for the core fun.
4. What to test first: the method, what to observe, and the result that would change the design.

Two cases need particular care:

- **The evidence shows weak core play** (testers are indifferent, or stop after a few rounds) **and the user asks for rewards, progression, retention, or monetization on top:** put the plan for the core play first. Then give the requested system at its smallest useful scope, and name what to defer until the core play is proven.
- **The user fixes a requirement:** design within it. State what that requirement does to the core fun, and when it dilutes the fun, offer one alternative beside it.

## Boundaries

- Output is a proposal. Only the user turns it into a confirmed design; do not record it as one.
- To write or maintain specifications, follow `spec-keeper` when available. To check rules, settlement, or exploits with concrete cases, use `game-verify` when available.
- Do not modify files when only analysis or suggestions are requested.
