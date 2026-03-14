# Architecture Design
## Tourist Tome — System Architecture Reference
 
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
 
## Architectural Style
 
Tourist Tome follows a **Three-Tier Client-Server Architecture** with RESTful communication. The three tiers are physically and logically separated so each can be updated independently.
 
```
┌─────────────────────────────────────┐
│         CLIENT DEVICES              │
│   Browser / Mobile / Desktop        │
└─────────────┬───────────────────────┘
              │ HTTPS
┌─────────────▼───────────────────────┐
│         PRESENTATION LAYER          │
│     HTML5 / CSS3 / JavaScript       │
└─────────────┬───────────────────────┘
              │ API Calls (JSON)
┌─────────────▼───────────────────────┐
│         APPLICATION LAYER           │
│       Node.js / Express.js          │
└─────────────┬───────────────────────┘
              │ SQL Queries
┌─────────────▼───────────────────────┐
│           DATA LAYER                │
│              MySQL                  │
└─────────────────────────────────────┘
```
 
---
 
## Why Three-Tier
 
| Benefit | Explanation |
|---|---|
| Modularity | Frontend and backend can be updated independently |
| Scalability | Each tier can be scaled separately if needed |
| Maintainability | Clear separation of concerns — each layer has one job |
| Testability | Backend can be fully tested via Postman without a frontend |
| Security | Database is never directly exposed to the client |
 
---
 
## Presentation Layer
 
**Technology:** HTML5, CSS3, JavaScript
 
**Responsibilities:**
- Render tourist information portal
- Display attraction images and multimedia
- Tour operator dashboards
- Booking interface with calendar
- Analytics visualisations for admin
- Sustainability monitoring display
- Role-based UI rendering
 
**Key Design Decisions:**
- Mobile-first responsive design
- Role detection via JWT decoded on the client
- `data-role` attributes control element visibility
- All API calls use `fetch()` with `Authorization: Bearer <token>` header
- No sensitive logic runs on the frontend — all enforced server-side
 
---
 
## Application Layer
 
**Technology:** Node.js, Express.js, TypeScript
 
**Pattern:** Repository → Service → Controller → Route
 
```
Request
   ↓
Router           maps URL + method to controller
   ↓
Middleware       authenticate → authorize → validate
   ↓
Controller       handles req/res, calls service
   ↓
Service          business logic, calculations
   ↓
Repository       SQL queries, transactions
   ↓
Database
```
 
**Core Modules:**
 
| Module | Responsibility |
|---|---|
| Auth | JWT creation and verification, Argon2 password hashing |
| Attractions | CRUD for tourist sites, media management |
| Tours | Operator tour management, availability |
| Bookings | Transactional booking engine, seasonal pricing |
| Reviews | Ratings, one-per-user enforcement |
| Analytics | Read-only aggregated reporting for admin |
| Sustainability | Carbon score calculation, capacity threshold flags |
| Emergency | Static contact data, no auth required |
 
---
 
## Data Layer
 
**Technology:** MySQL 8.0
 
**Design:** 3rd Normal Form (3NF)
 
**Key Tables:**
```
Users          → all system users with role-based access
Attraction     → tourist sites and POIs
Tour           → specific tours at attractions by operators
Booking        → user tour reservations
Payment        → one-to-one with booking
Review         → user feedback per tour
Availability   → tour schedule and slot management
Operator       → registered tour companies
```
 
Full schema → [Database Design](Database-Design)
 
---
 
## Request Flow — Booking Example
 
The most complex flow in the system end to end:
 
```
1. Tourist selects date on bookings.html
      ↓
2. Frontend calls GET /api/availability/:tourID
      ↓
3. authenticate middleware verifies JWT
      ↓
4. AvailabilityRepository queries Availability table
      ↓
5. Returns available dates and slot counts
      ↓
6. Tourist selects date, party size, payment method
      ↓
7. Frontend calls POST /api/bookings
   { tourID, tourDate, personCount, paymentMethod }
      ↓
8. authenticate → authorize('Tourist') middleware runs
      ↓
9. BookingController calls BookingService.createBooking()
      ↓
10. PricingService calculates seasonal total
      ↓
11. BookingRepository.createWithTransaction():
      BEGIN TRANSACTION (REPEATABLE READ)
        SELECT slots FROM Availability FOR UPDATE
        IF slots >= personCount:
          INSERT INTO Booking
          INSERT INTO Payment
          UPDATE Availability SET slots = slots - personCount
        COMMIT
      ELSE:
        ROLLBACK → return 409 Conflict
      ↓
12. Controller returns 201 { bookingID, total, season, status }
      ↓
13. Frontend shows booking confirmation
```
 
---
 
## Security Architecture
 
| Mechanism | Implementation |
|---|---|
| Password hashing | Argon2 |
| Authentication | JWT — 60 minute expiry |
| Authorization | Role-based middleware (Admin/Operator/Tourist) |
| SQL injection prevention | Prepared statements via mysql2 |
| Input validation | Zod schema validation middleware |
| HTTPS | Enforced via Nginx on production |
| Rate limiting | express-rate-limit — 5 attempts per 15 minutes on login |
| Account management | Soft delete via `active` flag — no hard deletes |
 
---
 
## Deployment Architecture — Raspberry Pi
 
```
┌──────────────────────────────────────────┐
│             Raspberry Pi                 │
│                                          │
│  ┌──────────────────────────────────┐    │
│  │            Nginx :80             │    │
│  │                                  │    │
│  │  /        → serves public/       │    │
│  │  /api/    → proxy to :3000       │    │
│  └──────────────┬───────────────────┘    │
│                 │                        │
│  ┌──────────────▼───────────────────┐    │
│  │      Express (PM2) :3000         │    │
│  └──────────────┬───────────────────┘    │
│                 │                        │
│  ┌──────────────▼───────────────────┐    │
│  │           MySQL :3306            │    │
│  └──────────────────────────────────┘    │
│                                          │
└──────────────────────────────────────────┘
         accessible at touristtome.local
         on the local network
```
 
**PM2** keeps the Express server alive — restarts automatically on crash and on Pi reboot.
 
**Nginx** handles:
- Serving static frontend files directly (no Express overhead)
- Reverse proxying `/api/` requests to Express
- SSL termination if a certificate is configured
 
---
 
## Deployment Architecture — Cloud (Alternative)
 
```
GitHub Repo
    ↓
Render.com          ← Express API (free tier)
    ↓
Railway.app         ← MySQL database (free tier)
 
GitHub Repo
    ↓
Netlify             ← Static frontend (free tier)
    ↓
calls Render API
```
 
---
 
## Scalability Considerations
 
These are prototype-level decisions with a clear upgrade path:
 
| Current | Future Upgrade |
|---|---|
| Single Pi server | Load balanced cloud VMs |
| Single MySQL instance | Read replicas for analytics queries |
| Stateless REST API | Already ready for horizontal scaling |
| PM2 process manager | Kubernetes or Docker containers |
| In-process pricing logic | Dedicated microservice in Go |
 
---
 
## Performance Targets
 
As specified in the system specification:
 
| Metric | Target |
|---|---|
| API response time | ≤ 2 seconds |
| Page load time | ≤ 3 seconds |
| Concurrent users | 50 (prototype target) |
| Pagination | 10 records per page mandatory for large queries |
 
**Optimisations implemented:**
- Connection pooling via mysql2 pool (10 connections)
- Indexed foreign keys on all frequently queried columns
- Lazy loading images on frontend
- REPEATABLE READ isolation only where required (booking transactions)
 
---
 
## Risk Mitigation
 
| Risk | Mitigation |
|---|---|
| Database deadlocks | Transaction isolation levels + `FOR UPDATE` locking |
| Double bookings | Atomic slot decrement inside transaction |
| Data integration complexity | Modular repository pattern |
| Mobile compatibility | Mobile-first CSS, responsive layout |
| Scope creep | Modular sprint-based implementation |
 