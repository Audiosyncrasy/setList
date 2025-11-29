# ADR-004: Deferred Authentication (Phase 2)

**Status**: Accepted
**Date**: 2024-11-29
**Deciders**: Software Architect

## Context

The application requires user authentication eventually, but we're building this as a learning project with multiple architectural concerns to tackle (Clean Architecture, repository pattern, domain modeling, etc.).

**Competing priorities**:
- Want to learn authentication/authorization properly
- Need to validate core domain model and CRUD first
- Authentication adds significant complexity
- Want to iterate quickly on core features

**Question**: Should we implement authentication from day one or defer it?

## Decision

Defer authentication to Phase 2. Build core CRUD functionality first with a hardcoded OrganizationId for testing. Implement ASP.NET Core Identity and JWT authentication after core domain is validated.

**Temporary approach**:
```csharp
// Phase 1: Hardcode for testing
var hardcodedOrgId = Guid.Parse("...");
```

**Phase 2 migration**:
```csharp
// Extract from authenticated user
var organizationId = User.GetOrganizationId();
```

## Alternatives Considered

### Option 1: Implement Auth From Day One
**Description**: Add ASP.NET Core Identity, JWT, registration/login before building CRUD.

**Pros**:
- ✅ No need to remove hardcoded values later
- ✅ Can test as real users from start
- ✅ More realistic MVP
- ✅ Security built-in from day one

**Cons**:
- ❌ Slower initial progress
- ❌ Need to learn auth AND domain modeling simultaneously
- ❌ Can't test APIs easily without auth tokens
- ❌ Premature optimization (might change domain model)
- ❌ Adds complexity before validating core features

### Option 2: Deferred Authentication (CHOSEN)
**Description**: Build CRUD first, add auth in Phase 2.

**Pros**:
- ✅ Faster initial progress
- ✅ Can focus on domain modeling separately from auth
- ✅ Easy to test APIs without auth complexity
- ✅ Learn incrementally (domain → auth → collaboration)
- ✅ Can validate core features before adding security layer
- ✅ Organization-first design makes migration seamless

**Cons**:
- ❌ Need to hardcode OrganizationId temporarily
- ❌ Need to remember to wire up auth later
- ❌ APIs are insecure until Phase 2
- ❌ Can't deploy to production until Phase 2

### Option 3: Mock Authentication
**Description**: Create fake authentication middleware that simulates auth without real implementation.

**Pros**:
- ✅ Can test with "authentication" from day one
- ✅ Practice auth flow without full implementation

**Cons**:
- ❌ Still need to build real auth later
- ❌ Mock auth is throwaway code
- ❌ False sense of security
- ❌ Extra work for minimal benefit

## Consequences

### Positive Consequences
- ✅ **Learning focus**: Can focus on one complex topic at a time
- ✅ **Fast iteration**: Quick CRUD development without auth overhead
- ✅ **Easy testing**: cURL/Postman testing without token management
- ✅ **Flexible refactoring**: Can change domain model easily before auth is wired
- ✅ **Incremental complexity**: Add auth after validating core features

### Negative Consequences
- ❌ **Hardcoded OrganizationId**: Temporary hack that must be removed
- ❌ **Not production ready**: Can't deploy until Phase 2
- ❌ **Testing gap**: Not testing with real auth scenarios
- ❌ **Future work**: Need to wire auth throughout application later

### Risks and Concerns
- ⚠️ **Forgetting to secure endpoints**: Must remember to add [Authorize] attributes
- ⚠️ **Hardcoded values in code**: Risk of committing test GUIDs
- ⚠️ **False assumptions**: Might design APIs that don't work well with auth
- ⚠️ **Deployment temptation**: Must NOT deploy Phase 1 publicly

## Implementation Notes

### Phase 1: Current Approach (Temporary)

```csharp
// In controllers or services - TEMPORARY
private readonly Guid _hardcodedOrgId = Guid.Parse("00000000-0000-0000-0000-000000000001");

[HttpGet]
public async Task<ActionResult<IEnumerable<SongDto>>> GetSongs()
{
    var songs = await _songService.GetSongsAsync(_hardcodedOrgId);
    return Ok(songs);
}
```

**Testing during Phase 1**:
- Create a seed organization with known GUID
- Use this GUID in all API tests
- Document that this is temporary

### Phase 2: Migration Path

**Step 1**: Add ASP.NET Core Identity to Infrastructure
```bash
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

**Step 2**: Create ApplicationUser
```csharp
public class ApplicationUser : IdentityUser<Guid>
{
    public Guid PersonalOrganizationId { get; set; }
    public Organization PersonalOrganization { get; set; } = null!;
}
```

**Step 3**: Update DbContext
```csharp
public class ApplicationDbContext : IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>
{
    // Existing DbSets...
}
```

**Step 4**: Add Authentication Middleware
```csharp
// Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { /* JWT config */ });

app.UseAuthentication();
app.UseAuthorization();
```

**Step 5**: Create Auth Endpoints
- POST /api/auth/register
- POST /api/auth/login
- POST /api/auth/refresh

**Step 6**: Extract User Context in Controllers
```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class SongsController : ControllerBase
{
    [HttpGet]
    public async Task<ActionResult<IEnumerable<SongDto>>> GetSongs()
    {
        // Extract OrganizationId from authenticated user
        var organizationId = User.GetOrganizationId();
        var songs = await _songService.GetSongsAsync(organizationId);
        return Ok(songs);
    }
}

// Extension method
public static class ClaimsPrincipalExtensions
{
    public static Guid GetOrganizationId(this ClaimsPrincipal user)
    {
        var orgIdClaim = user.FindFirst("OrganizationId")?.Value;
        return Guid.Parse(orgIdClaim!);
    }
}
```

**Step 7**: Remove All Hardcoded Values
- Search codebase for hardcoded GUIDs
- Replace with User.GetOrganizationId()
- Add [Authorize] to all controllers
- Update tests to use auth tokens

### Checklist for Phase 2 Migration

- [ ] Install Identity packages
- [ ] Create ApplicationUser entity
- [ ] Update DbContext to IdentityDbContext
- [ ] Add authentication middleware
- [ ] Create registration endpoint
- [ ] Create login endpoint
- [ ] Create JWT token generation service
- [ ] Implement refresh token strategy
- [ ] Create user claims (include OrganizationId)
- [ ] Add [Authorize] to all controllers
- [ ] Replace hardcoded OrganizationId with User.GetOrganizationId()
- [ ] Update all tests to use authentication
- [ ] Test registration flow
- [ ] Test login flow
- [ ] Test authorized endpoints
- [ ] Test unauthorized access (should get 401)

## Related Decisions

- Enabled by ADR-001: Organization-First Design (OrganizationId already in schema)
- Enables: Phase 3 Collaboration Features (users can join organizations)
- See: `/docs/architecture/roadmap.md` for Phase 2 details

## References

- [ASP.NET Core Identity Documentation](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity)
- [JWT Authentication in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/jwt-authn)

---

**Note**: This decision is accepted. Currently in Phase 1 with hardcoded OrganizationId.
