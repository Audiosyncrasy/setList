# Current Technology Stack & Architecture

**Last Updated**: 2025-11-29
**Architecture Version**: 1.0

This document describes the current state of the technology stack and architectural patterns. Update this document when technology choices or patterns change.

## Technology Stack

### Backend
- **Framework**: ASP.NET Core 8.0 (LTS) Web API
- **Language**: C# 12
- **ORM**: Entity Framework Core 8.0
- **Database**: PostgreSQL (decoupled via repository pattern)
- **Authentication**: ASP.NET Core Identity + JWT (Phase 2 - not yet implemented)

### Frontend
- **Framework**: React + TypeScript
- **Build Tool**: Vite
- **Deployment**: Separate repository and deployment pipeline

### Development Tools
- **.NET SDK**: 8.0 (LTS)
- **IDE**: Visual Studio / VS Code / Rider

## Architectural Pattern: Clean Architecture (Simplified)

### Layer Overview

```
┌─────────────────────────────────────────┐
│          SetListApp.API                 │  ← HTTP Layer
│  (Controllers, Middleware, DI Config)   │
└─────────────────┬───────────────────────┘
                  │ depends on
┌─────────────────▼───────────────────────┐
│       SetListApp.Application            │  ← Business Logic Layer
│    (Services, DTOs, Interfaces)         │
└─────────────────┬───────────────────────┘
                  │ depends on
┌─────────────────▼───────────────────────┐
│         SetListApp.Domain               │  ← Core Domain Layer
│      (Entities, Value Objects)          │  ← No dependencies!
└─────────────────────────────────────────┘
                  ▲
                  │ implemented by
┌─────────────────┴───────────────────────┐
│      SetListApp.Infrastructure          │  ← Data Access Layer
│  (DbContext, Repositories, EF Config)   │
└─────────────────────────────────────────┘
```

### Dependency Rules

**Dependency Flow**: API → Application → Domain ← Infrastructure

**Critical Rule**: The Domain layer has NO dependencies on infrastructure or frameworks. This keeps business logic portable and testable.

### Project Responsibilities

| Project | Responsibilities | Key Components |
|---------|------------------|----------------|
| **API** | HTTP interface, routing, DI setup | Controllers, Program.cs, Middleware |
| **Application** | Business logic, orchestration | Services, DTOs, Service Interfaces |
| **Domain** | Core business entities, rules | Entities, Value Objects, Domain Exceptions |
| **Infrastructure** | Data access, external services | DbContext, Repositories, EF Configurations |

## Current Patterns

### Data Access Pattern
- **Pattern**: Repository Pattern with Entity Framework Core
- **Why**: Provides database abstraction despite EF Core being a repository itself
- **See**: [ADR-002: Repository Pattern](decisions/ADR-002-repository-pattern.md)
- **Implementation**: [Repository Guidelines](patterns/repository-guidelines.md)

### Multi-Tenancy Pattern
- **Pattern**: Organization-First Design
- **Why**: Supports future collaboration features without schema migration
- **Current State**: Every user gets a personal Organization
- **See**: [ADR-001: Organization-First Design](decisions/ADR-001-org-first-design.md)

### Transaction Management
- **Pattern**: Service-level transaction coordination
- **Why**: DbContext already implements Unit of Work pattern
- **Current State**: No explicit Unit of Work pattern
- **See**: [ADR-005: No Unit of Work Pattern](decisions/ADR-005-no-unit-of-work.md)
- **Implementation**: [Transaction Management](patterns/transaction-management.md)

### DTO Pattern
- **Pattern**: Separate DTOs for requests and responses
- **Why**: Decouple API contracts from domain entities
- **See**: [DTO Strategy](patterns/dto-strategy.md)

### Many-to-Many Relationships
- **Pattern**: Rich Junction Tables (explicit entities)
- **Why**: Need to store ordering and metadata on relationships
- **Examples**: `SetListSong`, `GigSetList`
- **See**: [ADR-003: Rich Junction Tables](decisions/ADR-003-rich-junction-tables.md)

## Architecture Benefits

### What This Architecture Gives Us

✅ **Database Independence**
- Can swap PostgreSQL for SQL Server, MongoDB, or others
- Business logic doesn't depend on EF Core

✅ **Testability**
- Business logic can be tested without a database
- Easy to mock repositories and services

✅ **Framework Independence**
- Domain logic doesn't depend on ASP.NET or EF Core
- Could migrate to different web framework if needed

✅ **Clear Boundaries**
- Each layer has a specific purpose
- Easy to find where code belongs

✅ **Future-Proof**
- Adding new features follows established patterns
- Refactoring is easier with clear separations

### Trade-offs We Accept

❌ **More Projects**
- 4 projects instead of 1
- Acceptable for learning/portfolio demonstration

❌ **More Interfaces**
- Repository and service interfaces add indirection
- Benefits outweigh the extra code

❌ **Mapping Overhead**
- Converting between entities and DTOs requires code
- Keeps API contracts separate from domain model

❌ **Learning Curve**
- More concepts than simple layered architecture
- Acceptable for learning/portfolio goals

## When to Update This Document

Update this document when:
- ✏️ Technology choices change (new framework version, different database)
- ✏️ Major patterns are established or changed
- ✏️ New layers or projects are added
- ✏️ A new ADR creates an architectural change

Don't update for:
- ❌ Adding new entities following existing patterns
- ❌ Bug fixes or small improvements
- ❌ Implementation progress on features

---

**Related Documents**:
- [Architecture Overview](README.md)
- [Architecture Decision Records](decisions/)
- [Pattern Guides](patterns/)
- [Roadmap](roadmap.md) - For current implementation status and future plans
