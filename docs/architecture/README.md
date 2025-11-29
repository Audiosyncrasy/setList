# Architecture Documentation

This directory contains the architectural documentation for the Set List Application. Documents are organized by update frequency to make maintenance easier.

## Quick Navigation

### 📋 Overview Documents (Living)
- **[Current Stack](current-stack.md)** - Current technology choices and architectural patterns
- **[Roadmap](roadmap.md)** - Future phases and evolution plans

### 📐 Pattern Guides (Living)
- **[Repository Guidelines](patterns/repository-guidelines.md)** - Repository pattern implementation
- **[DTO Strategy](patterns/dto-strategy.md)** - Data Transfer Object patterns
- **[Transaction Management](patterns/transaction-management.md)** - Transaction boundaries and patterns

### 📝 Architecture Decision Records (Immutable)
ADRs document major architectural decisions with their context and trade-offs:

1. **[ADR-001: Organization-First Design](decisions/ADR-001-org-first-design.md)** - Multi-tenancy foundation
2. **[ADR-002: Repository Pattern](decisions/ADR-002-repository-pattern.md)** - Data access abstraction
3. **[ADR-003: Rich Junction Tables](decisions/ADR-003-rich-junction-tables.md)** - Many-to-many relationships
4. **[ADR-004: Deferred Authentication](decisions/ADR-004-deferred-auth.md)** - Phased auth implementation
5. **[ADR-005: No Unit of Work Pattern](decisions/ADR-005-no-unit-of-work.md)** - Transaction coordination approach

### 📄 Templates
- **[ADR Template](decisions/ADR-template.md)** - Template for new architectural decisions

## Document Update Frequency

| Document Type | Update Frequency | When to Update |
|---------------|------------------|----------------|
| **Role Definition** (`.ai/roles/`) | Rarely | Core responsibilities or principles change |
| **Current Stack** | Occasionally | Technology or patterns change |
| **Roadmap** | Frequently | Priorities shift or new features planned |
| **Pattern Guides** | Occasionally | New patterns established or existing ones evolve |
| **ADRs** | Never (immutable) | Only create new ADRs, never edit existing ones |

## Architecture at a Glance

### Architectural Pattern
**Clean Architecture** (simplified 4-layer approach)

```
API Layer (Controllers, Middleware)
    ↓ depends on
Application Layer (Services, DTOs, Interfaces)
    ↓ depends on
Domain Layer (Entities, Value Objects) ← Core, no dependencies
    ↑ implemented by
Infrastructure Layer (DbContext, Repositories, EF Config)
```

**Key Principle**: Dependencies point inward toward the domain.

### Core Principles
- Separation of Concerns
- Loose Coupling (depend on abstractions)
- High Cohesion
- Design for Testability
- Database Independence

### Technology Stack Summary
- **Backend**: ASP.NET Core 8.0 Web API
- **Database**: PostgreSQL with Entity Framework Core
- **Frontend**: React + TypeScript (separate repository)
- **Authentication**: ASP.NET Core Identity + JWT (Phase 2)

For complete details, see [Current Stack](current-stack.md).

## Making Architectural Decisions

When a new architectural decision is needed:

1. **Identify the problem** - What are we trying to solve?
2. **Consider alternatives** - At least 2-3 options
3. **Evaluate trade-offs** - Benefits, costs, and risks
4. **Use the ADR template** - Document in `decisions/ADR-XXX-title.md`
5. **Update related docs** - Reflect in current-stack.md or pattern guides
6. **Communicate** - Share with the team

See [ADR Template](decisions/ADR-template.md) for the standard format.

## For AI Agents

When working as the Software Architect:
- **Start with principles** - Use the core principles in `.ai/roles/software-architect.md`
- **Check current state** - Reference `current-stack.md` for current technology and patterns
- **Review past decisions** - Check ADRs to understand why things are the way they are
- **Follow established patterns** - Use pattern guides for consistent implementation
- **Document new decisions** - Create ADRs for significant architectural choices

## Document Ownership

| Document | Owner Role | Purpose |
|----------|------------|---------|
| Role definition | Software Architect | Define responsibilities and principles |
| Current Stack | Software Architect | Document current technology and patterns |
| ADRs | Software Architect | Record major decisions with context |
| Pattern Guides | Software Architect | Provide implementation guidance |
| Roadmap | Product Owner + Architect | Plan future evolution |

---

**Last Updated**: 2025-11-29
**Architecture Version**: 1.0 (Clean Architecture with Repository Pattern)
