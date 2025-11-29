# ADR-005: No Unit of Work Pattern (For Now)

**Status**: Accepted
**Date**: 2024-11-29
**Deciders**: Software Architect

## Context

We've decided to use the Repository Pattern (see ADR-002) for data access abstraction. The Unit of Work pattern often accompanies repositories to coordinate transactions and manage multiple repository operations.

**Question**: Should we implement the Unit of Work pattern alongside repositories?

**Background**:
- Entity Framework Core's `DbContext` already implements Unit of Work pattern
- Repositories already wrap DbContext
- We have a single database (PostgreSQL)
- Most operations involve single repository or simple coordination

**Current need**:
- Coordinate saves across multiple repositories
- Handle transactions for complex operations
- Maintain consistency across operations

## Decision

Do NOT implement an explicit Unit of Work pattern. Use `DbContext` as the implicit Unit of Work and expose transaction methods through repositories when needed.

**Approach**:
```csharp
// Repositories expose SaveChangesAsync
public interface IRepository<T>
{
    Task SaveChangesAsync();
    Task<IDbContextTransaction> BeginTransactionAsync();
}

// Services coordinate repositories and control when to save
```

## Alternatives Considered

### Option 1: Implement Unit of Work Pattern
**Description**: Create IUnitOfWork interface that coordinates all repositories.

**Example**:
```csharp
public interface IUnitOfWork
{
    ISongRepository Songs { get; }
    ISetListRepository SetLists { get; }
    ISetListSongRepository SetListSongs { get; }

    Task<int> SaveChangesAsync();
    Task<IDbContextTransaction> BeginTransactionAsync();
}
```

**Pros**:
- ✅ Single save point for all operations
- ✅ Explicit transaction boundaries
- ✅ Cleaner service constructors (one dependency)
- ✅ Prevents accidental partial saves

**Cons**:
- ❌ Over-engineering for single DbContext
- ❌ DbContext already IS a Unit of Work
- ❌ Additional abstraction layer
- ❌ More complex dependency injection setup
- ❌ Not needed until we have multiple DbContexts

**Verdict**: Rejected - adds complexity without clear benefit for current needs

### Option 2: No Unit of Work (CHOSEN)
**Description**: Let DbContext be the Unit of Work, expose necessary methods through repositories.

**Pros**:
- ✅ Simpler codebase with fewer abstractions
- ✅ DbContext handles transaction coordination automatically
- ✅ Can add Unit of Work later without major refactoring
- ✅ Adequate for single database
- ✅ Less code to maintain

**Cons**:
- ❌ Services will inject multiple repositories
- ❌ Need to coordinate SaveChangesAsync calls
- ❌ Need explicit transaction handling for complex operations
- ❌ Risk of partial saves if not careful

### Option 3: Generic Data Service
**Description**: Create a generic data service that wraps all repositories.

**Cons**:
- ❌ Similar issues to Unit of Work
- ❌ Less clear separation of concerns
- ❌ Doesn't solve transaction coordination

**Verdict**: Rejected

## Consequences

### Positive Consequences
- ✅ **Simplicity**: Fewer abstractions, easier to understand
- ✅ **DbContext leverage**: Use built-in Unit of Work behavior
- ✅ **Future flexibility**: Can add explicit Unit of Work if needed
- ✅ **Less code**: No Unit of Work interface and implementation to maintain
- ✅ **Adequate for now**: Single DbContext doesn't need complex coordination

### Negative Consequences
- ❌ **Multiple repository injection**: Services need to inject each repository separately
- ❌ **Manual coordination**: Services must manage SaveChangesAsync timing
- ❌ **Explicit transactions**: Need to use BeginTransactionAsync for complex operations
- ❌ **Potential confusion**: Developers need to understand when to save

### Risks and Concerns
- ⚠️ **Partial saves**: Risk of saving one repository but forgetting another
- ⚠️ **Transaction complexity**: Complex multi-repository operations require explicit transactions
- ⚠️ **Inconsistent patterns**: Different services might handle transactions differently

## Implementation Notes

### Current Pattern: Simple Operations

```csharp
public class SongService
{
    private readonly ISongRepository _songRepository;

    public async Task<SongDto> CreateSongAsync(CreateSongDto dto, Guid organizationId)
    {
        var song = new Song
        {
            Title = dto.Title,
            Artist = dto.Artist,
            OrganizationId = organizationId
        };

        await _songRepository.AddAsync(song);
        await _songRepository.SaveChangesAsync(); // Single operation
        return MapToDto(song);
    }
}
```

### Current Pattern: Complex Operations

```csharp
public class SetListService
{
    private readonly ISetListRepository _setListRepository;
    private readonly ISetListSongRepository _setListSongRepository;

    public async Task<SetListDto> CreateSetListWithSongsAsync(CreateSetListDto dto)
    {
        // Option 1: Multiple saves (if acceptable)
        var setList = await _setListRepository.AddAsync(new SetList { ... });
        await _setListRepository.SaveChangesAsync();

        foreach (var songId in dto.SongIds)
        {
            await _setListSongRepository.AddAsync(new SetListSong
            {
                SetListId = setList.Id,
                SongId = songId,
                Order = dto.SongIds.IndexOf(songId)
            });
        }
        await _setListSongRepository.SaveChangesAsync();

        return MapToDto(setList);

        // Option 2: Explicit transaction (if atomic operation required)
        using var transaction = await _setListRepository.BeginTransactionAsync();
        try
        {
            var setList = await _setListRepository.AddAsync(new SetList { ... });
            await _setListRepository.SaveChangesAsync();

            foreach (var songId in dto.SongIds)
            {
                await _setListSongRepository.AddAsync(new SetListSong { ... });
            }
            await _setListSongRepository.SaveChangesAsync();

            await transaction.CommitAsync();
            return MapToDto(setList);
        }
        catch
        {
            await transaction.RollbackAsync();
            throw;
        }
    }
}
```

### Guidelines for Transaction Management

**Use explicit transactions when**:
- Multiple entities must be created/updated atomically
- Operation involves multiple repositories
- Failure in later steps should roll back earlier steps
- Business rules require all-or-nothing consistency

**Simple saves are fine when**:
- Single repository operation
- Independent operations that can partially succeed
- Eventual consistency is acceptable

### Repository Interface Design

```csharp
public interface IRepository<T> where T : class
{
    Task<T> AddAsync(T entity);
    Task<T> UpdateAsync(T entity);
    Task DeleteAsync(T entity);

    // Expose save and transaction methods
    Task SaveChangesAsync();
    Task<IDbContextTransaction> BeginTransactionAsync();
}

// All repositories share same DbContext instance per request
// This ensures transactions work across repositories
```

### Dependency Injection Setup

```csharp
// In Program.cs
builder.Services.AddDbContext<ApplicationDbContext>();

// Repositories are scoped (one per request)
builder.Services.AddScoped<ISongRepository, SongRepository>();
builder.Services.AddScoped<ISetListRepository, SetListRepository>();
builder.Services.AddScoped<ISetListSongRepository, SetListSongRepository>();

// Services are scoped
builder.Services.AddScoped<ISongService, SongService>();
builder.Services.AddScoped<ISetListService, SetListService>();

// IMPORTANT: All repositories in a request share the same DbContext instance
// This allows transactions to work across repositories
```

## When to Reconsider This Decision

Consider implementing explicit Unit of Work pattern if:

1. **Multiple DbContexts**: When we introduce separate contexts (e.g., read/write separation)
2. **Complex transactions**: When most operations require multi-repository transactions
3. **Team confusion**: When developers consistently mismanage transactions
4. **Coordination issues**: When coordinating multiple data sources (DbContext + external APIs)

**Create ADR-006** if we decide to add Unit of Work pattern later.

## Related Decisions

- Builds on ADR-002: Repository Pattern (repositories expose save methods)
- See: `/docs/architecture/patterns/transaction-management.md` for detailed examples

## References

- [Martin Fowler - Unit of Work Pattern](https://martinfowler.com/eaaCatalog/unitOfWork.html)
- [EF Core DbContext as Unit of Work](https://learn.microsoft.com/en-us/ef/core/saving/)
- [Repository and Unit of Work Debate](https://www.thereformedprogrammer.net/is-the-repository-pattern-useful-with-entity-framework-core/)

---

**Note**: This decision is accepted. We are NOT using explicit Unit of Work pattern currently.
