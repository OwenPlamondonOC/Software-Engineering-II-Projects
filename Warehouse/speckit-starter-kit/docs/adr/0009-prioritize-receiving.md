# ADR-0009: Prioritize Receiving

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. The warehouse workers can have two different types of **Assignments**, **Recieve** and **Pick**. The warehouse workers will **Recieve** shipments from the suppliers' truck drivers, which will then be **Put away**

We needed to decide:

1. How to keep the suppliers' truck drivers from waiting

There needs to be a worker available as soon as possible when a shipment arrives

## Decision

Prioritize receiving orders over picking orders

## Consequences

### Positive

- Keeps the suppliers' truck drivers from waiting
- Puts away the items as fast as possible

### Negative / tradeoffs

- Deprioritizes picking assignments

## Alternatives considered

| Option | Why not |
|--------|---------|
| Have assignments be prioritized by age | Receiving orders is always more urgent than picking orders |

## Related artifacts

- ADRs: [ADR-0006 — Quick Assgnment Select](./0006-quick-assignment-select.md), [ADR-0007 — Merge Worker Assignments Lists](./0007-merge-worker-assignments.md)
- Feature specs: [Feature  — Pick Items](../../features/feature-pick-items.md), [Feature  — Put Away Orders](../../features/feature-put-away-orders.md), [Feature  — Recieve Orders](../../features/feature-recieve-orders.md)
- Screens: [Screen - Worker Home](../../docs/ui/Worker%20Home.png)