---
title: 'Designing a local-first research OS'
description: 'Notes from building R&D (Nexus Hub): why local-first matters, checking off work by output instead of time, and syncing two laptops with a three-way merge.'
pubDate: 2026-12-18
tags: ['Tauri', 'Rust', 'Local-first', 'Product']
---

Most productivity tools ask you to move your life onto their servers. I wanted the opposite: a desktop workspace that keeps everything on my machine, works offline, and still feels like one coherent product rather than a pile of scripts. That is the idea behind **R&D** (formerly Nexus Hub), a personal research and work OS built with Tauri v2, Rust, React, TypeScript, and SQLite.

## Why local-first

The app has no accounts, no paid APIs, and no telemetry. Data lives in SQLite on disk, and configuration is human-editable JSON. That constraint shapes everything:

- **Startup is instant.** There is no network round-trip to show today's plan.
- **The data outlives the app.** A SQLite file and JSON configs are readable with standard tools; nothing is locked behind a proprietary cloud.
- **Features are composed, not rented.** The news feed pulls from arXiv, Hugging Face Daily, GitHub releases, and incubator pages, caching what it fetches so the app still behaves sensibly offline.

Local-first does not mean single-device, though. I use two laptops, so a whole-file Supabase sync handles the transfer while a row-level **three-way merge** reconciles tasks, notes, ideas, and session check-offs instead of blindly letting the last writer win.

## Check off outputs, not time

The Today view is the heart of the app: a timeline, a morning reading queue, and time-boxed R&D blocks for thinking, math, C++, and thesis work. The interesting design decision is how blocks get completed. They are never checked off by elapsed time — only by an **output**: a note, a link, or a commit. "Shipped ✓" only appears when the GitHub vault has a commit that day.

This mirrors a lesson I keep relearning: tracking hours gives a comforting illusion of progress, while tracking artifacts forces honesty. A 60-minute block that produced nothing is information, not failure. It tells you the block was too long, too vague, or scheduled at the wrong time of day.

## One roadmap, many tracks

The Ultimum Path is a winding, Duolingo-style roadmap whose units are monthly milestones and whose nodes are weekly steps. Parallel lanes track math, C++, reading, chips, and security, each with progress rings. Around it sit the Library (O'Reilly-style shelves, playlists, and the NeetCode 150 in pattern order), a News reader, deadlines grouped by course, and a Friday review.

Building all of this in one app sounds like scope creep, and honestly it is a deliberate kind of scope creep: the goal is a single place where the plan, the inputs, and the daily work point at each other. A session links directly to its resources; a reading item can be queued for a block; a deadline appears on the same calendar as classes and gym time.

## Small details that make it feel finished

- **Time-of-day palette.** Light and dark themes drift subtly with the clock.
- **Phone notifications without a phone app.** The next 21 days of sessions are pushed into a dedicated Google Calendar so notifications arrive even when both laptops are off.
- **Keyboard-first flows.** Moving between Today, Calendar, and Library should never feel like switching websites.

## What I would tell someone starting a similar build

1. **Pick the data model before the UI.** Getting SQLite tables and JSON config boundaries right made later features (sync, calendar views, reviews) mostly additive.
2. **Make the boring state visible.** Streaks, due-soon deadlines, and a GitHub-backed ship check are small features that create a strong pull to open the app every morning.
3. **Treat sync as a product feature, not plumbing.** The three-way merge rules are explicit and testable, which makes conflicts predictable instead of mysterious.

R&D is still evolving toward its larger goal — a quiet, low-power personal AI center — but the daily cockpit already earns its place on my desktop. You can follow the code on [GitHub](https://github.com/AABCEH112358/nexus-hub).
