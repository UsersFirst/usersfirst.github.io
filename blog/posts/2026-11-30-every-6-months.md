---
title: Every 6 Months
date: 2026-11-30
summary: 'Six months after promising "a lot to share," here''s the second entry: a Tandemonium playtest on Steam, an open embedding model, the research it led to, and the year AI CLIs took over software.'
author: Pete Gordon
status: published
tags:
  - update
  - games
  - ai
---

The first entry in this Journal ended with: *"There's a lot we're excited to
share — and this is just the first entry."*

That was May 30. Today is November 30. Exactly six months later, here is the
second entry. At this pace you can mark your calendars: see you again around
the end of May. 😅

In my defense, it wasn't quiet. It was the opposite of quiet. So here's the
catch-up.

## Tandemonium: playtesting on Steam

Tandemonium is our tandem-bike physics game: Victorian geese, one wobbly bike,
and Grandma's waiting. The captain steers, the stoker pedals, and physics does
the rest.

This year it grew a lot. It got local split-screen **VERSUS** racing, proper
Steam Controller and gyro support, crash physics that send pylons spinning, and
a flock of new 3D geese. It also got a studio of its own:
[House Tandem](https://housetandem.com), which now makes all our games.

The biggest step: **Tandemonium is running a playtest on Steam.** For those
who know where to look, it's also playable on the web at
[tandemonium.housetandem.com](https://tandemonium.housetandem.com). And the
**demo is coming very soon**, ideally before the end of the year.

In the meantime, you can
[wishlist it on Steam](https://store.steampowered.com/app/4482940/Tandemonium/).

## olmo3-embed: an open embedding model

On the AI side, I trained a text-embedding model. Embedding models turn text
into numbers so search can find what a question *means*, not just the words it
shares.

[olmo3-embed](https://huggingface.co/petegordon/olmo3-embed-7b) is built on
OLMo 3, the fully open language model from the Allen Institute for AI. It's a
LoRA adapter on OLMo-3-7B, trained only on human-written public data that I
cleaned against the benchmark's test sets, so the scores are honest.

- **54.72** average nDCG@10 across all 15 BEIR retrieval tasks
- **Rank 37 of 140** full-BEIR models on the MTEB leaderboard (October snapshot)
- Published on Hugging Face under Apache-2.0, and merged into the MTEB
  benchmark library so anyone can load and evaluate it

Most of the development ran on one desktop GPU, with the big training runs on
Google Colab. The whole recipe is on
[GitHub](https://github.com/petegordon/olmo3-embed).

## What came next: recursive generalization

Shipping the model raised a bigger question: **which training data created a
given feature or circuit inside a model?** Data attribution can tell you which
documents mattered, and interpretability can tell you how a circuit computes
an answer, but linking the two is still an open research problem.

OLMo 3 is one of the few models where you can even try, because Ai2 publishes
the full training data and intermediate checkpoints. So the follow-up research
compares three branches of the same model: **OLMo 3 Base**, the
reasoning-tuned **OLMo 3 Think**, and **olmo3-embed**. The question is
*recursive mathematical generalization*: does reasoning training teach the
model new mathematical structures, or mostly teach it to compose the ones it
already learned in pre-training? And does embedding training keep those same
structures or reorganize them?

It's a research proposal for now, not a result. You can follow along in
[issue #2](https://github.com/petegordon/olmo3-embed/issues/2).

## And what a year for AI

The story of 2026 is AI command-line tools and agent harnesses taking the
software industry by storm. Not autocomplete in an editor, but agents in the
terminal that read the codebase, run the tests, open the pull request and keep
going. In a single year they went from a curiosity to how a lot of software
gets built.

I felt it firsthand. A Steam game, an embedding model, smart contracts on Base, a VR
prototype, and this website, all from one small shop in Columbus. A few years
ago that list would have needed a team. This year it needed good ideas, a lot of
evenings, and AI working alongside me.

## Also along the way

- **More games at House Tandem:** Discord Activities you play with your phone,
  like [7, 11, Doubles](https://dice.housetandem.com) and
  [Carnival Dozer](https://coins.housetandem.com), plus Timber Tandem on the way.
- **Internet money on Base:** [stampd](https://stampd.usersfirst.com), soulbound
  attendance badges to replace POAP, and mferoll, a provably fair 3D dice game.
- **This site:** usersfirst.com now has real pages for [AI](/ai/),
  [Games](/games/) and [Finance](/finance/).

I'll try to write more often than every six months. No promises. But if you
want to hold me to it, the [RSS feed](/blog/feed.xml) will tell you when I do.

&mdash; Pete, Columbus, Ohio
