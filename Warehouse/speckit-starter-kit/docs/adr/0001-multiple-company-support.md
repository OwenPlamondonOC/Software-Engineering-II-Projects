# ADR-0001: Multiple Company Support

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data.

We needed to decide:

1. Whether or not to support multiple companies on the system

A single-user design would be simpler and take less resources, but a multi-company design would be easier to expand in the future

## Decision

Adopt a multi-company design for the system

## Consequences

### Positive

- Supports multiple companies
- Cheaper to expand

### Negative / tradeoffs

- Higher hardware and maintenance cost
- Possibility that a data breach might be more likely

## Alternatives considered

| Option | Why not |
|--------|---------|
| Only one company | Less potential money making in the future |

## Related artifacts

- ADRs: [ADR-0002 — Off Site Servers](./0002-offsite-servers.md)
- Feature specs: [Feature  — Maintain Companies](../../features/feature-maintian-comapnies.md)
