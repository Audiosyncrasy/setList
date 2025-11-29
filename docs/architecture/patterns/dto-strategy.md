# DTO Strategy

**Last Updated**: 2025-11-29

This guide outlines the Data Transfer Object (DTO) strategy for the Set List Application, explaining when to create DTOs, how to structure them, and how to map between entities and DTOs.

## Why Use DTOs?

### Problems with Using Entities Directly in APIs

❌ **Exposes database schema** to API consumers
❌ **Tight coupling** between domain model and API contracts
❌ **Can't evolve independently** (schema change = breaking API change)
❌ **Over-posting attacks** (clients can set properties they shouldn't)
❌ **Navigation properties** cause circular reference issues during serialization
❌ **Internal details leak** (audit fields, soft delete flags, etc.)

### Benefits of DTOs

✅ **API Contract Independence**: Change database schema without breaking API
✅ **Security**: Only expose what clients need
✅ **Flexibility**: Different representations for different use cases
✅ **Versioning**: Support multiple API versions with same entities
✅ **Clarity**: Explicit contracts for requests and responses

## DTO Naming Conventions

### Request DTOs (Input)

```csharp
CreateSongDto     // For POST requests (creating new)
UpdateSongDto     // For PUT/PATCH requests (updating existing)
SearchSongsDto    // For complex query parameters
```

### Response DTOs (Output)

```csharp
SongDto           // Standard read representation
SongSummaryDto    // Lighter version for lists
SongDetailDto     // Detailed version with related data
```

### Suffix Guidelines

- **`Dto`**: General data transfer object
- **`CreateDto`**: Input for creation
- **`UpdateDto`**: Input for updates
- **`SummaryDto`**: Lightweight version (for lists)
- **`DetailDto`**: Full version with related entities

## DTO Structure Patterns

### Pattern 1: Basic Entity DTO

```csharp
// Domain Entity
public class Song
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Artist { get; set; } = string.Empty;
    public string? Album { get; set; }
    public int? DurationSeconds { get; set; }
    public Guid OrganizationId { get; set; }
    public Organization Organization { get; set; } = null!;
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
    public ICollection<SetListSong> SetListSongs { get; set; } = new List<SetListSong>();
}

// Response DTO
public class SongDto
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Artist { get; set; } = string.Empty;
    public string? Album { get; set; }
    public int? DurationSeconds { get; set; }

    // Note: No OrganizationId (implicit from user context)
    // Note: No navigation properties
    // Note: No audit fields (CreatedAt, UpdatedAt)
}

// Create DTO
public class CreateSongDto
{
    [Required]
    [StringLength(200)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(200)]
    public string Artist { get; set; } = string.Empty;

    [StringLength(200)]
    public string? Album { get; set; }

    [Range(1, 7200)] // Max 2 hours
    public int? DurationSeconds { get; set; }

    // Note: No Id (server generates)
    // Note: No OrganizationId (from authenticated user)
}

// Update DTO
public class UpdateSongDto
{
    [Required]
    [StringLength(200)]
    public string Title { get; set; } = string.Empty;

    [Required]
    [StringLength(200)]
    public string Artist { get; set; } = string.Empty;

    [StringLength(200)]
    public string? Album { get; set; }

    [Range(1, 7200)]
    public int? DurationSeconds { get; set; }

    // Note: Id comes from route parameter
}
```

### Pattern 2: Summary vs Detail DTOs

```csharp
// Summary DTO - for lists
public class SetListSummaryDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public int SongCount { get; set; }
    public int? TotalDurationSeconds { get; set; }
    public DateTime CreatedAt { get; set; }
}

// Detail DTO - for single item with related data
public class SetListDetailDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public int? TotalDurationSeconds { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }

    // Related data included
    public List<SetListSongDto> Songs { get; set; } = new();
}

// Nested DTO for songs in set list
public class SetListSongDto
{
    public Guid SongId { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Artist { get; set; } = string.Empty;
    public int Order { get; set; }
    public string? Notes { get; set; }
}
```

### Pattern 3: Flattening Junction Tables

```csharp
// Domain has junction entity
public class SetListSong
{
    public Guid SetListId { get; set; }
    public SetList SetList { get; set; } = null!;
    public Guid SongId { get; set; }
    public Song Song { get; set; } = null!;
    public int Order { get; set; }
    public string? Notes { get; set; }
}

// DTO flattens the junction table data
public class SetListWithSongsDto
{
    public Guid Id { get; set; }
    public string Name { get; set; } = string.Empty;

    // Flatten junction table into simple list
    public List<SongInSetListDto> Songs { get; set; } = new();
}

public class SongInSetListDto
{
    // Song properties
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Artist { get; set; } = string.Empty;

    // Junction table properties
    public int Order { get; set; }
    public string? Notes { get; set; }
}
```

### Pattern 4: Create DTOs with Related Data

```csharp
// Create set list with songs in one request
public class CreateSetListDto
{
    [Required]
    [StringLength(200)]
    public string Name { get; set; } = string.Empty;

    [StringLength(1000)]
    public string? Description { get; set; }

    // List of song IDs with ordering
    public List<SetListSongInputDto> Songs { get; set; } = new();
}

public class SetListSongInputDto
{
    [Required]
    public Guid SongId { get; set; }

    [Required]
    [Range(1, 999)]
    public int Order { get; set; }

    [StringLength(500)]
    public string? Notes { get; set; }
}
```

## Mapping Between Entities and DTOs

### Manual Mapping (Simple)

```csharp
// Entity to DTO
public static SongDto MapToDto(Song song)
{
    return new SongDto
    {
        Id = song.Id,
        Title = song.Title,
        Artist = song.Artist,
        Album = song.Album,
        DurationSeconds = song.DurationSeconds
    };
}

// DTO to Entity
public static Song MapToEntity(CreateSongDto dto, Guid organizationId)
{
    return new Song
    {
        Id = Guid.NewGuid(),
        Title = dto.Title,
        Artist = dto.Artist,
        Album = dto.Album,
        DurationSeconds = dto.DurationSeconds,
        OrganizationId = organizationId,
        CreatedAt = DateTime.UtcNow
    };
}

// Update entity from DTO
public static void MapToEntity(UpdateSongDto dto, Song entity)
{
    entity.Title = dto.Title;
    entity.Artist = dto.Artist;
    entity.Album = dto.Album;
    entity.DurationSeconds = dto.DurationSeconds;
    entity.UpdatedAt = DateTime.UtcNow;
}
```

### Extension Methods (Recommended)

```csharp
// Application/Extensions/SongExtensions.cs
public static class SongExtensions
{
    public static SongDto ToDto(this Song song)
    {
        return new SongDto
        {
            Id = song.Id,
            Title = song.Title,
            Artist = song.Artist,
            Album = song.Album,
            DurationSeconds = song.DurationSeconds
        };
    }

    public static Song ToEntity(this CreateSongDto dto, Guid organizationId)
    {
        return new Song
        {
            Id = Guid.NewGuid(),
            Title = dto.Title,
            Artist = dto.Artist,
            Album = dto.Album,
            DurationSeconds = dto.DurationSeconds,
            OrganizationId = organizationId,
            CreatedAt = DateTime.UtcNow
        };
    }

    public static void UpdateEntity(this UpdateSongDto dto, Song entity)
    {
        entity.Title = dto.Title;
        entity.Artist = dto.Artist;
        entity.Album = dto.Album;
        entity.DurationSeconds = dto.DurationSeconds;
        entity.UpdatedAt = DateTime.UtcNow;
    }
}

// Usage in service
var song = await _repository.GetByIdAsync(id);
return song.ToDto();
```

### AutoMapper (Future Option)

```csharp
// If mapping becomes complex, consider AutoMapper
// Install: dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection

// Profile
public class MappingProfile : Profile
{
    public MappingProfile()
    {
        CreateMap<Song, SongDto>();
        CreateMap<CreateSongDto, Song>()
            .ForMember(dest => dest.Id, opt => opt.Ignore())
            .ForMember(dest => dest.CreatedAt, opt => opt.MapFrom(_ => DateTime.UtcNow));
    }
}

// Usage
var songDto = _mapper.Map<SongDto>(song);
```

**Current recommendation**: Use manual mapping or extension methods. Only add AutoMapper if mapping becomes very complex.

## Service Layer Usage

```csharp
public class SongService : ISongService
{
    private readonly ISongRepository _repository;

    public async Task<SongDto> GetSongAsync(Guid id, Guid organizationId)
    {
        var song = await _repository.GetByIdAndOrganizationAsync(id, organizationId);

        if (song == null)
            throw new NotFoundException("Song not found");

        return song.ToDto(); // Extension method
    }

    public async Task<SongDto> CreateSongAsync(CreateSongDto dto, Guid organizationId)
    {
        var song = dto.ToEntity(organizationId); // Extension method

        await _repository.AddAsync(song);
        await _repository.SaveChangesAsync();

        return song.ToDto();
    }

    public async Task<SongDto> UpdateSongAsync(Guid id, UpdateSongDto dto, Guid organizationId)
    {
        var song = await _repository.GetByIdAndOrganizationAsync(id, organizationId);

        if (song == null)
            throw new NotFoundException("Song not found");

        dto.UpdateEntity(song); // Extension method

        await _repository.UpdateAsync(song);
        await _repository.SaveChangesAsync();

        return song.ToDto();
    }

    public async Task<IEnumerable<SongDto>> GetSongsAsync(Guid organizationId)
    {
        var songs = await _repository.GetByOrganizationIdAsync(organizationId);
        return songs.Select(s => s.ToDto());
    }
}
```

## Controller Layer Usage

```csharp
[ApiController]
[Route("api/[controller]")]
public class SongsController : ControllerBase
{
    private readonly ISongService _songService;

    public SongsController(ISongService songService)
    {
        _songService = songService;
    }

    [HttpGet]
    public async Task<ActionResult<IEnumerable<SongDto>>> GetSongs()
    {
        var organizationId = User.GetOrganizationId(); // From auth
        var songs = await _songService.GetSongsAsync(organizationId);
        return Ok(songs);
    }

    [HttpGet("{id}")]
    public async Task<ActionResult<SongDto>> GetSong(Guid id)
    {
        var organizationId = User.GetOrganizationId();
        var song = await _songService.GetSongAsync(id, organizationId);
        return Ok(song);
    }

    [HttpPost]
    public async Task<ActionResult<SongDto>> CreateSong([FromBody] CreateSongDto dto)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var organizationId = User.GetOrganizationId();
        var song = await _songService.CreateSongAsync(dto, organizationId);

        return CreatedAtAction(
            nameof(GetSong),
            new { id = song.Id },
            song);
    }

    [HttpPut("{id}")]
    public async Task<ActionResult<SongDto>> UpdateSong(
        Guid id,
        [FromBody] UpdateSongDto dto)
    {
        if (!ModelState.IsValid)
            return BadRequest(ModelState);

        var organizationId = User.GetOrganizationId();
        var song = await _songService.UpdateSongAsync(id, dto, organizationId);

        return Ok(song);
    }
}
```

## Validation

### Data Annotations (Simple)

```csharp
public class CreateSongDto
{
    [Required(ErrorMessage = "Title is required")]
    [StringLength(200, ErrorMessage = "Title cannot exceed 200 characters")]
    public string Title { get; set; } = string.Empty;

    [Required(ErrorMessage = "Artist is required")]
    [StringLength(200, ErrorMessage = "Artist cannot exceed 200 characters")]
    public string Artist { get; set; } = string.Empty;

    [StringLength(200)]
    public string? Album { get; set; }

    [Range(1, 7200, ErrorMessage = "Duration must be between 1 and 7200 seconds")]
    public int? DurationSeconds { get; set; }
}
```

### FluentValidation (Future Option)

```csharp
// If validation becomes complex, consider FluentValidation
public class CreateSongDtoValidator : AbstractValidator<CreateSongDto>
{
    public CreateSongDtoValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty()
            .MaximumLength(200);

        RuleFor(x => x.Artist)
            .NotEmpty()
            .MaximumLength(200);

        RuleFor(x => x.DurationSeconds)
            .InclusiveBetween(1, 7200)
            .When(x => x.DurationSeconds.HasValue);
    }
}
```

## Best Practices

### DO:

✅ **Create separate DTOs** for Create, Update, and Response
✅ **Use data annotations** for validation
✅ **Keep DTOs flat** when possible
✅ **Map in service layer**, not controllers or repositories
✅ **Use meaningful names** (SongDto, not SongViewModel or SongModel)
✅ **Include only necessary properties**

### DON'T:

❌ **Return entities** directly from controllers
❌ **Accept entities** as input to controllers
❌ **Put business logic** in DTOs
❌ **Reuse DTOs** across incompatible use cases
❌ **Include navigation properties** in DTOs
❌ **Expose OrganizationId** in DTOs (it's implicit from user context)

## DTO Location

```
SetListApp.Application/
  DTOs/
    Songs/
      SongDto.cs
      CreateSongDto.cs
      UpdateSongDto.cs
      SongSummaryDto.cs
    SetLists/
      SetListDto.cs
      SetListDetailDto.cs
      CreateSetListDto.cs
      UpdateSetListDto.cs
      SetListSongDto.cs
  Extensions/
    SongExtensions.cs
    SetListExtensions.cs
```

## Related Documents

- [Current Stack](../current-stack.md) - Overall architecture
- [Repository Guidelines](repository-guidelines.md) - Data access patterns
- [Transaction Management](transaction-management.md) - Service layer coordination

---

**Remember**: DTOs are about API contracts, not business logic. Keep them simple and focused on data transfer.
