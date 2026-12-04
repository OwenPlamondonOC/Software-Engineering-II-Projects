# ADR-0006: Quick Assignment Select

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. The warehouse workers can have two different types of **Assignments**, **Recieve** and **Pick**

We needed to decide:

1. How the employee should be assigned an assignment

The workflow needs to be efficient

## Decision

Have an "Accept next assignment" button.

## Consequences

### Positive

- Keeps the UX simpler
- Allows system to determine ordering of assignments
- Provides a clear cutoff point for clocking out

### Negative / tradeoffs

- none

## Alternatives considered

| Option | Why not |
|--------|---------|
| Allow employees to select their own assignments | Does not allow system to prioritize assignments |
| Immediately go from one assignment to the next | Does not give employees a time to clock out |

## Related artifacts

- ADRs: [ADR-0007 — Merge Worker Assignments Lists](./0007-merge-worker-assignments.md), [ADR-0009 — Prioritize Recieving](./0009-prioritize-receiving.md)
- Feature specs: [Feature  — Pick Items](../../features/feature-pick-items.md), [Feature  — Put Away Orders](../../features/feature-put-away-orders.md)
- Screens: [Screen - Worker Home](../../docs/ui/Worker%20Home.png)