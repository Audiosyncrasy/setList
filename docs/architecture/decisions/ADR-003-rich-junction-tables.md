# ADR-003: Rich Junction Tables for Many-to-Many Relationships

**Status**: Accepted
**Date**: 2024-11-29
**Deciders**: Software Architect

## Context

The application has several many-to-many relationships that require additional metadata:

- **SetList ↔ Song**: Need ordering (song position in set) and notes
- **Gig ↔ SetList**: Need ordering (which set is played first/second) and notes

Entity Framework Core supports automatic many-to-many relationships with shadow properties, but we need explicit control over the junction table properties.

**Requirements**:
- Store ordering/position in relationships
- Store optional metadata (notes, custom fields)
- Query junction tables independently
- Maintain data integrity

## Decision

Create explicit entity classes for junction tables: `SetListSong` and `GigSetList`. Configure these as entities with their own properties, not simple shadow tables.

**Example**:
```csharp
public class SetListSong
{
    public Guid SetListId { get; set; }
    public SetList SetList { get; set; }

    public Guid SongId { get; set; }
    public Song Song { get; set; }

    public int Order { get; set; }  // Position in set list
    public string? Notes { get; set; }  // Performance notes
}
```

## Alternatives Considered

### Option 1: EF Core Automatic Many-to-Many
**Description**: Use EF Core's automatic many-to-many with shadow properties.

**Pros**:
- ✅ Less code, EF Core handles everything
- ✅ Simpler configuration
- ✅ Cleaner navigation properties

**Cons**:
- ❌ Cannot add Order or Notes properties
- ❌ Cannot query junction table directly
- ❌ Limited control over relationship data
- ❌ Doesn't meet requirements

**Verdict**: Rejected - doesn't support ordering

### Option 2: Separate Tracking Entities
**Description**: Keep shadow many-to-many, add separate entities for tracking order/notes.

**Example**:
```csharp
SetList.Songs (many-to-many via shadow table)
SetListSongMetadata (separate table with Order, Notes)
```

**Pros**:
- ✅ Separates relationship from metadata
- ✅ Cleaner navigation properties

**Cons**:
- ❌ Over-complicates the model
- ❌ Two sources of truth for relationships
- ❌ Complex to keep in sync
- ❌ More queries needed to get full picture

**Verdict**: Rejected - unnecessary complexity

### Option 3: Rich Junction Tables (CHOSEN)
**Description**: Explicit entity classes with full control over properties.

**Pros**:
- ✅ Full control over junction table properties (Order, Notes)
- ✅ Can query junction tables directly
- ✅ Can add validation and business logic to relationships
- ✅ Single source of truth
- ✅ Explicit and clear in code

**Cons**:
- ❌ More entity classes to maintain
- ❌ More complex Fluent API configuration
- ❌ Slightly more verbose navigation

## Consequences

### Positive Consequences
- ✅ **Ordering support**: Songs in set lists have explicit order
- ✅ **Metadata storage**: Can store notes, custom properties
- ✅ **Queryability**: Can query junction tables independently
- ✅ **Business logic**: Can add validation to junction entities
- ✅ **Clarity**: Explicit entities make relationships obvious
- ✅ **Extensibility**: Easy to add more properties later

### Negative Consequences
- ❌ **More entities**: SetListSong and GigSetList entities to maintain
- ❌ **Complex configuration**: Need explicit Fluent API setup
- ❌ **Verbose navigation**: `setList.SetListSongs.Select(sls => sls.Song)` instead of `setList.Songs`
- ❌ **More mapping**: Need to map junction entities to DTOs

### Risks and Concerns
- ⚠️ **Order management**: Need to handle re-ordering logic carefully
- ⚠️ **Gaps in ordering**: What happens when songs are deleted?
- ⚠️ **Concurrent edits**: Multiple users editing order simultaneously

## Implementation Notes

### Entity Configuration

```csharp
public class SetListSong
{
    public Guid SetListId { get; set; }
    public SetList SetList { get; set; } = null!;

    public Guid SongId { get; set; }
    public Song Song { get; set; } = null!;

    public int Order { get; set; }
    public string? Notes { get; set; }
    public DateTime AddedAt { get; set; }
}

// Fluent API Configuration
modelBuilder.Entity<SetListSong>()
    .HasKey(sls => new { sls.SetListId, sls.SongId });

modelBuilder.Entity<SetListSong>()
    .HasOne(sls => sls.SetList)
    .WithMany(sl => sl.SetListSongs)
    .HasForeignKey(sls => sls.SetListId)
    .OnDelete(DeleteBehavior.Cascade);

modelBuilder.Entity<SetListSong>()
    .HasOne(sls => sls.Song)
    .WithMany(s => s.SetListSongs)
    .HasForeignKey(sls => sls.SongId)
    .OnDelete(DeleteBehavior.Cascade);

modelBuilder.Entity<SetListSong>()
    .HasIndex(sls => new { sls.SetListId, sls.Order })
    .IsUnique(); // Prevent duplicate orders in same set list
```

### Navigation Properties

```csharp
public class SetList
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;

    // Navigation to junction table
    public ICollection<SetListSong> SetListSongs { get; set; } = new List<SetListSong>();
}

public class Song
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;

    // Navigation to junction table
    public ICollection<SetListSong> SetListSongs { get; set; } = new List<SetListSong>();
}
```

### Querying Ordered Songs

```csharp
// Get songs in order
var songs = await _context.SetListSongs
    .Where(sls => sls.SetListId == setListId)
    .OrderBy(sls => sls.Order)
    .Include(sls => sls.Song)
    .Select(sls => sls.Song)
    .ToListAsync();

// Get with metadata
var songsWithMetadata = await _context.SetListSongs
    .Where(sls => sls.SetListId == setListId)
    .OrderBy(sls => sls.Order)
    .Include(sls => sls.Song)
    .ToListAsync();
```

### Order Management Strategy

**Approach**: Use integer ordering (1, 2, 3, ...)

**Re-ordering logic**:
```csharp
// When moving song from position 2 to position 5:
// 1. Decrement orders 3-5 by 1
// 2. Set moved song to position 5

// When inserting song at position 3:
// 1. Increment orders >= 3 by 1
// 2. Insert new song at position 3
```

**Alternative for future**: Consider using linked list or fractional ordering if performance issues arise.

## Related Decisions

- Impacts: Repository pattern (need SetListSongRepository for complex queries)
- Impacts: DTO strategy (need to flatten junction data in responses)

## References

- [EF Core Many-to-Many Relationships](https://learn.microsoft.com/en-us/ef/core/modeling/relationships/many-to-many)
- [Martin Fowler - Association Table Mapping](https://www.martinfowler.com/eaaCatalog/associationTableMapping.html)

---

**Note**: This decision is accepted. SetListSong and GigSetList entities exist in domain model.
