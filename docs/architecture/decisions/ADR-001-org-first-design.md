# ADR-001: Organization-First Design (Multi-Tenancy)

**Status**: Accepted
**Date**: 2024-11-29
**Deciders**: Software Architect

## Context

The Set List Application needs to support individual users initially (MVP), but we want to add band/organization collaboration features in the future. We need to decide how to structure data ownership to avoid painful migrations later.

**Requirements**:
- Support single-user usage for MVP
- Enable future collaboration without schema migration
- Keep MVP simple and focused
- Avoid over-engineering

**Constraints**:
- Solo developer/small team
- Learning/portfolio project
- Want to demonstrate architectural foresight

## Decision

Implement Organization entity from day one. Every user gets a personal Organization automatically created. All resources (SetLists, Songs, Gigs, Venues) belong to an Organization, not directly to a User.

**Data Model**:
```
User 1:1 Organization (personal)
Organization 1:N SetList
Organization 1:N Song
Organization 1:N Gig
Organization 1:N Venue
```

## Alternatives Considered

### Option 1: User-Owned Resources (Simpler)
**Description**: Resources belong directly to Users. Add Organizations later when needed.

**Pros**:
- ✅ Simpler initial implementation
- ✅ Fewer entities to manage
- ✅ More intuitive for single-user case

**Cons**:
- ❌ Requires schema migration when adding collaboration
- ❌ Need to migrate all existing data
- ❌ Two different code paths (user-owned vs org-owned)
- ❌ Risky migration for production systems

### Option 2: Full Multi-Tenancy Infrastructure
**Description**: Implement complete multi-tenancy with memberships, invitations, roles from day one.

**Pros**:
- ✅ No future migration needed
- ✅ Complete feature set immediately

**Cons**:
- ❌ Massive over-engineering for MVP
- ❌ Slows down initial development significantly
- ❌ Adds complexity before validating core features
- ❌ Violates YAGNI (You Aren't Gonna Need It) principle

### Option 3: Organization-First Design (CHOSEN)
**Description**: Add Organization entity but minimal collaboration infrastructure.

**Pros**:
- ✅ Zero schema changes when adding collaboration
- ✅ Proven pattern (Slack, GitHub, Notion all do this)
- ✅ Simple now, expandable later
- ✅ Demonstrates architectural foresight

**Cons**:
- ❌ Slightly more complex queries (one extra join)
- ❌ Need to explain why Organizations exist in single-user MVP
- ❌ One extra entity to manage

## Consequences

### Positive Consequences
- ✅ **Future-proof**: When Phase 3 adds collaboration, only need to add OrganizationMembership
- ✅ **No migration**: Existing data already structured correctly
- ✅ **Proven pattern**: Following successful products like Slack, GitHub
- ✅ **Clean boundaries**: Clear data ownership model from start
- ✅ **Portfolio value**: Demonstrates thinking ahead

### Negative Consequences
- ❌ **Slight complexity**: All queries must include OrganizationId
- ❌ **Extra join**: One more join in most queries
- ❌ **Conceptual overhead**: Need to explain "personal organization" concept

### Risks and Concerns
- ⚠️ **Temporary hardcoding**: Will hardcode OrganizationId until Phase 2 (authentication)
- ⚠️ **May not need it**: If collaboration never happens, slight over-engineering
- ⚠️ **Developer confusion**: Team members may question why Organizations exist initially

## Implementation Notes

### Phase 1 (MVP - Current)
```csharp
// Auto-create personal organization on user signup
var organization = new Organization
{
    Name = $"{user.Username}'s Organization",
    IsPersonal = true,
    OwnerId = user.Id
};

// Temporarily hardcode for testing
Guid hardcodedOrgId = Guid.Parse("...");
```

### Phase 2 (Authentication)
- Link User to their personal Organization
- Extract OrganizationId from authenticated user context
- Remove hardcoded values

### Phase 3 (Collaboration)
```csharp
// Add membership entity
public class OrganizationMembership
{
    public Guid UserId { get; set; }
    public Guid OrganizationId { get; set; }
    public Role Role { get; set; } // Owner, Admin, Member
}

// Users can now belong to multiple organizations
// IsPersonal flag distinguishes personal orgs from shared ones
```

### Query Pattern
All queries must scope to OrganizationId:
```csharp
var setLists = await _context.SetLists
    .Where(sl => sl.OrganizationId == organizationId)
    .ToListAsync();
```

## Related Decisions

- Related to ADR-004: Deferred Authentication (explains why hardcoding is temporary)
- Foundation for Phase 3: Collaboration Features (see roadmap.md)

## References

- [How Slack handles workspaces](https://slack.engineering/)
- [GitHub's organization model](https://docs.github.com/en/organizations)
- Multi-tenant architecture patterns

---

**Note**: This decision is accepted and implemented. The Organization entity exists in the domain model.
