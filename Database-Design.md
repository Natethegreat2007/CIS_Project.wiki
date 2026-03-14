# Database Design
## Tourist Tome — Database Reference
 
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
## Running the Database
 
```bash
# Create the database
mysql -u root -p -e "CREATE DATABASE touristtome;"
 
# Run the schema
mysql -u root -p touristtome < database/schema.sql
 
# Seed demo data
mysql -u root -p touristtome < database/seed.sql
```
 
---
 
## Demo Accounts
 
| Email | Password | Role |
|---|---|---|
| admin@touristtome.bz | admin123 | Admin |
| operator@touristtome.bz | operator123 | Operator |
| tourist@touristtome.bz | tourist123 | Tourist |
 
> Passwords in seed.sql are Argon2 hashed — never stored as plaintext.
 
---
 
## Design Principles
 
| Principle | Implementation |
|---|---|
| Normalisation | 3rd Normal Form (3NF) — no transitive dependencies |
| Soft deletes | `active` flag on Users — accounts never hard deleted |
| Referential integrity | Foreign key constraints on all relationships |
| Overbooking prevention | Atomic transaction + `FOR UPDATE` lock on Availability |
| Duplicate prevention | Composite unique constraints on Availability and Review |
| Performance | Indexes on all frequently queried foreign keys |
 
---
 
## Tables Overview
 
| Table | Purpose |
|---|---|
| Users | All system users — tourists, operators, admins |
| Role | Hard-coded access levels (Admin, Operator, Tourist) |
| Nationality | ISO country list for analytics and user profiles |
| Attraction | Tourist sites and points of interest |
| AttrCategory | Hard-coded attraction types |
| AttrMedia | Images and media attached to attractions |
| Operator | Registered tour companies |
| Tour | Specific tours run by operators at attractions |
| Booking | User tour reservations |
| Payment | One-to-one payment record per booking |
| Review | User feedback and ratings per tour |
| Availability | Tour schedule and remaining slot counts |
 
---
 
## Table Details
 
### Users
| Field | Type | Notes |
|---|---|---|
| userID | INT PK | Auto increment |
| email | VARCHAR(255) | Unique, used for login |
| passwordHash | VARCHAR(255) | Argon2 hashed — never plaintext |
| fName | VARCHAR(50) | First name |
| lName | VARCHAR(50) | Last name |
| roleID | INT FK → Role | Access level |
| natID | INT FK → Nationality | Optional |
| createdAt | TIMESTAMP | Auto set |
| updatedAt | TIMESTAMP | Auto updated |
| active | BOOLEAN | Soft delete flag, default TRUE |
 
---
 
### Role *(hard-coded)*
| roleID | roleName |
|---|---|
| 1 | Admin |
| 2 | Operator |
| 3 | Tourist |
 
---
 
### Nationality
| Field | Type | Notes |
|---|---|---|
| natID | INT PK | Auto increment |
| cName | VARCHAR(100) | Country name, unique |
| iso | CHAR(3) | Alpha-2 or Alpha-3 ISO code |
 
---
 
### Attraction
| Field | Type | Notes |
|---|---|---|
| attrID | INT PK | Auto increment |
| title | VARCHAR(255) | Attraction name |
| descr | TEXT | Full description |
| catID | INT FK → AttrCategory | Classification |
| location | VARCHAR(255) | City, District |
| basePrice | DECIMAL(10,2) | Base visit price, ≥ 0 |
 
---
 
### AttrCategory *(hard-coded)*
| catID | catName |
|---|---|
| 1 | Archaeological |
| 2 | Marine |
| 3 | Wildlife |
| 4 | Cultural |
 
---
 
### AttrMedia
| Field | Type | Notes |
|---|---|---|
| mediaID | INT PK | Auto increment |
| attrID | INT FK → Attraction | Parent attraction |
| mediaPath | VARCHAR(500) | File path or URL |
| mediaType | VARCHAR(50) | image, video, etc. |
| displayOrder | INT | Front-end z-index ordering, default 0 |
| alt | VARCHAR(255) | Accessibility alt text |
| uploadedTime | TIMESTAMP | Auto set |
 
---
 
### Operator
| Field | Type | Notes |
|---|---|---|
| operatorID | INT PK | Auto increment |
| companyName | VARCHAR(255) | Unique registered name |
| contactEmail | VARCHAR(255) | Business contact |
| phoneNum | VARCHAR(50) | Optional |
 
---
 
### Tour
| Field | Type | Notes |
|---|---|---|
| tourID | INT PK | Auto increment |
| attrID | INT FK → Attraction | Associated attraction |
| operatorID | INT FK → Operator | Tour operator |
| title | VARCHAR(255) | Tour name |
| duration | INT | Hours, must be > 0 |
| price | DECIMAL(10,2) | Base price, ≥ 0 |
| maxCap | INT | Seat limit, must be > 0 |
 
---
 
### Booking
| Field | Type | Notes |
|---|---|---|
| bookingID | INT PK | Auto increment |
| userID | INT FK → Users | Tourist who booked |
| tourID | INT FK → Tour | Tour being booked |
| tourDate | DATE | Date booked for |
| bookingDate | TIMESTAMP | When booking was made |
| personCount | INT | Party size, must be > 0 |
| price | DECIMAL(10,2) | Calculated total with seasonal multiplier |
| status | VARCHAR(50) | Pending, Confirmed, Cancelled |
 
---
 
### Payment
| Field | Type | Notes |
|---|---|---|
| paymentID | INT PK | Auto increment |
| bookingID | INT FK → Booking | One-to-one |
| amount | DECIMAL(10,2) | Must equal booking.price |
| method | VARCHAR(50) | Visa, Mastercard, PayPal, etc. |
| success | BOOLEAN | TRUE = confirmed, FALSE = pending |
| date | TIMESTAMP | Transaction timestamp |
 
---
 
### Review
| Field | Type | Notes |
|---|---|---|
| reviewID | INT PK | Auto increment |
| userID | INT FK → Users | Reviewer |
| tourID | INT FK → Tour | Tour reviewed |
| rating | DECIMAL(2,1) | 1.0 to 5.0 |
| comment | TEXT | Optional written feedback |
| createdAt | TIMESTAMP | Auto set |
 
> Composite unique index on `(userID, tourID)` — one review per user per tour.
 
---
 
### Availability
| Field | Type | Notes |
|---|---|---|
| availabilityID | INT PK | Auto increment |
| tourID | INT FK → Tour | Associated tour |
| date | DATE | Available date |
| slots | INT | Remaining capacity, ≥ 0 |
 
> Composite unique constraint on `(tourID, date)` — prevents duplicate dates per tour.
 
---
 
## Relationships
 
| Relationship | Type | Notes |
|---|---|---|
| User → Booking | 1-to-Many | One user makes many bookings |
| User → Review | 1-to-Many | One user writes many reviews |
| User → Role | Many-to-1 | Many users share one role |
| User → Nationality | Many-to-1 | Many users share one nationality |
| Tour → Booking | 1-to-Many | One tour has many bookings |
| Tour → Review | 1-to-Many | One tour has many reviews |
| Tour → Availability | 1-to-Many | One tour has many available dates |
| Tour → Operator | Many-to-1 | Many tours belong to one operator |
| Tour → Attraction | Many-to-1 | Many tours at one attraction |
| Attraction → AttrMedia | 1-to-Many | One attraction has many media items |
| Attraction → AttrCategory | Many-to-1 | Many attractions share one category |
| Booking → Payment | 1-to-1 | Each booking has exactly one payment |
| Operator → Tour | 1-to-Many | One operator runs many tours |
 
---
 
## Key Design Decisions
 
### Why Soft Deletes on Users
 
Setting `active = FALSE` instead of `DELETE FROM Users` means:
- Booking history is preserved
- Reviews remain attributed to the correct user
- Account can be reactivated without data loss
- No orphaned foreign key records
 
### Why REPEATABLE READ on Bookings
 
The booking transaction reads the `slots` value from Availability and then updates it. Without REPEATABLE READ, two concurrent bookings could both read the same slot count, both think there's space, and both insert — resulting in overbooking. REPEATABLE READ combined with `FOR UPDATE` locks the row between the read and the update.
 
```sql
BEGIN TRANSACTION;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
 
SELECT slots FROM Availability
WHERE tourID = ? AND date = ?
FOR UPDATE;                        ← locks this row
 
-- if slots >= personCount:
INSERT INTO Booking ...;
UPDATE Availability SET slots = slots - ?;
 
COMMIT;
```
 
### Why Composite Unique on Availability
 
`UNIQUE(tourID, date)` means you cannot create two availability records for the same tour on the same date. This is enforced at the database level regardless of application logic.
 
### Why Composite Unique on Review
 
`UNIQUE(userID, tourID)` means one review per user per tour. Enforced at the database level — the application also checks before inserting but the database is the final guard.
 
### Why Price is Stored on Booking
 
The booking stores the calculated total at the time of booking rather than recalculating from `tour.price` on every read. This means if an operator later changes the tour price, historical bookings still show what the tourist actually paid.
 
---
 
## Indexes
 
Indexes created on all frequently queried columns to support O(log n) lookups:
 
```sql
-- Created automatically via foreign key constraints
userID    on Booking, Review
tourID    on Booking, Review, Availability
attrID    on Tour
bookingID on Payment
natID     on Users
 
-- Additional recommended indexes
bookingDate on Booking    ← analytics date range queries
date        on Availability ← calendar availability lookups
```
 