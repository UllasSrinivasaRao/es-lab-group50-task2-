# Embedded Systems Laboratory: Task 2 — Scheduling Algorithms for Real Time Systems

Group 50 — University of Siegen

## Authors
- Ullas Srinivasa
- Karthikeya Nerolu
- Dhanush Patel

## Contents
- `ES_lab_group50.pdf` — final lab report

## Summary
Implementation and evaluation of real-time scheduling algorithms:
- **EDF** (Earliest Deadline First) — single-core and multi-core
- **LDF** (Least/Latest Deadline First) — single-core and multi-core
- **LL** (Least Laxity) — multi-core

Tasks and dependencies were modeled as an application graph scheduled onto a
platform graph of compute nodes, routers, sensors, and actuators, and
evaluated using PYTEST across single-node and multi-node configurations.
