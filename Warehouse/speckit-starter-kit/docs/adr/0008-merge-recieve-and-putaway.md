# ADR-0008: Merge Recieve and Putaway Assignments

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. The warehouse workers will **Recieve** shipments, which will then be **Put away**

We needed to decide:

1. How to optimize this process

When a worker recieves shipped items, they are already in the possession of that worker.

## Decision

Have recieve and putaway assignments merged into one assignment type.

## Consequences

### Positive

- Keeps the UX simpler
- Streamlines putaway process
- Prevents items from being lost track of on the warehouse floor

### Negative / tradeoffs

- increases complexity of assignments

## Alternatives considered

| Option | Why not |
|--------|---------|
| Keep the recieving and putaway seperate | Having them be seperate makes another place in the workflow where items can be held, making it harder to keep track of items |

## Related artifacts

- Feature specs: [Feature  — Recieve Orders](../../features/feature-recieve-orders.md), [Feature  — Put Away Orders](../../features/feature-put-away-orders.md)
- Screens: [Screen - Worker Home](../../docs/ui/Worker%20Home.png)