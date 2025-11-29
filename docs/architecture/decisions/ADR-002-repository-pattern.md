# ADR-002: Repository Pattern with EF Core

**Status**: Accepted
**Date**: 2024-11-29
**Deciders**: Software Architect

## Context

Entity Framework Core already implements the Repository and Unit of Work patterns through `DbContext` and `DbSet<T>`. We need to decide whether to add an explicit repository layer or use EF Core directly in services.

**Background**:
- EF Core's DbContext is itself a repository and unit of work
- Many developers consider explicit repositories with EF Core as redundant
- We're using Clean Architecture with a domain layer that shouldn't depend on EF Core

**Requirements**:
- Keep domain layer independent of infrastructure
- Enable database technology swapping
- Make testing easier
- Follow Clean Architecture principles

## Decision

Implement explicit Repository Pattern with interfaces in the Application layer and implementations in Infrastructure layer.

**Structure**:
```
Application/
  Interfaces/
    IRepository<T>
    ISongRepository
    ISetListRepository

Infrastructure/
  Repositories/
    Repository<T>
    SongRepository
    SetListRepository
```

Services depend on repository interfaces, not DbContext directly.

## Alternatives Considered

### Option 1: Use DbContext Directly in Services
**Description**: Inject DbContext into services, skip repository abstraction.

**Pros**:
- ✅ Less code, fewer abstractions
- ✅ Full access to EF Core features (IQueryable, Include, etc.)
- ✅ No "repository over repository" redundancy
- ✅ Simpler for developers familiar with EF Core

**Cons**:
- ❌ Services depend on EF Core directly
- ❌ Harder to swap database technology
- ❌ Domain/Application layer coupled to infrastructure
- ❌ Violates Clean Architecture dependency rules
- ❌ Harder to mock in tests (need EF Core InMemory provider)

### Option 2: Repository Pattern (CHOSEN)
**Description**: Explicit repository interfaces with EF Core implementations.

**Pros**:
- ✅ Database technology can be swapped (PostgreSQL → MongoDB, etc.)
- ✅ Easy to mock data access in tests
- ✅ Consistent data access patterns across app
- ✅ Domain/Application layers don't depend on EF Core
- ✅ Follows Clean Architecture principles

**Cons**:
- ❌ Extra layer of abstraction
- ❌ More code to write and maintain
- ❌ Controversial in EF Core community ("repository over repository")
- ❌ Can't expose IQueryable (leaks infrastructure concerns)

### Option 3: Unit of Work + Repository
**Description**: Add both repository pattern and explicit Unit of Work.

**Pros**:
- ✅ All benefits of repositories
- ✅ Explicit transaction coordination
- ✅ Single save point across repositories

**Cons**:
- ❌ Over-engineering for single DbContext
- ❌ DbContext already is a Unit of Work
- ❌ Adds complexity without clear benefit
- ❌ See ADR-005 for detailed reasoning

## Consequences

### Positive Consequences
- ✅ **Database independence**: Can swap PostgreSQL for SQL Server, MongoDB, or Dapper
- ✅ **Testability**: Easy to create in-memory or mock repositories for testing
- ✅ **Clean Architecture compliance**: Domain layer has zero infrastructure dependencies
- ✅ **Consistent patterns**: All data access follows same pattern
- ✅ **Encapsulation**: Hide EF Core complexity from service layer

### Negative Consequences
- ❌ **More code**: Need to create interfaces and implementations
- ❌ **Indirection**: Extra layer between services and data
- ❌ **Controversial**: Some EF Core experts argue against this pattern
- ❌ **Limited queries**: Can't expose IQueryable, need specific query methods

### Risks and Concerns
- ⚠️ **Query explosion**: May end up with many specific query methods
- ⚠️ **Performance**: Extra abstraction layer (minimal impact in practice)
- ⚠️ **Learning curve**: Team needs to understand both repositories and EF Core

## Implementation Notes

### Repository Interface Pattern
```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();
    Task<T> AddAsync(T entity);
    Task<T> UpdateAsync(T entity);
    Task DeleteAsync(T entity);
    Task SaveChangesAsync();
    Task<IDbContextTransaction> BeginTransactionAsync();
}

public interface ISongRepository : IRepository<Song>
{
    Task<IEnumerable<Song>> GetByOrganizationIdAsync(Guid organizationId);
    Task<Song?> GetByIdAndOrganizationAsync(Guid id, Guid organizationId);
}
```

### Guidelines for Repository Methods

**DO**:
- ✅ Return materialized results (List, Array, single entities)
- ✅ Create specific query methods for complex queries
- ✅ Include organizationId filtering in all queries
- ✅ Use async/await consistently

**DON'T**:
- ❌ Expose IQueryable (leaks EF Core to services)
- ❌ Put business logic in repositories (that's for services)
- ❌ Create generic "Find" methods with complex predicates
- ❌ Return DbSet directly

### Service Layer Usage
```csharp
public class SongService
{
    private readonly ISongRepository _songRepository;

    public SongService(ISongRepository songRepository)
    {
        _songRepository = songRepository;
    }

    public async Task<SongDto> GetSongAsync(Guid id, Guid organizationId)
    {
        var song = await _songRepository.GetByIdAndOrganizationAsync(id, organizationId);
        if (song == null)
            throw new NotFoundException("Song not found");

        return MapToDto(song);
    }
}
```

### When Repository Gets Complex
If you need very complex queries:

**Option A**: Add specific methods to repository
```csharp
Task<IEnumerable<Song>> SearchByTitleAndArtist(
    string title,
    string artist,
    Guid organizationId);
```

**Option B**: Consider CQRS pattern (future)
- Queries use separate read models
- Commands still use repositories
- See roadmap.md Phase 4 for details

## Related Decisions

- Related to ADR-005: No Unit of Work Pattern (explains transaction coordination)
- Foundation for Clean Architecture implementation
- See: `/docs/architecture/patterns/repository-guidelines.md` for detailed implementation guide

## References

- [Martin Fowler - Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html)
- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [EF Core Repository Pattern Debate](https://stackoverflow.com/questions/42653960/is-the-repository-pattern-useful-with-entity-framework-core)

---

**Note**: This decision is accepted and being implemented. See pattern guides for code examples.
