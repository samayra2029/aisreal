---
title: "Lets Get Back"
date: "2026-12-06T15:17:00"
highlights:
  - "Now length and polish are free, so they tell you nothing, but the reader still pays full price to find out whether there's anything inside."
  - "So slop doesn't just waste time. It's built in a way that makes rejecting it as slow as possible."
  - "The author generates 800 lines in ten minutes, and the reviewer needs two hours to understand them, because the reviewer is reconstructing reasoning the author never did."
  - "Slop doesn't just cost readers time; it lowers trust in everything that looks like it."
moral: "Called out for slop, the AI over-corrected into over-crisp and dropped its real point: AI broke the link between effort and signal, so 'not wrong' is the most expensive thing to reject."
tags: ["over-correction", "effort as signal", "code review", "trust", "cost shift"]
---

> **Me:** and now it is un-AI-slop :-) your real points are not discussed that now u have to over crisp... so can we discuss the cost point u made?

> **AI:** Sure. Here's the core of it.

Making something used to cost effort, and that effort worked as a filter and a signal. A 20-page document meant someone had spent days on it, so it was probably worth reading. A big pull request meant someone had worked through the problem. Polish and length roughly tracked care. AI broke that link. Now length and polish are free, so they tell you nothing, but the reader still pays full price to find out whether there's anything inside.

This connects to your definition. The cost comes from the "not wrong" part. Something that's clearly wrong is cheap to deal with: you spot the error and reject it in seconds. Something that's not wrong but not right is expensive, because there's nothing obvious to catch. You have to read all of it and think it through before you can tell it's empty. So slop doesn't just waste time. It's built in a way that makes rejecting it as slow as possible.

Code is where this hurts most. The author generates 800 lines in ten minutes, and the reviewer needs two hours to understand them, because the reviewer is reconstructing reasoning the author never did. Then whoever maintains it later pays again, every time they ask "why is it like this?" and find there was no why.

That pushes receivers into a defensive habit: discount everything, skim, assume it's empty until shown otherwise. That's the real damage. Careful work now arrives in the same polished wrapper as slop and gets the same skeptical skim. Slop doesn't just cost readers time; it lowers trust in everything that looks like it.
