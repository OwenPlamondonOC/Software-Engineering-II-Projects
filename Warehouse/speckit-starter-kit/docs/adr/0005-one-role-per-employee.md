# ADR-0005: One Role Per Employee

**Status:** Accepted  
**Date:** 2026-12-04  
**Deciders:** Me

## Context

The **Warehouse** system is a **multi-user** app: each registered user has access to different levels of data. No user may read or modify another user's data. The warehouse has three different **roles** for **Employees**: **Clerks**, **Workers**, and **Truck Drivers**

We needed to decide:

1. If an employee can have more than one role

Some workers could be more versatile

## Decision

Have one role per employee in the system

## Consequences

### Positive

- Keeps the data simpler
- Keeps the seperation of data easier
- Makes logins consistent

### Negative / tradeoffs

- Does not allow an employee to have multiple roles

## Alternatives considered

| Option | Why not |
|--------|---------|
| Allow employees to have multiple roles | Makes the system more complicated and confusing, while not having any real benefit |

## Related artifacts

- Feature specs: [Feature  — Maintain Employees](../../features/feature-maintain-employees.md)
