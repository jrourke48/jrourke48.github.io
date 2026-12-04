---
title: "Heterogeneous Multi-Robot Task Allocation"
subtitle: "Formal task specification for multi-capability robot teams"
order: 2
date: 2026-10-13
collection: projects
tech: "C++20, Spot (LTL/automata), BuDDy"
github: "https://github.com/jrourke48/HMRTA_with_Multi-Capability_Robots"
# thumbnail: /images/projects/hmrta.png
---
My M.S. thesis research: a framework that automatically allocates tasks across
a team of robots with differing capabilities.

A task is written as a **Linear Temporal Logic (LTL)** formula, which is
compiled into a **Non-Deterministic Buchi Automaton** — a directed graph whose
paths are exactly the behaviours consistent with the specification. The
framework then searches that graph to distribute the work among robots whose
capabilities differ, respecting the temporal constraints the task imposes.

## Why it matters

Hand-assigning jobs to a mixed robot team does not scale, and ad-hoc schedulers
give no guarantee that the resulting plan actually satisfies the original
requirement. Encoding the task formally means the allocation is correct by
construction with respect to the specification.

## Implementation notes

Built in C++20 against the [Spot](https://spot.lre.epita.fr/) library (2.14.4)
for LTL manipulation and automaton construction, with BuDDy providing the BDD
backend. Builds on Windows under MinGW-w64.
