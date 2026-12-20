---
title: 'Two tasks a day: the constraint behind LUP.HAUL'
description: 'Why a productivity tracker that limits you to two tasks per goal per day is more useful than an infinite list — and notes on building it in plain JavaScript.'
pubDate: 2026-12-02
tags: ['Product Design', 'JavaScript', 'Habits']
---

Most task managers are designed around capacity: add everything, then watch the list grow faster than you can work through it. The unfinished items become a daily reminder of failure, and motivation slowly erodes. That is not a discipline problem; it is a design problem.

**LUP.HAUL** started from a single constraint: each week you choose one goal per life domain — Financial, Academic, and Personal Growth — and each day you can schedule at most **two tasks per goal**. Six tasks a day in total. No more.

## Constraints create clarity

A blank page is paralysing. A page with room for exactly two items is a decision framework. Limiting the slots forces a harder question every day: *of everything I could do toward this goal, what actually moves the needle?* The prioritisation happens once, in a small daily ritual, instead of leaking out as ambient anxiety all day.

Two slots also make completion realistic. When you finish both, the day is genuinely done — no guilt about a list that was never finishable. Over a week, twelve focused tasks per domain is far more than most people complete from a fifty-item backlog.

## Wrapped in a sci-fi terminal

A dry checklist would be easy to ignore, so the app leans into its interface:

- **`/goals`** is the landing view. Three goal cards show the weekly target with a 7-day completion bar chart, and a market panel streams BTC, ETH, SOL, and ZEC prices with micro-fluctuations and sparklines.
- **`/schedule`** is the daily planner. Day tabs split into three colour-coded sections — cyan, magenta, and gold — one per domain, with tasks added directly inside their section.
- An animated city backdrop runs behind everything, and progress is celebrated visually without pop-ups or streak guilt.

## Build notes

The whole app is vanilla JavaScript, HTML, and CSS — no framework, no build step, no account. State is local, the market feed is cosmetic but lively, and the two-task cap is enforced in the data model rather than as a soft warning.

Working on it reinforced a few things I want to carry into larger projects:

1. **A product is a set of decisions, not a set of features.** The two-task limit is the product; everything else exists to make that limit pleasant to live with.
2. **Visual identity lowers friction.** A tool you enjoy looking at is a tool you open.
3. **Playfulness can coexist with rigour.** The sci-fi shell makes a disciplined habit feel like a game terminal instead of homework.

The code and the longer write-up live on [GitHub](https://github.com/AABCEH112358/daily-tracker).
