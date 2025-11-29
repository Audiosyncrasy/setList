# Architecture Roadmap

**Last Updated**: 2025-11-29

This document outlines the planned evolution of the Set List Application architecture. This is a living document that changes frequently as priorities shift and we learn from building the system.

## Current Phase: Phase 1 - Core CRUD & Domain Model

### Goals
- ✅ Establish Clean Architecture foundation
- 🚧 Implement core domain entities (SetList, Song, Gig, Venue, Organization)
- 🚧 Build CRUD operations for primary entities
- 🚧 Set up repository pattern and data access layer
- ⏳ Create basic API endpoints

### Temporary Compromises
- **No Authentication**: OrganizationId is hardcoded temporarily
- **Single User**: All data belongs to one Organization for testing

### Exit Criteria
- All core entities implemented with full CRUD
- API endpoints functional and tested
- Repository pattern established and working
- Ready to add authentication layer

---

## Phase 2: Authentication & Authorization

### Goals
- Implement ASP.NET Core Identity
- Add JWT token generation and validation
- Create ApplicationUser extending IdentityUser
- Link Users to Organizations (personal orgs initially)
- Add authentication middleware
- Implement authorization on endpoints

### Technical Tasks
1. Add ASP.NET Core Identity to Infrastructure project
2. Create ApplicationUser entity with Organization relationship
3. Implement token generation service
4. Add authentication middleware to API pipeline
5. Create registration and login endpoints
6. Update controllers to extract user context
7. Wire OrganizationId to authenticated user (remove hardcoding)

### Security Considerations
- Implement refresh token strategy
- Add password complexity requirements
- Consider email verification
- Implement rate limiting on auth endpoints

### Dependencies
- Requires Phase 1 complete (CRUD operations working)

---

## Phase 3: Collaboration Features

### Goals
- Enable multiple users per Organization
- Implement invitation system
- Add role-based access control
- Support band/team collaboration

### New Entities/Features
- **OrganizationMembership**: Links Users to Organizations with roles
- **Invitation**: Email-based invitation system
- **Roles**: Owner, Admin, Member (potentially custom roles later)
- **Audit Logging**: Track who created/modified shared resources

### Role Permissions (Initial)
- **Owner**: Full control, can delete org, manage all members
- **Admin**: Can invite users, manage content, cannot delete org
- **Member**: Can view and create content, limited editing

### Technical Considerations
- All queries must filter by OrganizationId
- Need to validate user has access to requested Organization
- Consider middleware for automatic Organization scope filtering

### Why Organization-First Design Helps
- Zero schema changes needed (Organization entity already exists)
- Personal orgs seamlessly become shared orgs
- Proven pattern used by Slack, GitHub, Notion

### Dependencies
- Requires Phase 2 complete (authentication working)

---

## Phase 4: Performance Optimization

### Goals
- Improve response times
- Reduce database load
- Optimize common queries

### Planned Optimizations

**Caching Strategy**
- Add Redis or in-memory cache for frequently accessed data
- Cache user organizations and permissions
- Consider caching common set lists or songs

**Database Optimization**
- Add indexes for common query patterns
- Analyze and optimize N+1 query problems
- Use `.Include()` and `.ThenInclude()` strategically
- Consider read/write database separation

**Query Optimization**
- Profile slow queries
- Add pagination for list endpoints
- Implement query result limits
- Consider GraphQL for flexible querying

### When to Start
- When response times become noticeable (>500ms)
- When database query count becomes excessive
- When user base grows significantly

### Dependencies
- Can start anytime, but focus after Phase 3

---

## Phase 5: Advanced Features

### Real-Time Collaboration
- **Technology**: SignalR
- **Use Cases**: Live set list editing during rehearsal/gigs
- **Challenges**: Conflict resolution, connection management

### File Uploads
- **Use Cases**: Song charts (PDF), venue photos, set list notes
- **Storage**: Consider Azure Blob Storage or AWS S3
- **Security**: Virus scanning, file type validation, size limits

### Offline Support
- **Frontend**: Service workers for offline functionality
- **Sync Strategy**: Conflict resolution when coming back online
- **Use Case**: Use app during gigs without reliable internet

### Mobile Application
- **Options**: Blazor Hybrid, React Native, or Progressive Web App
- **Priority**: After core web app is stable
- **Considerations**: Offline-first design for gig usage

### Reporting & Analytics
- **Features**: Most-played songs, gig statistics, set list patterns
- **Technology**: Potential read model or separate analytics database
- **Consider**: CQRS pattern for complex reporting

---

## Future Architectural Considerations

### Potential Patterns to Consider

**CQRS (Command Query Responsibility Segregation)**
- **When**: If read and write patterns diverge significantly
- **Example**: Complex reporting while maintaining simple writes
- **Trade-off**: Increased complexity vs. optimized queries

**Event Sourcing**
- **When**: If audit trail and history become critical
- **Example**: Track every change to set lists for collaboration
- **Trade-off**: Complexity vs. complete history

**Microservices**
- **When**: If system grows large enough to need independent scaling
- **Example**: Separate service for file storage or real-time features
- **Trade-off**: Operational complexity vs. independent deployment
- **Likelihood**: Low for this project's scope

**API Versioning**
- **When**: After Phase 2 when we have external consumers
- **Approaches**: URL versioning (`/api/v1/`), header versioning
- **Importance**: Increases as user base grows

---

## Decision Points

As you progress, you'll need to make decisions about:

### Phase 2 Decisions
- [ ] Token expiration strategy (how long are JWTs valid?)
- [ ] Refresh token implementation (rotate on use? expiration?)
- [ ] Password reset flow (email-based? security questions?)
- [ ] Email verification requirement (optional or required?)

### Phase 3 Decisions
- [ ] Custom roles or fixed roles only?
- [ ] Invitation expiration (24 hours? 7 days?)
- [ ] Maximum members per organization (unlimited? tiered?)
- [ ] Billing model if implementing paid tiers

### Phase 4 Decisions
- [ ] Caching technology (Redis vs. in-memory?)
- [ ] Read/write database separation needed?
- [ ] CDN for static assets?

### Phase 5 Decisions
- [ ] Real-time technology (SignalR vs. WebSockets vs. polling?)
- [ ] File storage provider (Azure vs. AWS vs. self-hosted?)
- [ ] Mobile app technology choice

---

## When to Revisit This Roadmap

Review and update this document:
- ✏️ At the end of each phase
- ✏️ When priorities change significantly
- ✏️ When new requirements emerge
- ✏️ When technical constraints are discovered
- ✏️ Quarterly (if active development)

This roadmap is a guide, not a contract. Be willing to adjust based on what you learn while building.

---

**Related Documents**:
- [Architecture Overview](README.md)
- [Current Stack](current-stack.md)
- [Architecture Decision Records](decisions/)
