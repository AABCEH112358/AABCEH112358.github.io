---
title: 'Flight Reservation System'
summary: 'A standalone Java Swing application with SQLite persistence, a three-layer architecture, and Python-trained machine-learning models for price prediction — built for ENSF 480.'
tags: ['Java', 'Swing', 'SQLite', 'Python', 'Machine Learning', 'Software Architecture']
year: 2026
featured: true
order: 3
repo: 'https://github.com/AABCEH112358/ensf480-flight-management-system'
status: 'Course project'
---

A desktop flight reservation system built as a team project for ENSF 480, structured around a clean three-layer architecture so the UI, business rules, and persistence stay independent and testable.

## Architecture

- **Presentation** — Java Swing views for customers, agents, and administrators.
- **Business** — controllers, pricing logic, and ML-backed predictors, with entity classes for flights, bookings, customers, and more.
- **Data** — a dedicated `DatabaseConnection` and DAO layer over SQLite.

UML class, package, and use-case diagrams live in `docs/diagrams` and act as the contract for class and method names across the codebase.

## Highlights

- End-to-end booking, payment, and admin workflows with role-based views.
- A pricing service that incorporates machine-learning predictors trained by Python scripts in the `ml` directory.
- Team collaboration through protected branches and pull requests, with small, clearly scoped commits.
