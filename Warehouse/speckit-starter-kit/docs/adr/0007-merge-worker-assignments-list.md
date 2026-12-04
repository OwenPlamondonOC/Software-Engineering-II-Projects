# ADR-0007: Merge Worker Assignments Lists

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. The warehouse workers can have two different types of **Assignments**, **Recieve** and **Pick**

We needed to decide:

1. How the employee should be assigned an assignment

The workflow needs to be efficient

## Decision

Have recieve and picking assignments in the same prioritization list

## Consequences

### Positive

- Keeps the UX simpler
- Allows system to determine ordering of all assignments
- Allows system to prioritize one type of asssignment
- Allows workers to be more versatile by doing multiple types of assignments in one day

### Negative / tradeoffs

- none

## Alternatives considered

| Option | Why not |
|--------|---------|
| Have two seperate assignment lists | More complicated user experience, does not allow prioritization of an assignment type |

## Related artifacts

- ADRs: [ADR-0006 — Quick Assgnment Select](./0006-quick-assignment-select.md), [ADR-0009 — Prioritize Recieving](./0009-prioritize-receiving.md)
- Feature specs: [Feature  — Pick Items](../../features/feature-pick-items.md), [Feature  — Put Away Orders](../../features/feature-put-away-orders.md)
- Screens: [Screen - Worker Home](../../docs/ui/Worker%20Home.png)
