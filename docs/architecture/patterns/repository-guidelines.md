# Repository Pattern Guidelines

**Last Updated**: 2025-11-29

This guide provides implementation details and best practices for the Repository Pattern in the Set List Application.

**See also**: [ADR-002: Repository Pattern](../decisions/ADR-002-repository-pattern.md)

## Overview

Repositories abstract data access from the service layer, providing a clean interface for CRUD operations and queries. This keeps our application layer independent of Entity Framework Core and allows for easier testing and database swapping.

## Repository Structure

### Generic Base Interface

```csharp
// Application/Interfaces/IRepository.cs
public interface IRepository<T> where T : class
{
    // Query operations
    Task<T?> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();

    // Command operations
    Task<T> AddAsync(T entity);
    Task<T> UpdateAsync(T entity);
    Task DeleteAsync(T entity);

    // Persistence
    Task SaveChangesAsync();
    Task<IDbContextTransaction> BeginTransactionAsync();
}
```

### Entity-Specific Interfaces

```csharp
// Application/Interfaces/ISongRepository.cs
public interface ISongRepository : IRepository<Song>
{
    // Organization-scoped queries
    Task<IEnumerable<Song>> GetByOrganizationIdAsync(Guid organizationId);
    Task<Song?> GetByIdAndOrganizationAsync(Guid id, Guid organizationId);

    // Specific queries
    Task<IEnumerable<Song>> SearchByTitleAsync(string title, Guid organizationId);
    Task<IEnumerable<Song>> GetByArtistAsync(string artist, Guid organizationId);
    Task<bool> ExistsAsync(Guid id, Guid organizationId);
}
```

### Generic Base Implementation

```csharp
// Infrastructure/Repositories/Repository.cs
public class Repository<T> : IRepository<T> where T : class
{
    protected readonly ApplicationDbContext _context;
    protected readonly DbSet<T> _dbSet;

    public Repository(ApplicationDbContext context)
    {
        _context = context;
        _dbSet = context.Set<T>();
    }

    public virtual async Task<T?> GetByIdAsync(Guid id)
    {
        return await _dbSet.FindAsync(id);
    }

    public virtual async Task<IEnumerable<T>> GetAllAsync()
    {
        return await _dbSet.ToListAsync();
    }

    public virtual async Task<T> AddAsync(T entity)
    {
        await _dbSet.AddAsync(entity);
        return entity;
    }

    public virtual async Task<T> UpdateAsync(T entity)
    {
        _dbSet.Update(entity);
        return entity;
    }

    public virtual async Task DeleteAsync(T entity)
    {
        _dbSet.Remove(entity);
    }

    public async Task SaveChangesAsync()
    {
        await _context.SaveChangesAsync();
    }

    public async Task<IDbContextTransaction> BeginTransactionAsync()
    {
        return await _context.Database.BeginTransactionAsync();
    }
}
```

### Entity-Specific Implementation

```csharp
// Infrastructure/Repositories/SongRepository.cs
public class SongRepository : Repository<Song>, ISongRepository
{
    public SongRepository(ApplicationDbContext context) : base(context)
    {
    }

    public async Task<IEnumerable<Song>> GetByOrganizationIdAsync(Guid organizationId)
    {
        return await _dbSet
            .Where(s => s.OrganizationId == organizationId)
            .OrderBy(s => s.Title)
            .ToListAsync();
    }

    public async Task<Song?> GetByIdAndOrganizationAsync(Guid id, Guid organizationId)
    {
        return await _dbSet
            .Where(s => s.Id == id && s.OrganizationId == organizationId)
            .FirstOrDefaultAsync();
    }

    public async Task<IEnumerable<Song>> SearchByTitleAsync(string title, Guid organizationId)
    {
        return await _dbSet
            .Where(s => s.OrganizationId == organizationId &&
                        s.Title.Contains(title))
            .OrderBy(s => s.Title)
            .ToListAsync();
    }

    public async Task<IEnumerable<Song>> GetByArtistAsync(string artist, Guid organizationId)
    {
        return await _dbSet
            .Where(s => s.OrganizationId == organizationId &&
                        s.Artist == artist)
            .OrderBy(s => s.Title)
            .ToListAsync();
    }

    public async Task<bool> ExistsAsync(Guid id, Guid organizationId)
    {
        return await _dbSet
            .AnyAsync(s => s.Id == id && s.OrganizationId == organizationId);
    }
}
```

## Best Practices

### DO: Return Materialized Results

```csharp
// ✅ GOOD: Returns materialized list
public async Task<IEnumerable<Song>> GetByOrganizationIdAsync(Guid organizationId)
{
    return await _dbSet
        .Where(s => s.OrganizationId == organizationId)
        .ToListAsync(); // Materialized
}
```

### DON'T: Expose IQueryable

```csharp
// ❌ BAD: Leaks EF Core to service layer
public IQueryable<Song> GetSongs()
{
    return _dbSet.AsQueryable(); // Leaks infrastructure concerns
}

// Why bad?
// - Service layer can see EF Core
// - Makes it hard to swap database technology
// - Violates repository abstraction
```

### DO: Create Specific Query Methods

```csharp
// ✅ GOOD: Specific, named query methods
public async Task<IEnumerable<Song>> GetRecentSongsAsync(Guid organizationId, int count)
{
    return await _dbSet
        .Where(s => s.OrganizationId == organizationId)
        .OrderByDescending(s => s.CreatedAt)
        .Take(count)
        .ToListAsync();
}

public async Task<IEnumerable<Song>> GetSongsByGenreAsync(string genre, Guid organizationId)
{
    return await _dbSet
        .Where(s => s.OrganizationId == organizationId && s.Genre == genre)
        .ToListAsync();
}
```

### DON'T: Create Generic Expression-Based Finders

```csharp
// ❌ BAD: Generic expression-based query
public async Task<IEnumerable<T>> FindAsync(Expression<Func<T, bool>> predicate)
{
    return await _dbSet.Where(predicate).ToListAsync();
    // Why bad? This is just exposing IQueryable with extra steps
}
```

### DO: Always Filter by OrganizationId

```csharp
// ✅ GOOD: All queries include organization scope
public async Task<Song?> GetByIdAndOrganizationAsync(Guid id, Guid organizationId)
{
    return await _dbSet
        .Where(s => s.Id == id && s.OrganizationId == organizationId)
        .FirstOrDefaultAsync();
}

// Even for exists checks
public async Task<bool> ExistsAsync(Guid id, Guid organizationId)
{
    return await _dbSet
        .AnyAsync(s => s.Id == id && s.OrganizationId == organizationId);
}
```

### DO: Use Include for Related Data

```csharp
// ✅ GOOD: Include related entities when needed
public async Task<SetList?> GetSetListWithSongsAsync(Guid id, Guid organizationId)
{
    return await _context.SetLists
        .Where(sl => sl.Id == id && sl.OrganizationId == organizationId)
        .Include(sl => sl.SetListSongs)
            .ThenInclude(sls => sls.Song)
        .FirstOrDefaultAsync();
}
```

### DO: Use Async/Await Consistently

```csharp
// ✅ GOOD: Consistent async patterns
public async Task<Song> AddAsync(Song song)
{
    await _dbSet.AddAsync(song);
    return song;
}

// Note: We don't call SaveChangesAsync in Add/Update/Delete
// The service layer controls when to save
```

## When to Create a Repository

### Create repositories for:

✅ **Aggregate Roots**:
- Song, SetList, Gig, Venue, Organization

✅ **Entities queried independently**:
- If you need to query SetListSong independently, create a repository

### Don't create repositories for:

❌ **DTOs**: They're not entities

❌ **Value Objects**: They're part of entities

❌ **Junction tables only accessed through parents**:
- If SetListSong is only accessed via SetList, don't create repository
- Exception: If querying independently, create one

## Complex Queries

### Approach 1: Add Method to Repository (Preferred)

```csharp
// ISongRepository.cs
public interface ISongRepository : IRepository<Song>
{
    Task<IEnumerable<Song>> SearchSongsAsync(
        string? title,
        string? artist,
        string? genre,
        Guid organizationId);
}

// SongRepository.cs
public async Task<IEnumerable<Song>> SearchSongsAsync(
    string? title,
    string? artist,
    string? genre,
    Guid organizationId)
{
    var query = _dbSet.Where(s => s.OrganizationId == organizationId);

    if (!string.IsNullOrWhiteSpace(title))
        query = query.Where(s => s.Title.Contains(title));

    if (!string.IsNullOrWhiteSpace(artist))
        query = query.Where(s => s.Artist.Contains(artist));

    if (!string.IsNullOrWhiteSpace(genre))
        query = query.Where(s => s.Genre == genre);

    return await query.OrderBy(s => s.Title).ToListAsync();
}
```

### Approach 2: Multiple Simple Methods

```csharp
// Break complex query into multiple methods
public async Task<IEnumerable<Song>> GetByTitleAsync(string title, Guid orgId);
public async Task<IEnumerable<Song>> GetByArtistAsync(string artist, Guid orgId);
public async Task<IEnumerable<Song>> GetByGenreAsync(string genre, Guid orgId);
```

### Approach 3: Consider CQRS (Future)

If queries become very complex or performance-sensitive:
- Separate read models from write models
- Use Dapper or raw SQL for complex queries
- See Roadmap Phase 4 for details

## Dependency Injection Setup

```csharp
// Program.cs
public static class DependencyInjection
{
    public static IServiceCollection AddRepositories(
        this IServiceCollection services)
    {
        // DbContext (scoped - one per request)
        services.AddDbContext<ApplicationDbContext>(options =>
            options.UseNpgsql(connectionString));

        // Repositories (scoped - share same DbContext instance)
        services.AddScoped<ISongRepository, SongRepository>();
        services.AddScoped<ISetListRepository, SetListRepository>();
        services.AddScoped<ISetListSongRepository, SetListSongRepository>();
        services.AddScoped<IGigRepository, GigRepository>();
        services.AddScoped<IVenueRepository, VenueRepository>();
        services.AddScoped<IOrganizationRepository, OrganizationRepository>();

        return services;
    }
}
```

**Key point**: All repositories in a request share the same DbContext instance, enabling transactions to work across repositories.

## Testing Repositories

### Unit Testing with In-Memory Database

```csharp
public class SongRepositoryTests
{
    private ApplicationDbContext GetInMemoryContext()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: Guid.NewGuid().ToString())
            .Options;

        return new ApplicationDbContext(options);
    }

    [Fact]
    public async Task GetByOrganizationIdAsync_ReturnsOnlyOrgSongs()
    {
        // Arrange
        var context = GetInMemoryContext();
        var repository = new SongRepository(context);

        var org1Id = Guid.NewGuid();
        var org2Id = Guid.NewGuid();

        await repository.AddAsync(new Song { OrganizationId = org1Id, Title = "Song 1" });
        await repository.AddAsync(new Song { OrganizationId = org2Id, Title = "Song 2" });
        await repository.SaveChangesAsync();

        // Act
        var results = await repository.GetByOrganizationIdAsync(org1Id);

        // Assert
        Assert.Single(results);
        Assert.Equal("Song 1", results.First().Title);
    }
}
```

### Integration Testing

```csharp
// Use real database (TestContainers for PostgreSQL)
public class SongRepositoryIntegrationTests : IClassFixture<DatabaseFixture>
{
    private readonly DatabaseFixture _fixture;

    public SongRepositoryIntegrationTests(DatabaseFixture fixture)
    {
        _fixture = fixture;
    }

    [Fact]
    public async Task AddAsync_PersistsToDatabase()
    {
        // Test against real PostgreSQL instance
        // Verify EF Core configuration works correctly
    }
}
```

## Common Patterns

### Pattern: Get or Create

```csharp
public async Task<Organization> GetOrCreatePersonalOrganizationAsync(Guid userId)
{
    var org = await _dbSet
        .FirstOrDefaultAsync(o => o.OwnerId == userId && o.IsPersonal);

    if (org == null)
    {
        org = new Organization
        {
            Name = "Personal Organization",
            IsPersonal = true,
            OwnerId = userId
        };
        await AddAsync(org);
        await SaveChangesAsync();
    }

    return org;
}
```

### Pattern: Soft Delete

```csharp
public async Task SoftDeleteAsync(Guid id, Guid organizationId)
{
    var entity = await GetByIdAndOrganizationAsync(id, organizationId);
    if (entity == null)
        throw new NotFoundException();

    entity.IsDeleted = true;
    entity.DeletedAt = DateTime.UtcNow;

    await UpdateAsync(entity);
    await SaveChangesAsync();
}

public async Task<IEnumerable<Song>> GetActiveByOrganizationIdAsync(Guid organizationId)
{
    return await _dbSet
        .Where(s => s.OrganizationId == organizationId && !s.IsDeleted)
        .ToListAsync();
}
```

## Related Documents

- [ADR-002: Repository Pattern](../decisions/ADR-002-repository-pattern.md) - Why we chose this pattern
- [ADR-005: No Unit of Work](../decisions/ADR-005-no-unit-of-work.md) - Transaction coordination
- [Transaction Management](transaction-management.md) - How to handle transactions
- [Current Stack](../current-stack.md) - Overall architecture

---

**Remember**: Repositories are about data access abstraction, not business logic. Keep business rules in the service layer.
