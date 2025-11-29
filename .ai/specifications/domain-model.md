# Domain Model - Set List Application

**Last Updated:** 2025-11-29
**Status:** Design Review Complete

## Overview

The Set List Application is a multi-tenant system where users can manage their music-related resources (songs, set lists, gigs, and venues) within the context of Organizations. This design supports both individual users and future band/group collaboration.

## Core Principles

1. **Organization-Based Ownership**: All resources are owned by Organizations, not individual Users
2. **Multi-Tenancy Ready**: Users can belong to multiple Organizations
3. **Reusability**: SetLists can be reused across multiple Gigs
4. **Ordering Matters**: Songs within SetLists and SetLists within Gigs have specific ordering (1-indexed, gaps allowed)
5. **Context-Specific Metadata**: Junction tables capture gig-specific and set-specific notes
6. **Soft Deletes**: Core entities support soft deletion to preserve referential integrity
7. **Audit Trail**: All entities track who created/updated them and when
8. **Optimistic Concurrency**: RowVersion prevents conflicting concurrent updates

## Entities

### Organization
Represents a workspace for managing music resources. Can be a personal workspace or a shared band/group.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `Name` (string, required) - e.g., "John's Personal Workspace", "The Rock Stars"
- `Type` (OrganizationType enum, required) - Personal or Band
- `CreatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `UpdatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `CreatedBy` (Guid, required) - Foreign key to User
- `UpdatedBy` (Guid, required) - Foreign key to User
- `IsDeleted` (bool, required) - Default false
- `DeletedAt` (DateTime?, nullable) - UTC timestamp when soft-deleted
- `RowVersion` (byte[]) - For optimistic concurrency control

**Relationships:**
- Has many `Users` (members) - many-to-many through `OrganizationUser`
- Owns many `Songs`
- Owns many `SetLists`
- Owns many `Gigs`
- Owns many `Venues`

**Defaults:**
- `Name` defaults to "{UserName}'s Workspace" when auto-created
- `Type` defaults to `OrganizationType.Personal` for auto-created organizations
- `CreatedAt` and `UpdatedAt` auto-populate on creation

**Notes:**
- For MVP: Auto-create a personal Organization for each new user
- Future: Allow users to create shared Organizations and invite members

---

### User
Represents an individual user of the application.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `Email` (string, required)
- `UserName` (string, required)
- Standard Identity properties will be added in Phase 2

**Relationships:**
- Belongs to many `Organizations` - many-to-many through `OrganizationUser`

**Notes:**
- Authentication deferred to Phase 2
- Will extend ASP.NET Core `IdentityUser<Guid>` (customized to use Guid)
- No soft delete on User (use Identity framework's built-in mechanisms)
- No audit fields on User (Identity framework handles this)

---

### Song
Represents a musical song in the organization's library.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `OrganizationId` (Guid, required) - Foreign key
- `Title` (string, required)
- `Artist` (string, optional)
- `Duration` (TimeSpan, optional) - Song length
- `Key` (MusicalKey enum, optional) - Musical key (e.g., C, Am, Fs)
- `Tempo` (int, optional) - BPM
- `Notes` (string, optional) - General notes about the song
- `CreatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `UpdatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `CreatedBy` (Guid, required) - Foreign key to User
- `UpdatedBy` (Guid, required) - Foreign key to User
- `IsDeleted` (bool, required) - Default false
- `DeletedAt` (DateTime?, nullable) - UTC timestamp when soft-deleted
- `RowVersion` (byte[]) - For optimistic concurrency control

**Relationships:**
- Belongs to one `Organization`
- Appears in many `SetLists` through `SetListSong` junction table

**Uniqueness Constraints:**
- None - duplicate Title+Artist combinations are allowed within an Organization

**Notes:**
- Songs can appear multiple times in the same SetList (e.g., encore performances)
- Key enum stores canonical values; frontend can display in various formats (verbose, scientific, short)

---

### SetList
Represents an ordered collection of songs for performance.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `OrganizationId` (Guid, required) - Foreign key
- `Name` (string, required) - e.g., "Summer Tour 2024", "Acoustic Set"
- `Notes` (string, optional) - General notes about this set list
- `CreatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `UpdatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `CreatedBy` (Guid, required) - Foreign key to User
- `UpdatedBy` (Guid, required) - Foreign key to User
- `IsDeleted` (bool, required) - Default false
- `DeletedAt` (DateTime?, nullable) - UTC timestamp when soft-deleted
- `RowVersion` (byte[]) - For optimistic concurrency control

**Relationships:**
- Belongs to one `Organization`
- Contains many `Songs` through `SetListSong` junction table
- Used in many `Gigs` through `GigSetList` junction table

**Notes:**
- SetLists are reusable across multiple Gigs
- The same SetList can be performed on different dates

---

### SetListSong (Junction Table with Properties)
Links Songs to SetLists with ordering and context.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `SetListId` (Guid, required) - Foreign key
- `SongId` (Guid, required) - Foreign key
- `Order` (int, required) - Position in the set list (1-indexed, gaps allowed)
- `Notes` (string, optional) - Song-specific notes for this set list (e.g., "key change to D", "extended solo", "skip verse 2")

**Relationships:**
- Belongs to one `SetList`
- Belongs to one `Song`

**Uniqueness Constraints:**
- Unique constraint on `(SetListId, Order)` - prevents duplicate order positions within a SetList
- The same Song can appear multiple times in a SetList (different Order values)

**Notes:**
- Order is 1-indexed and allows gaps for easier reordering (e.g., 1, 2, 5, 10)
- Notes are specific to this song in this particular set list
- No soft delete needed - junction table entries are deleted when parent is soft-deleted

---

### Gig
Represents a scheduled performance/show.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `OrganizationId` (Guid, required) - Foreign key
- `VenueId` (Guid, required) - Foreign key
- `Name` (string, required) - e.g., "New Year's Eve Show", "Joe's Bar Weekly Gig"
- `Date` (DateTime, required) - When the gig takes place (date + time), stored as UTC
- `TimeZoneId` (string, optional) - IANA timezone identifier (e.g., "America/New_York", "Europe/London")
- `Notes` (string, optional) - General notes about this gig
- `CreatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `UpdatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `CreatedBy` (Guid, required) - Foreign key to User
- `UpdatedBy` (Guid, required) - Foreign key to User
- `IsDeleted` (bool, required) - Default false
- `DeletedAt` (DateTime?, nullable) - UTC timestamp when soft-deleted
- `RowVersion` (byte[]) - For optimistic concurrency control

**Relationships:**
- Belongs to one `Organization`
- Takes place at one `Venue`
- Has many `SetLists` through `GigSetList` junction table

**Notes:**
- Date is what differentiates using the same SetList at multiple gigs
- Multiple SetLists at one gig supports "acoustic set then electric set" scenarios
- TimeZoneId enables proper display in local time for touring bands (use .NET TimeZoneInfo)

---

### GigSetList (Junction Table with Properties)
Links SetLists to Gigs with ordering and gig-specific context.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `GigId` (Guid, required) - Foreign key
- `SetListId` (Guid, required) - Foreign key
- `Order` (int, required) - Which set is performed first, second, etc. (1-indexed, gaps allowed)
- `Notes` (string, optional) - Gig-specific notes about this set list (e.g., "shorter version for this venue", "skip last 2 songs")

**Relationships:**
- Belongs to one `Gig`
- Belongs to one `SetList`

**Uniqueness Constraints:**
- Unique constraint on `(GigId, Order)` - prevents duplicate order positions within a Gig
- The same SetList can appear multiple times in a Gig (different Order values)

**Notes:**
- Order is 1-indexed and allows gaps for easier reordering
- Notes are specific to this set list at this particular gig
- Allows reusing the same SetList but adapting it per gig
- No soft delete needed - junction table entries are deleted when parent is soft-deleted

---

### Venue
Represents a physical location where gigs take place.

**Properties:**
- `Id` (Guid) - Primary key (sequential GUID)
- `OrganizationId` (Guid, required) - Foreign key
- `Name` (string, required) - e.g., "The Blue Note", "Madison Square Garden"
- `Address` (string, optional)
- `City` (string, optional)
- `State` (string, optional)
- `PostalCode` (string, optional)
- `Country` (string, optional)
- `Capacity` (int, optional) - Venue size
- `Notes` (string, optional)
- `CreatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `UpdatedAt` (DateTime, required) - Auto-populated, stored as UTC
- `CreatedBy` (Guid, required) - Foreign key to User
- `UpdatedBy` (Guid, required) - Foreign key to User
- `IsDeleted` (bool, required) - Default false
- `DeletedAt` (DateTime?, nullable) - UTC timestamp when soft-deleted
- `RowVersion` (byte[]) - For optimistic concurrency control

**Relationships:**
- Belongs to one `Organization`
- Hosts many `Gigs`

**Notes:**
- For MVP: Venues are Organization-owned (may result in duplicates across organizations)
- Future: Shared venue database with linking/claiming capabilities to reduce duplication

---

### OrganizationUser (Junction Table)
Links Users to Organizations for multi-tenancy support.

**Properties:**
- `OrganizationId` (Guid, required) - Foreign key
- `UserId` (Guid, required) - Foreign key
- `JoinedAt` (DateTime, required) - Auto-populated, stored as UTC

**Relationships:**
- Belongs to one `Organization`
- Belongs to one `User`

**Uniqueness Constraints:**
- Composite primary key: `(OrganizationId, UserId)` - prevents duplicate memberships

**Notes:**
- For MVP: No roles (just membership tracking)
- Future: Add `Role` enum (Owner, Admin, Member, ReadOnly) and `InvitedBy` (Guid FK to User)
- No soft delete needed - users can simply leave organizations

---

## Entity Relationship Diagram (Text Format)

```
Organization (1) ──< OrganizationUser >──< Users (M)  [many-to-many]
    │
    ├──< Songs (M)                                     [one-to-many]
    │       │
    │       └──< SetListSong >──< SetLists (M)        [many-to-many with properties]
    │
    ├──< SetLists (M)                                  [one-to-many]
    │       │
    │       └──< GigSetList >──< Gigs (M)             [many-to-many with properties]
    │
    ├──< Gigs (M)                                      [one-to-many]
    │       │
    │       └──> Venue (1)                             [many-to-one]
    │
    └──< Venues (M)                                    [one-to-many]
```

---

## Enumerations

### OrganizationType
Defines the type of organization workspace.

**Values:**
- `Personal` (0) - Individual user's personal workspace
- `Band` (1) - Shared band/group workspace

**Notes:**
- Default is `Personal` for auto-created organizations
- Future: May add `Enterprise`, `Festival`, etc.

---

### MusicalKey
Defines musical keys in canonical form for storage.

**Values (Examples):**
- Major keys: `C`, `Cs`, `D`, `Ds`, `E`, `F`, `Fs`, `G`, `Gs`, `A`, `As`, `B`
- Minor keys: `Cm`, `Csm`, `Dm`, `Dsm`, `Em`, `Fm`, `Fsm`, `Gm`, `Gsm`, `Am`, `Asm`, `Bm`

**Display Format Examples:**
- Scientific: `C`, `C#`, `D`, `D#` (sharps), `Db`, `Eb` (flats)
- Verbose: `C Major`, `C# Major`, `D minor`, `D# minor`
- Short: `Cmaj`, `C#maj`, `Dmin`, `D#min`

**Notes:**
- Stored as canonical enum values (e.g., `Cs`, `Am`)
- Frontend handles display format preferences
- Future: Add support for flats vs sharps preference

---

## Key Design Decisions

### 1. Organization-First Design
**Decision:** Implement Organizations from day one, even though MVP is single-user.

**Rationale:**
- Prevents painful schema migration when adding band collaboration
- Common pattern used by Slack, GitHub, Notion
- Each user gets a "personal workspace" Organization automatically
- Future band features = just allow joining/creating shared Organizations

**Trade-offs:**
- Slight extra complexity upfront
- One additional join in most queries
- Cleaner long-term architecture

---

### 2. Rich Junction Tables
**Decision:** Use junction tables with additional properties (SetListSong, GigSetList) instead of simple many-to-many.

**Rationale:**
- Songs must be ordered within SetLists
- SetLists must be ordered within Gigs
- Need gig-specific and set-specific notes
- EF Core requires explicit entity classes for these

**Implementation:**
- Create full entity classes (not just Fluent API configuration)
- Can query junction tables directly
- Enables validation and business logic on relationships

---

### 3. SetList Reusability
**Decision:** Allow the same SetList to be used at multiple Gigs via GigSetList junction table.

**Rationale:**
- Bands often perform the same set multiple times
- Date is stored on Gig, not SetList
- GigSetList.Notes allows customization per performance
- Avoids duplication of SetList data

**Alternative Considered:** Clone SetLists per Gig - rejected due to data duplication

---

### 4. Deferred Authentication
**Decision:** Build core CRUD functionality first, add authentication in Phase 2.

**Rationale:**
- Reduces initial complexity
- Faster iteration on domain model
- Can test APIs without auth overhead
- UserId/OrganizationId foreign keys already in place for future wiring

---

### 5. Sequential GUIDs as Primary Keys
**Decision:** Use sequential GUIDs for all primary keys.

**Rationale:**
- Better for distributed systems and offline scenarios
- Prevents enumeration attacks
- Sequential aspect maintains index performance (avoids page splits)
- Consistent key strategy across all entities
- User.Id uses `IdentityUser<Guid>` for consistency

**Implementation:**
- Use `Guid.CreateVersion7()` or database-generated sequential GUIDs
- All foreign keys are also Guid type

---

### 6. Soft Delete Pattern
**Decision:** Implement soft deletes on core entities (Organization, Song, SetList, Gig, Venue).

**Rationale:**
- Preserves referential integrity and historical data
- Prevents accidental data loss
- Allows "undo" functionality
- Junction tables (SetListSong, GigSetList, OrganizationUser) use hard deletes

**Implementation:**
- `IsDeleted` (bool) and `DeletedAt` (DateTime?) on all core entities
- Global query filters to exclude soft-deleted entities by default
- Cascade rules prevent deletion if child references exist

---

### 7. Audit Trail and Concurrency
**Decision:** Track creation/modification metadata and implement optimistic concurrency.

**Rationale:**
- Accountability in shared Organizations
- Troubleshooting and change history
- Prevents conflicting concurrent updates

**Implementation:**
- `CreatedAt`, `UpdatedAt`, `CreatedBy`, `UpdatedBy` on all core entities
- `RowVersion` (byte[]) for optimistic concurrency control
- EF Core's `[Timestamp]` attribute handles RowVersion automatically

---

### 8. Junction Table Structure
**Decision:** Use dedicated Id (Guid) as primary key for SetListSong and GigSetList, with unique constraints on order.

**Rationale:**
- Allows songs/setlists to appear multiple times (e.g., encore performances)
- Unique constraint on `(SetListId, Order)` prevents duplicate positions
- Simpler to query and reference than composite keys
- More flexible for future enhancements

**Implementation:**
- `Id` (Guid) as PK for SetListSong and GigSetList
- Unique index on `(SetListId, Order)` and `(GigId, Order)`
- Composite PK for OrganizationUser (no duplication needed)

---

## Database Technology

- **Primary:** PostgreSQL
- **ORM:** Entity Framework Core 8.0
- **Migration Strategy:** Code-first with EF migrations
- **Decoupling:** Repository pattern to abstract data access

---

## Delete Rules and Cascade Behavior

To protect referential integrity, the following delete rules are enforced:

### Restrict Deletes (Prevent if Children Exist)
- **Organization** → Cannot delete if has Songs, SetLists, Gigs, or Venues
- **Song** → Cannot delete if appears in any SetList (via SetListSong)
- **SetList** → Cannot delete if used in any Gig (via GigSetList)
- **Venue** → Cannot delete if has Gigs
- **User** → Cannot delete if is CreatedBy/UpdatedBy on any entity (handle via Identity framework)

### Cascade Deletes (Safe Cleanup)
- **SetList** deleted → CASCADE delete all SetListSong entries
- **Gig** deleted → CASCADE delete all GigSetList entries
- **Organization** deleted → CASCADE delete OrganizationUser memberships

### Implementation Notes
- Soft deletes check the `IsDeleted` flag before cascading
- EF Core `DeleteBehavior.Restrict` enforces prevent rules
- EF Core `DeleteBehavior.Cascade` handles safe cleanup
- Application layer should provide friendly error messages when delete is prevented
- Future: Consider adding "force delete" with dependency tree visualization for admins

---

## Future Considerations

1. **User Roles within Organizations:** Owner, Admin, Member, View-Only (OrganizationUser.Role)
2. **Venue Sharing:** Shared venue database to reduce duplication across organizations
3. **Set List Templates:** Common set structures to clone
4. **Song Metadata:** Lyrics, chords, attachments (PDF charts)
5. **Performance Tracking:** Actual vs. planned set lists, audience feedback, setlist versions
6. **Sharing:** Public set lists, set list discovery
7. **Mobile Optimization:** Offline access during performances
8. **Musical Key Display:** User preference for sharps vs flats, verbose vs scientific notation

---

## Change Log

### 2025-11-29: Design Review and Specification Refinement
- **Primary Keys:** Finalized sequential GUIDs for all entities
- **Junction Tables:** Clarified SetListSong and GigSetList use Id (Guid) as PK with unique constraints on Order
- **Soft Deletes:** Added IsDeleted/DeletedAt to all core entities
- **Audit Trail:** Added CreatedBy, UpdatedBy, CreatedAt, UpdatedAt to all core entities
- **Concurrency:** Added RowVersion for optimistic concurrency control
- **Enumerations:** Defined OrganizationType and MusicalKey enums
- **Delete Rules:** Specified cascade behavior (Restrict for core entities, Cascade for junction cleanup)
- **User Identity:** Confirmed use of IdentityUser<Guid> for consistency
- **OrganizationUser:** Added junction table specification
- **Gig DateTime:** Clarified Date includes time, added TimeZoneId for display
- **Order Semantics:** Specified 1-indexed with gaps allowed for easier reordering
- **Uniqueness Constraints:** Documented all unique constraints across entities
- **Venue Ownership:** Noted MVP uses Organization-owned, future phase will add sharing
- Defined core entities: Organization, User, Song, SetList, Gig, Venue
- Designed rich junction tables: SetListSong, GigSetList
- Decided on Organization-first approach for future multi-tenancy
