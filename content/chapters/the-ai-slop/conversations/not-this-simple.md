---
title: "Not This Simple"
date: "2026-12-06T15:22:00"
highlights:
  - "Every step has an AI in it, and no step has a person deciding what this was supposed to be."
  - "Wrongness gets filtered out at every step, and rightness was never part of the loop."
  - "Not wrong, not right, by construction."
  - "So I think the line has to be drawn here: checking for \"wrong\" can be handed to AI, but checking for \"right\" can't, because \"right\" isn't in the artifact. It's in the intent."
  - "That part doesn't scale, and maybe it shouldn't."
moral: "When every reviewer hands the work to their own AI session, wrongness gets filtered out but rightness was never in the loop — 'right' lives in the intent, not the artifact."
tags: ["review loop", "intent", "prompt sensitivity", "drift", "ownership"]
---

> **Me:** actually issue is partly that, my question is more than "reviewer" human is again sending to their own session, that adds its own "dynamics" and voila with no one reviewing it cycle continues... we both know how user specific context, or slightest of prompt or micro-intention plays a role in the output... hence my original question...

> **AI:** Got it. So the problem isn't that review is expensive. It's that nobody actually does it. The reviewer passes the work to their own session, and that session brings its own context, its own framing ("review this," "find issues," "is this okay?"), and its own small leanings. The verdict that comes back depends as much on how the review was asked for as on the work. Then that output goes into someone else's session, and so on. Every step has an AI in it, and no step has a person deciding what this was supposed to be.

That's how the loop ends up producing exactly your definition. Models are good at catching "wrong": inconsistencies, bugs, gaps, awkward wording. So each pass removes some wrongness. But "right" only means something against an intention, and the intention lived in one person's head at the start. Each session only sees the text, so it quietly makes up its own idea of what the text is for and reviews against that. Each step swaps in a slightly different intent. Wrongness gets filtered out at every step, and rightness was never part of the loop. What's left is something polished, internally consistent and passable that drifts toward the model's generic default. Not wrong, not right, by construction.

The prompt sensitivity you mention makes it worse. If the same work gets "looks good" from one framing and "here are 12 issues" from another, the review isn't measuring the work. People still treat it as a signal and act on it, so the noise compounds.

So I think the line has to be drawn here: checking for "wrong" can be handed to AI, but checking for "right" can't, because "right" isn't in the artifact. It's in the intent. The most practical defence I can see is to make the intent travel with the work: write down what this is for and what good looks like before anything is generated, and make every review, AI or human, check against that instead of its own guess. Even then, someone has to own the final call on "is this what we meant?" That part doesn't scale, and maybe it shouldn't.

Is this happening inside your team, or across teams where nobody clearly owns the intent?
