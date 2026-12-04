# ADR-0003: Automatic Route Making

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. **Workers** need to move around the warehouse efficiently.

We needed to decide:

1. Whether to make an auto routing system
2. Who the system should apply to

Having an auto routing system would increase workers' efficiency.

## Decision

Create an auto routing system for workers moving about the warehouse

## Consequences

### Positive

- Makes the workers more efficient
- Easy to implement

### Negative / tradeoffs

- none

## Alternatives considered

| Option | Why not |
|--------|---------|
| Auto-routing for truck drivers as well | Impractical, they have Google Maps |
| No routing | Less efficient, no benefit |

## Related artifacts

- Feature specs: [Feature  — Pick Items](../../features/feature-pick-items.md), [Feature  — Put Away Orders](../../features/feature-put-away-orders.md)
