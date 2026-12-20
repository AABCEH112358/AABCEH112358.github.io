---
title: 'R&D — a personal research & work OS'
summary: 'A local-first desktop app that unifies a daily cockpit, calendar, reading library, learning roadmap, and current-events feed — built with Tauri v2, Rust, React, TypeScript, and SQLite.'
tags: ['Tauri', 'Rust', 'TypeScript', 'React', 'SQLite', 'Local-first']
year: 2026
featured: true
order: 1
repo: 'https://github.com/AABCEH112358/nexus-hub'
status: 'Active'
---

R&D is a personal research and work operating system for the desktop, organised around a single long-horizon plan: a quiet, low-power personal AI center, with university data kept intact underneath. It is local-first by design — no accounts, no paid APIs, and no telemetry.

## What it does

- **Today** — a daily cockpit with a timeline, reading queue, and time-boxed R&D session blocks (thinking, math, C++, spine work). Blocks are checked off by their *output* — a note, a link, or a commit — never by elapsed time, and "Shipped ✓" only lights up when the vault has a commit that day.
- **Calendar** — Day, Week, Month, and Schedule views for classes, deadlines, tasks, and sessions, with drag-to-move blocks and a month view tinted by workload.
- **Ultimum Path** — a winding, Duolingo-style roadmap tracking milestones and weekly steps across parallel tracks like math, C++, reading, chips, and security.
- **Library** — shelves per track with covers, playlists, filters, detail pages, and the NeetCode 150 in pattern order.
- **News** — papers from arXiv and Hugging Face Daily, new models with parameter counts, releases from llama.cpp, vLLM, and ROCm, and incubator programs — each item sendable to the reading queue in one click.

## Engineering notes

The app pairs a Tauri v2 (Rust) backend with a React + TypeScript + Vite frontend and stores its data in SQLite, with human-editable JSON config files. Two laptops stay in sync through whole-file Supabase sync with a row-level 3-way merge for tasks, notes, ideas, and session check-offs. Upcoming sessions are also pushed into a dedicated Google Calendar so phone notifications keep working even when both laptops are off.

The interface ships light and dark themes, with a palette that drifts with the time of day.
