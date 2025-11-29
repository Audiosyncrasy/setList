# Transaction Management

**Last Updated**: 2025-11-29

This guide explains how to manage transactions in the Set List Application, including when to use explicit transactions, how to coordinate multiple repositories, and best practices for maintaining data consistency.

**See also**: [ADR-005: No Unit of Work Pattern](../decisions/ADR-005-no-unit-of-work.md)

## Overview

We use Entity Framework Core's `DbContext` as our implicit Unit of Work. Repositories expose `SaveChangesAsync()` and `BeginTransactionAsync()` methods for the service layer to control transaction boundaries.

**Key Principle**: Transactions are managed in the **Service Layer**, not in repositories or controllers.

## Transaction Patterns

### Pattern 1: Simple Single-Repository Operations

For simple CRUD operations on a single entity, call `SaveChangesAsync()` directly after the operation.

```csharp
public class SongService : ISongService
{
    private readonly ISongRepository _songRepository;

    public async Task<SongDto> CreateSongAsync(CreateSongDto dto, Guid organizationId)
    {
        // Simple operation: create one entity
        var song = dto.ToEntity(organizationId);

        await _songRepository.AddAsync(song);
        await _songRepository.SaveChangesAsync(); // Single save

        return song.ToDto();
    }

    public async Task<SongDto> UpdateSongAsync(Guid id, UpdateSongDto dto, Guid organizationId)
    {
        var song = await _songRepository.GetByIdAndOrganizationAsync(id, organizationId);

        if (song == null)
            throw new NotFoundException("Song not found");

        dto.UpdateEntity(song);

        await _songRepository.UpdateAsync(song);
        await _songRepository.SaveChangesAsync(); // Single save

        return song.ToDto();
    }

    public async Task DeleteSongAsync(Guid id, Guid organizationId)
    {
        var song = await _songRepository.GetByIdAndOrganizationAsync(id, organizationId);

        if (song == null)
            throw new NotFoundException("Song not found");

        await _songRepository.DeleteAsync(song);
        await _songRepository.SaveChangesAsync(); // Single save
    }
}
```

**When to use**:
- ✅ Single entity CRUD operations
- ✅ Independent operations
- ✅ No complex business rules requiring multiple steps

### Pattern 2: Multiple Operations Without Transaction

When operations can succeed independently, you can use multiple saves.

```csharp
public class SetListService
{
    private readonly ISetListRepository _setListRepository;
    private readonly ISetListSongRepository _setListSongRepository;

    public async Task<SetListDetailDto> CreateSetListWithSongsAsync(
        CreateSetListDto dto,
        Guid organizationId)
    {
        // Create the set list first
        var setList = new SetList
        {
            Id = Guid.NewGuid(),
            Name = dto.Name,
            Description = dto.Description,
            OrganizationId = organizationId,
            CreatedAt = DateTime.UtcNow
        };

        await _setListRepository.AddAsync(setList);
        await _setListRepository.SaveChangesAsync(); // First save

        // Add songs to set list
        foreach (var songInput in dto.Songs)
        {
            var setListSong = new SetListSong
            {
                SetListId = setList.Id,
                SongId = songInput.SongId,
                Order = songInput.Order,
                Notes = songInput.Notes
            };

            await _setListSongRepository.AddAsync(setListSong);
        }

        await _setListSongRepository.SaveChangesAsync(); // Second save

        // Retrieve full set list with songs for response
        var fullSetList = await _setListRepository.GetSetListWithSongsAsync(
            setList.Id,
            organizationId);

        return fullSetList.ToDetailDto();
    }
}
```

**When to use**:
- ✅ Operations that can partially succeed
- ✅ Parent-child relationships where parent must exist first
- ✅ When eventual consistency is acceptable

**Trade-off**: If the second save fails, the set list exists without songs. This may be acceptable depending on requirements.

### Pattern 3: Explicit Transaction (Atomic Operations)

When multiple operations must succeed or fail together, use explicit transactions.

```csharp
public class SetListService
{
    private readonly ISetListRepository _setListRepository;
    private readonly ISetListSongRepository _setListSongRepository;

    public async Task<SetListDetailDto> CreateSetListWithSongsAsync(
        CreateSetListDto dto,
        Guid organizationId)
    {
        // Begin explicit transaction
        using var transaction = await _setListRepository.BeginTransactionAsync();

        try
        {
            // Step 1: Create set list
            var setList = new SetList
            {
                Id = Guid.NewGuid(),
                Name = dto.Name,
                Description = dto.Description,
                OrganizationId = organizationId,
                CreatedAt = DateTime.UtcNow
            };

            await _setListRepository.AddAsync(setList);
            await _setListRepository.SaveChangesAsync();

            // Step 2: Add songs
            foreach (var songInput in dto.Songs)
            {
                var setListSong = new SetListSong
                {
                    SetListId = setList.Id,
                    SongId = songInput.SongId,
                    Order = songInput.Order,
                    Notes = songInput.Notes
                };

                await _setListSongRepository.AddAsync(setListSong);
            }

            await _setListSongRepository.SaveChangesAsync();

            // Commit transaction - all succeeded
            await transaction.CommitAsync();

            // Retrieve full set list for response
            var fullSetList = await _setListRepository.GetSetListWithSongsAsync(
                setList.Id,
                organizationId);

            return fullSetList.ToDetailDto();
        }
        catch (Exception)
        {
            // Rollback on any error
            await transaction.RollbackAsync();
            throw; // Re-throw to let controller handle
        }
    }
}
```

**When to use**:
- ✅ Multiple operations that must be atomic (all-or-nothing)
- ✅ Complex business rules spanning multiple entities
- ✅ Data integrity is critical
- ✅ Rollback is needed if later steps fail

### Pattern 4: Batch Operations with Transaction

For operations affecting many entities, use transactions to ensure consistency.

```csharp
public class SetListService
{
    private readonly ISetListRepository _setListRepository;
    private readonly ISetListSongRepository _setListSongRepository;

    public async Task ReorderSongsAsync(
        Guid setListId,
        List<ReorderSongDto> newOrder,
        Guid organizationId)
    {
        using var transaction = await _setListRepository.BeginTransactionAsync();

        try
        {
            // Verify set list exists and belongs to organization
            var setList = await _setListRepository.GetByIdAndOrganizationAsync(
                setListId,
                organizationId);

            if (setList == null)
                throw new NotFoundException("Set list not found");

            // Get existing songs
            var existingSongs = await _setListSongRepository
                .GetBySetListIdAsync(setListId);

            // Delete all existing orderings
            foreach (var existingSong in existingSongs)
            {
                await _setListSongRepository.DeleteAsync(existingSong);
            }
            await _setListSongRepository.SaveChangesAsync();

            // Add new orderings
            foreach (var song in newOrder)
            {
                var setListSong = new SetListSong
                {
                    SetListId = setListId,
                    SongId = song.SongId,
                    Order = song.Order
                };

                await _setListSongRepository.AddAsync(setListSong);
            }
            await _setListSongRepository.SaveChangesAsync();

            // Commit transaction
            await transaction.CommitAsync();
        }
        catch (Exception)
        {
            await transaction.RollbackAsync();
            throw;
        }
    }
}
```

**When to use**:
- ✅ Batch updates or deletions
- ✅ Reordering operations
- ✅ Bulk data operations

## Decision Tree: When to Use Transactions

```
┌─────────────────────────────────────┐
│ Is this a single entity operation?  │
└────────────┬────────────────────────┘
             │
     Yes ────┴──── No
      │              │
      │              ▼
      │      ┌──────────────────────────────────┐
      │      │ Can operations succeed partially? │
      │      └─────────┬────────────────────────┘
      │                │
      │        Yes ────┴──── No
      │         │              │
      ▼         ▼              ▼
  Simple     Multiple     Explicit
   Save       Saves     Transaction
```

**Simple Save**: Single entity CRUD
**Multiple Saves**: Independent operations, eventual consistency OK
**Explicit Transaction**: Atomic operations, strict consistency required

## Cross-Repository Coordination

### Shared DbContext

All repositories in a single request share the same `DbContext` instance. This is critical for transactions to work.

```csharp
// Program.cs - Dependency Injection
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseNpgsql(connectionString));

// Repositories are SCOPED - share same DbContext per request
builder.Services.AddScoped<ISongRepository, SongRepository>();
builder.Services.AddScoped<ISetListRepository, SetListRepository>();
builder.Services.AddScoped<ISetListSongRepository, SetListSongRepository>();

// Services are SCOPED
builder.Services.AddScoped<ISongService, SongService>();
builder.Services.AddScoped<ISetListService, SetListService>();
```

**Key**: All repositories injected into a service share the same `DbContext`, so transactions work across repositories.

### Calling BeginTransaction

```csharp
// Call BeginTransactionAsync on ANY repository
// It starts a transaction on the shared DbContext

// These are equivalent:
using var transaction = await _setListRepository.BeginTransactionAsync();
using var transaction = await _songRepository.BeginTransactionAsync();

// Both affect the same DbContext
```

## Error Handling

### Pattern: Try-Catch with Rollback

```csharp
public async Task<SetListDto> CreateComplexSetListAsync(
    CreateSetListDto dto,
    Guid organizationId)
{
    using var transaction = await _setListRepository.BeginTransactionAsync();

    try
    {
        // Multiple operations...
        // ...

        await transaction.CommitAsync();
        return result;
    }
    catch (DbUpdateException ex)
    {
        await transaction.RollbackAsync();
        _logger.LogError(ex, "Database error creating set list");
        throw new DataException("Failed to create set list", ex);
    }
    catch (ValidationException ex)
    {
        await transaction.RollbackAsync();
        _logger.LogWarning(ex, "Validation failed");
        throw; // Re-throw validation exception
    }
    catch (Exception ex)
    {
        await transaction.RollbackAsync();
        _logger.LogError(ex, "Unexpected error creating set list");
        throw;
    }
}
```

### Pattern: Using Declaration (Automatic Disposal)

```csharp
public async Task<SetListDto> CreateSetListAsync(CreateSetListDto dto, Guid organizationId)
{
    // Using declaration - transaction auto-disposed at end of method
    using var transaction = await _setListRepository.BeginTransactionAsync();

    try
    {
        // Operations...

        await transaction.CommitAsync();
        return result;
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
    // Transaction.Dispose() called automatically here
}
```

## Validation Before Transactions

Validate business rules BEFORE starting expensive transactions.

```csharp
public async Task<SetListDto> CreateSetListWithSongsAsync(
    CreateSetListDto dto,
    Guid organizationId)
{
    // ✅ VALIDATE FIRST - before transaction
    foreach (var songInput in dto.Songs)
    {
        var songExists = await _songRepository.ExistsAsync(
            songInput.SongId,
            organizationId);

        if (!songExists)
            throw new ValidationException($"Song {songInput.SongId} not found");
    }

    // Check for duplicate orders
    var duplicateOrders = dto.Songs
        .GroupBy(s => s.Order)
        .Where(g => g.Count() > 1)
        .Any();

    if (duplicateOrders)
        throw new ValidationException("Duplicate song orders are not allowed");

    // NOW start transaction - after validation
    using var transaction = await _setListRepository.BeginTransactionAsync();

    try
    {
        // Actual data operations...

        await transaction.CommitAsync();
        return result;
    }
    catch
    {
        await transaction.RollbackAsync();
        throw;
    }
}
```

**Why**: Database transactions hold locks. Validate early to avoid holding locks during validation failures.

## Performance Considerations

### Avoid Long-Running Transactions

```csharp
// ❌ BAD: Transaction held during external API call
using var transaction = await _repository.BeginTransactionAsync();
try
{
    var entity = await _repository.AddAsync(new Entity());
    await _repository.SaveChangesAsync();

    // BAD: External call inside transaction
    await _externalApiClient.NotifyAsync(entity);

    await transaction.CommitAsync();
}
catch { await transaction.RollbackAsync(); throw; }

// ✅ GOOD: External call after transaction
using var transaction = await _repository.BeginTransactionAsync();
try
{
    var entity = await _repository.AddAsync(new Entity());
    await _repository.SaveChangesAsync();
    await transaction.CommitAsync();
}
catch { await transaction.RollbackAsync(); throw; }

// External call AFTER transaction
await _externalApiClient.NotifyAsync(entity);
```

### Batch Operations

```csharp
// ✅ GOOD: Add all, then save once
foreach (var item in items)
{
    await _repository.AddAsync(item);
}
await _repository.SaveChangesAsync(); // Single save

// ❌ BAD: Save after each add
foreach (var item in items)
{
    await _repository.AddAsync(item);
    await _repository.SaveChangesAsync(); // Multiple saves
}
```

## Testing Transactions

### Unit Test: Verify Rollback

```csharp
[Fact]
public async Task CreateSetListWithSongs_RollsBackOnFailure()
{
    // Arrange
    var context = GetInMemoryContext();
    var setListRepo = new SetListRepository(context);
    var songRepo = new SetListSongRepository(context);
    var service = new SetListService(setListRepo, songRepo);

    var dto = new CreateSetListDto
    {
        Name = "Test Set",
        Songs = new List<SetListSongInputDto>
        {
            new() { SongId = Guid.NewGuid(), Order = 1 } // Invalid song ID
        }
    };

    // Act & Assert
    await Assert.ThrowsAsync<NotFoundException>(async () =>
        await service.CreateSetListWithSongsAsync(dto, Guid.NewGuid()));

    // Verify rollback - no set list should exist
    var setLists = await setListRepo.GetAllAsync();
    Assert.Empty(setLists);
}
```

### Integration Test: Verify Transaction Isolation

```csharp
[Fact]
public async Task Transactions_AreIsolated()
{
    // Test that uncommitted transaction changes aren't visible to other contexts
    // Requires real database, not in-memory
}
```

## Common Patterns

### Pattern: Idempotent Operations

```csharp
public async Task AddSongToSetListAsync(
    Guid setListId,
    Guid songId,
    int order,
    Guid organizationId)
{
    // Check if already exists (idempotent)
    var existing = await _setListSongRepository
        .GetBySetListAndSongAsync(setListId, songId);

    if (existing != null)
    {
        // Already exists, update order
        existing.Order = order;
        await _setListSongRepository.UpdateAsync(existing);
    }
    else
    {
        // Doesn't exist, create new
        var setListSong = new SetListSong
        {
            SetListId = setListId,
            SongId = songId,
            Order = order
        };
        await _setListSongRepository.AddAsync(setListSong);
    }

    await _setListSongRepository.SaveChangesAsync();
}
```

### Pattern: Compensating Actions

```csharp
public async Task ProcessGigAsync(Guid gigId, Guid organizationId)
{
    Gig? createdGig = null;
    GigSetList? createdGigSetList = null;

    try
    {
        // Step 1
        createdGig = await CreateGigAsync(...);

        // Step 2
        createdGigSetList = await AddSetListToGigAsync(...);

        // Step 3 - external service
        await _externalService.NotifyAsync(...);
    }
    catch (Exception ex)
    {
        // Compensate: undo what was done
        if (createdGigSetList != null)
            await _gigSetListRepository.DeleteAsync(createdGigSetList);

        if (createdGig != null)
            await _gigRepository.DeleteAsync(createdGig);

        await _gigRepository.SaveChangesAsync();

        _logger.LogError(ex, "Failed to process gig, compensating actions applied");
        throw;
    }
}
```

## Best Practices Summary

### DO:

✅ **Manage transactions in service layer**
✅ **Validate before starting transactions**
✅ **Use explicit transactions for atomic operations**
✅ **Commit or rollback explicitly**
✅ **Log transaction failures**
✅ **Keep transactions short**
✅ **Batch operations when possible**

### DON'T:

❌ **Start transactions in repositories or controllers**
❌ **Hold transactions during external API calls**
❌ **Nest transactions unnecessarily**
❌ **Forget to handle errors**
❌ **Use transactions for simple single-entity operations**
❌ **Save after every operation in a loop**

## Related Documents

- [ADR-005: No Unit of Work Pattern](../decisions/ADR-005-no-unit-of-work.md) - Why we chose this approach
- [ADR-002: Repository Pattern](../decisions/ADR-002-repository-pattern.md) - Repository implementation
- [Repository Guidelines](repository-guidelines.md) - Data access patterns
- [Current Stack](../current-stack.md) - Overall architecture

---

**Remember**: Transactions are about data consistency. Use them when you need all-or-nothing guarantees, but keep them as short as possible.
