# ADR-0002: Off Site Servers

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data.

We needed to decide:

1. Where to put the servers

Storing the servers at the warehouse would allow easier connection protocols, but limit the system to one company per server.

## Decision

Keep the servers off site

## Consequences

### Positive

- Supports ADR 0001
- Keeps the servers out of harm's way should something happen to the warehouse

### Negative / tradeoffs

- Potential connection delay

## Alternatives considered

| Option | Why not |
|--------|---------|
| Onsite | Less versatile, and it doesn't have a benefit because the truck drivers still need to access it remotely |

## Related artifacts

- ADRs: [ADR-0001 — Multiple Company Support](./0001-multiple-company-support.md)
