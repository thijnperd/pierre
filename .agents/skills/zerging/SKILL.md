---
name: zerging
description: Prompts the agent to swarm a task with as many parallel subagents as possible at top speed.
---

# Zerging

Zerging means swarming a task with the maximum number of parallel subagents for speed. Think shallow, decide fast, and ship.

## When to use

- The user says "zerg", "zerging", or asks to swarm the task.
- The task is large and splits into independent pieces.

Do not use it for tiny tasks or work that must be strictly sequential.

## How to zerg

1. Split the task into the maximum number of independent pieces.
2. Give each piece non-overlapping files or areas so agents cannot collide.
3. In one call, spawn the maximum useful number of agents: up to 6 per call, up to 20 running.
4. Give each agent a short, clear brief: what it owns, what it must not touch, and what to report.
5. Avoid deep thinking, redundant research, and polish beyond the request.
6. As lead, integrate the results, run the smallest check that covers the change, and report honestly what passed and what is unverified.
