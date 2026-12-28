---
title: 'The Cost of Cheap Ideas'
date: 2026-5-18
on_home: false
description: "Generating an idea costs me almost nothing now. Deciding whether it's any good is the same job it always was."
categories:
  - blog
tags:
  - AI
  - Engineering
  - Thoughts
---

Three days. That's how long it took me to catch why one of my agents kept failing in the same weird way.

I have a skill for diagnosing production issues. While I was building it, the AI suggested a workaround for a permission problem it ran into — a clever little path that only works under a narrow set of conditions. Auto-apply was on. The workaround got baked in. Every agent reaching for the skill kept hitting the same dead end, and the error blended in with enough other noise that it slipped past me for three days.

When I finally sat down to trace it, the fix took a few minutes. Noticing it was the part that took days.

I keep coming back to that gap — three days to catch it, minutes to fix it — because it's the shape of something I've been quietly noticing for months.

## The bottleneck moved

The story we usually tell ourselves about AI in engineering is that it made code cheap. Faster to write, faster to refactor, faster to throw away. That part is true and mostly good.

What I don't see talked about as much is the other half of the loop. Code was never the hard part for most of the work I do — *deciding what to write* was. Deciding which of the dozen reasonable-looking options is the one that won't bite me in a month.

AI didn't just speed up the writing. It sped up the proposing. Every PR review, every refactor, every debugging session comes with a small avalanche of suggestions: "did you consider X?", "this could be simplified to Y," "there's a potential null deref here." Most of them are good. The trouble is that the bad ones don't look bad in the moment — and one of those, accepted, can quietly cost you days.

Only one side of the loop got faster — and cheaper. Generating an idea costs me almost nothing now. Deciding whether it's any good is the same job it always was, and it doesn't scale by adding more model calls.

## The quiet doubt

The good part is real. I get more done in a day than I used to in a week. That's a powerful feeling.

The strange part is what's happened underneath that. My output is up. My confidence in any individual piece of that output is… not exactly down, but quieter. More tentative. The codebase grows; my understanding of it grows more slowly. I find myself asking, more often, *did I actually make that call, or did I just accept it?*

That's the cost I didn't see coming. Not "AI writes worse code than me" — most of the time it doesn't. It's that I no longer have a clean read on which decisions are *mine*, or whether they were any good.

## Fighting fire with fire

My instinct was to throw more agents at the problem. I have verification layers, a review pass that runs before things get applied, gates on auto-apply. It helps. It helps a lot — without it I'd be worse off.

But I'd be lying if I said it solved the thing I'm describing. The verification agents catch the obvious failures. They don't catch the prod-skill-with-a-clever-workaround kind of problem, because at the time it looks fine. It only reveals itself later, when the conditions shift.

There's a version of this post where the answer is "build a better filter agent." I've thought about it. Something that doesn't just verify each suggestion in isolation, but ranks them, holds most of them back, surfaces only the few worth the attention budget. Maybe. I'm not convinced more AI is the answer to too much AI, but I'm also not above trying it.

## Less, on purpose

The honest answer is I'm slowing down. Not dramatically — I'm not turning off the tools, and I don't think I should. But I'm trying to take fewer ideas seriously, not more. When the model offers a suggestion, the question I want to be asking is "do I want to spend a minute thinking about this?" before "do I want to apply it?" And the default answer should be no more often than it is.

I don't have a clean conclusion yet. I'm running the experiment on myself, and I'll probably feel differently in three months. Maybe the filter agent works. Maybe the real move is just trusting fewer suggestions and reading my own diffs more carefully. Maybe both.

What I'm fairly sure of: the asymmetry isn't going to fix itself. Ideas are going to keep getting cheaper. The job of choosing between them isn't.

So I'm turning the volume down, a little at a time, and seeing what I can hear.

---

**Note:** An AI assistant helped me draft and refine this post. The ideas, experiences, and editorial decisions are mine.
