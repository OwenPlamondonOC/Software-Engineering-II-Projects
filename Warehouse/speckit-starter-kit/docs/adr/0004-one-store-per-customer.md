# ADR-0004: One Store Per Customer

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. **Truck Drivers** deliver to **Customers**

We needed to decide:

1. If customers can have more than one store in the system

Some customers might have multiple locations they want us to ship to.

## Decision

Have one store per customer in the system

## Consequences

### Positive

- Keeps the data simpler

### Negative / tradeoffs

- Does not allow a customer to have more than one location

## Alternatives considered

| Option | Why not |
|--------|---------|
| Allow customers to have multiple locations | Different locations can be considered different customers for simplicity of the system |

## Related artifacts

- Feature specs: [Feature  — Maintain Customers](../../features/feature-maintain-customers.md)
