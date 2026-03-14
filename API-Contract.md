# Tourist Tome — API Contract
## Frontend ↔ Backend Data Flow Specification
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
 
This document defines exactly what every API endpoint sends and receives, which frontend page calls it, and what the response looks like. This is the missing link between the UI design and the database schema.

---
 
## General Rules
 
**Base URL**
```
Development:  http://localhost:3000/api
Production:   http://touristtome.local/api
```
 
**All requests and responses are JSON.**
 
**Protected routes require this header:**
```
Authorization: Bearer <JWT token>
```
 
**Standard error shape — every error across every endpoint:**
```json
{
  "error": "Human readable message here.",
  "code": 409
}
```
 
**Standard success shape:**
```json
{
  "data": {},
  "message": "optional message"
}
```
 
**Error codes used:**
| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request — missing or invalid fields |
| 401 | Unauthorized — no token or expired token |
| 403 | Forbidden — wrong role |
| 404 | Not Found |
| 409 | Conflict — duplicate entry or no slots available |
| 429 | Too Many Requests — rate limited |
| 500 | Internal Server Error |
 
---
 
## Auth — `/api/auth`
 
### POST `/api/auth/login`
**Called by:** `login.html`
**Auth required:** No
**Rate limited:** Yes — 5 attempts per 15 minutes
 
**Request body:**
```json
{
  "email":    "tourist@touristtome.bz",
  "password": "tourist123"
}
```
 
**Response `200`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id":   3,
    "name": "Gavin Harban",
    "role": "Tourist"
  }
}
```
 
**Response `401`:** Invalid credentials.
**Response `429`:** Too many attempts. Try again in 15 minutes.
 
---
 
### POST `/api/auth/register`
**Called by:** `register.html`
**Auth required:** No
 
**Request body:**
```json
{
  "email":    "newuser@example.com",
  "password": "securepassword",
  "fName":    "John",
  "lName":    "Doe"
}
```
 
**Response `201`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiJ9...",
  "user": {
    "id":   12,
    "name": "John Doe",
    "role": "Tourist"
  }
}
```
 
**Response `409`:** Email already registered.
 
---
 
### POST `/api/auth/logout`
**Called by:** Navbar logout button (all pages)
**Auth required:** Yes — All roles
 
**Request body:** None
 
**Response `200`:**
```json
{
  "message": "Logged out."
}
```
 
> JWT is stateless — the server doesn't store sessions. Logout just means the frontend drops the token. This endpoint exists for consistency and future token blacklisting.
 
---
 
## Attractions — `/api/attractions`
 
### GET `/api/attractions`
**Called by:** `home.html` (top attractions section), search results
**Auth required:** No
 
**Query params:**
```
?page=1&limit=10&catID=2
```
 
| Param | Type | Required | Description |
|---|---|---|---|
| page | number | No | Page number, default 1 |
| limit | number | No | Results per page, default 10 |
| catID | number | No | Filter by category (1=Archaeological, 2=Marine, 3=Wildlife, 4=Cultural) |
 
**Response `200`:**
```json
{
  "data": [
    {
      "attrID":    1,
      "title":     "The Great Blue Hole",
      "descr":     "A world-famous marine sinkhole...",
      "location":  "Lighthouse Reef",
      "basePrice": 50.00,
      "catName":   "Marine",
      "avgRating": 4.3,
      "mediaPath": "images/bluehole.jpg"
    }
  ],
  "page":  1,
  "total": 6
}
```
 
> `avgRating` is calculated from the Review table. `mediaPath` is the first media item from AttrMedia ordered by displayOrder.
 
---
 
### GET `/api/attractions/:id`
**Called by:** `description.html`
**Auth required:** No
 
**Response `200`:**
```json
{
  "attrID":    1,
  "title":     "The Great Blue Hole",
  "descr":     "A world-famous marine sinkhole, 300m across and 125m deep...",
  "location":  "Lighthouse Reef",
  "basePrice": 50.00,
  "catName":   "Marine",
  "media": [
    { "mediaPath": "images/bluehole.jpg",        "mediaType": "image", "alt": "Aerial view of Blue Hole",   "displayOrder": 0 },
    { "mediaPath": "images/bluehole_aerial.jpg", "mediaType": "image", "alt": "Blue Hole from above",       "displayOrder": 1 },
    { "mediaPath": "images/bluehole_inside.jpg", "mediaType": "image", "alt": "Inside the Blue Hole",       "displayOrder": 2 }
  ],
  "tours": [
    {
      "tourID":      1,
      "title":       "Blue Hole Dive Adventure",
      "duration":    6,
      "price":       250.00,
      "maxCap":      12,
      "companyName": "Belize Pro Divers"
    }
  ]
}
```
 
**Response `404`:** Attraction not found.
 
---
 
### POST `/api/attractions`
**Called by:** `admindashboard.html`
**Auth required:** Yes — Admin only
 
**Request body:**
```json
{
  "title":     "Actun Tunichil Muknal",
  "descr":     "Sacred Maya cave system...",
  "catID":     1,
  "location":  "Cayo District",
  "basePrice": 25.00
}
```
 
**Response `201`:**
```json
{
  "attrID":  7,
  "message": "Attraction created."
}
```
 
---
 
### PUT `/api/attractions/:id`
**Called by:** `admindashboard.html`
**Auth required:** Yes — Admin only
 
**Request body:** Same shape as POST, all fields required.
 
**Response `200`:**
```json
{
  "message": "Attraction updated."
}
```
 
**Response `404`:** Attraction not found.
 
---
 
### DELETE `/api/attractions/:id`
**Called by:** `admindashboard.html`
**Auth required:** Yes — Admin only
 
**Response `200`:**
```json
{
  "message": "Attraction deleted."
}
```
 
**Response `404`:** Attraction not found.
 
---
 
## Tours — `/api/tours`
 
### GET `/api/tours`
**Called by:** `tours.html`, `description.html` (available tours section)
**Auth required:** No
 
**Query params:**
```
?attrID=1
```
 
| Param | Type | Required | Description |
|---|---|---|---|
| attrID | number | No | Filter tours by attraction |
 
**Response `200`:**
```json
{
  "data": [
    {
      "tourID":      1,
      "title":       "Blue Hole Dive Adventure",
      "descr":       "Full-day scuba diving expedition...",
      "duration":    6,
      "price":       250.00,
      "maxCap":      12,
      "attrID":      1,
      "attrTitle":   "The Great Blue Hole",
      "companyName": "Belize Pro Divers",
      "avgRating":   4.3,
      "mediaPath":   "images/tour1.jpg"
    }
  ]
}
```
 
---
 
### GET `/api/tours/:id`
**Called by:** `description.html` (single tour detail), `bookings.html`
**Auth required:** No
 
**Response `200`:**
```json
{
  "tourID":      1,
  "title":       "Blue Hole Dive Adventure",
  "descr":       "Full-day scuba diving expedition into the iconic Blue Hole...",
  "duration":    6,
  "price":       250.00,
  "maxCap":      12,
  "attrID":      1,
  "attrTitle":   "The Great Blue Hole",
  "location":    "Lighthouse Reef",
  "companyName": "Belize Pro Divers",
  "avgRating":   4.3,
  "mediaPath":   "images/tour1.jpg"
}
```
 
**Response `404`:** Tour not found.
 
---
 
### POST `/api/tours`
**Called by:** `managetour.html`
**Auth required:** Yes — Operator, Admin
 
**Request body:**
```json
{
  "attrID":   1,
  "title":    "Blue Hole Night Dive",
  "descr":    "A rare night diving experience...",
  "duration": 4,
  "price":    300.00,
  "maxCap":   8
}
```
 
> `operatorID` is taken from the JWT — operators can only create tours under their own account.
 
**Response `201`:**
```json
{
  "tourID":  7,
  "message": "Tour created."
}
```
 
---
 
### PUT `/api/tours/:id`
**Called by:** `managetour.html`
**Auth required:** Yes — Operator (own tours only), Admin
 
**Request body:** Same shape as POST.
 
**Response `200`:**
```json
{
  "message": "Tour updated."
}
```
 
**Response `403`:** Operator attempting to edit another operator's tour.
**Response `404`:** Tour not found.
 
---
 
### DELETE `/api/tours/:id`
**Called by:** `managetour.html`
**Auth required:** Yes — Operator (own tours only), Admin
 
**Response `200`:**
```json
{
  "message": "Tour deleted."
}
```
 
**Response `403`:** Operator attempting to delete another operator's tour.
**Response `404`:** Tour not found.
 
---
 
## Bookings — `/api/bookings`
 
### GET `/api/bookings/mine`
**Called by:** `mybookings.html`
**Auth required:** Yes — Tourist
 
> This route must be defined BEFORE `/:id` in the router or Express will treat "mine" as an ID.
 
**Response `200`:**
```json
{
  "data": [
    {
      "bookingID":   1,
      "tourName":    "Exploring Maya Ruins",
      "attraction":  "Xunantunich",
      "location":    "Cayo District",
      "tourDate":    "2026-02-25",
      "personCount": 10,
      "price":       750.00,
      "season":      "Standard",
      "status":      "Confirmed",
      "bookedAt":    "2026-01-15T10:30:00.000Z"
    }
  ]
}
```
 
---
 
### GET `/api/bookings`
**Called by:** `dashboard.html` (admin view)
**Auth required:** Yes — Admin only
 
**Response `200`:**
```json
{
  "data": [
    {
      "bookingID":   1,
      "userName":    "Gavin Harban",
      "tourName":    "Exploring Maya Ruins",
      "attraction":  "Xunantunich",
      "location":    "Cayo District",
      "tourDate":    "2026-02-25",
      "personCount": 10,
      "price":       750.00,
      "status":      "Confirmed",
      "bookedAt":    "2026-01-15T10:30:00.000Z"
    }
  ],
  "total": 43
}
```
 
> Admin response includes `userName` — tourist's own response does not since they already know who they are.
 
---
 
### POST `/api/bookings`
**Called by:** `bookings.html`
**Auth required:** Yes — Tourist
 
**Request body:**
```json
{
  "tourID":        1,
  "tourDate":      "2026-04-15",
  "personCount":   2,
  "paymentMethod": "Visa"
}
```
 
**Processing (critical — transactional):**
```
1. Validate user exists and is active
2. Validate tour exists
3. Check Availability table for that tourID + tourDate
4. IF slots >= personCount:
     BEGIN TRANSACTION (REPEATABLE READ)
       INSERT INTO Booking
       INSERT INTO Payment
       UPDATE Availability SET slots = slots - personCount
     COMMIT
5. ELSE return 409
```
 
**Seasonal pricing applied server-side:**
```
Peak     (Dec, Jan):        price × 1.25
Standard (all others):      price × 1.00
Off-Peak (Jun, Jul, Aug):   price × 0.85
 
Total = tour.price × personCount × multiplier
```
 
**Response `201`:**
```json
{
  "bookingID": 14,
  "tourName":  "Blue Hole Dive Adventure",
  "tourDate":  "2026-04-15",
  "total":     500.00,
  "season":    "Standard",
  "status":    "Pending"
}
```
 
**Response `404`:** Tour not found.
**Response `409`:** Not enough slots available for that date.
 
---
 
### PATCH `/api/bookings/:id/cancel`
**Called by:** `mybookings.html`
**Auth required:** Yes — Tourist (own bookings only)
 
**Request body:** None
 
**Response `200`:**
```json
{
  "message": "Booking cancelled."
}
```
 
**Response `403`:** Attempting to cancel another user's booking.
**Response `404`:** Booking not found.
 
---
 
## Reviews — `/api/reviews`
 
### GET `/api/reviews/tour/:tourID`
**Called by:** `Review.html`, `description.html` (review preview section)
**Auth required:** No
 
**Response `200`:**
```json
{
  "avgRating": 3.2,
  "total":     6,
  "data": [
    {
      "reviewID":  1,
      "userName":  "BARRETTSHO67",
      "rating":    1,
      "comment":   "I ruined my trip.",
      "createdAt": "2026-02-01T00:00:00.000Z"
    },
    {
      "reviewID":  3,
      "userName":  "EDWARDO COCOM",
      "rating":    5,
      "comment":   "No chihuahua in sight!!!",
      "createdAt": "2026-02-10T00:00:00.000Z"
    }
  ]
}
```
 
> `avgRating` is calculated with `AVG(rating)` in SQL — not in JavaScript.
 
---
 
### POST `/api/reviews`
**Called by:** `Review.html`
**Auth required:** Yes — Tourist
 
**Request body:**
```json
{
  "tourID":  1,
  "rating":  4.5,
  "comment": "Absolutely breathtaking experience."
}
```
 
> One review per user per tour enforced by composite unique index on (userID, tourID).
 
**Response `201`:**
```json
{
  "reviewID": 9,
  "message":  "Review submitted."
}
```
 
**Response `409`:** You have already reviewed this tour.
 
---
 
## Availability — `/api/availability`
 
### GET `/api/availability/:tourID`
**Called by:** `bookings.html` (calendar, slot count)
**Auth required:** No
 
**Response `200`:**
```json
{
  "tourID": 1,
  "data": [
    { "availabilityID": 1, "date": "2026-04-15", "slots": 12 },
    { "availabilityID": 2, "date": "2026-04-16", "slots": 8  },
    { "availabilityID": 3, "date": "2026-04-17", "slots": 0  }
  ]
}
```
 
> `slots: 0` means unavailable. Frontend shows these dates as greyed out on the calendar.
 
---
 
### POST `/api/availability`
**Called by:** `managetour.html`
**Auth required:** Yes — Operator (own tours only), Admin
 
**Request body:**
```json
{
  "tourID": 1,
  "date":   "2026-05-01",
  "slots":  12
}
```
 
**Response `201`:**
```json
{
  "availabilityID": 15,
  "message":        "Date added."
}
```
 
**Response `409`:** That date already exists for this tour.
 
---
 
### PUT `/api/availability/:id`
**Called by:** `managetour.html`
**Auth required:** Yes — Operator (own tours only), Admin
 
**Request body:**
```json
{
  "slots": 10
}
```
 
**Response `200`:**
```json
{
  "message": "Availability updated."
}
```
 
---
 
## Operators — `/api/operators`
 
### GET `/api/operators`
**Called by:** `admindashboard.html` (user manager section)
**Auth required:** Yes — Admin only
 
**Response `200`:**
```json
{
  "data": [
    {
      "operatorID":   1,
      "companyName":  "Belize Pro Divers",
      "contactEmail": "info@belizeprodivers.bz",
      "phoneNum":     "+5012234567"
    }
  ]
}
```
 
---
 
### GET `/api/operators/:id/tours`
**Called by:** `managetour.html` (operator sees their own tours)
**Auth required:** Yes — Operator (own only), Admin
 
**Response `200`:**
```json
{
  "data": [
    {
      "tourID":    1,
      "title":     "Blue Hole Dive Adventure",
      "duration":  6,
      "price":     250.00,
      "maxCap":    12,
      "attrTitle": "The Great Blue Hole"
    }
  ]
}
```
 
---
 
### PUT `/api/operators/:id`
**Called by:** `admindashboard.html`
**Auth required:** Yes — Admin only
 
**Request body:**
```json
{
  "companyName":  "Belize Pro Divers Ltd",
  "contactEmail": "contact@belizeprodivers.bz",
  "phoneNum":     "+5017654321"
}
```
 
**Response `200`:**
```json
{
  "message": "Operator updated."
}
```
 
---
 
## Analytics — `/api/analytics`
 
### GET `/api/analytics/summary`
**Called by:** `dashboard.html` (total users, total bookings, popular tours)
**Auth required:** Yes — Admin only
 
**Response `200`:**
```json
{
  "totalUsers":    117,
  "totalBookings": 43,
  "popularTours": [
    { "tourID": 1, "title": "Blue Hole Dive Adventure",  "bookingCount": 18 },
    { "tourID": 4, "title": "Exploring Maya Ruins",      "bookingCount": 12 },
    { "tourID": 3, "title": "Snorkeling Combo",          "bookingCount": 9  },
    { "tourID": 5, "title": "Jaguar Sanctuary Trek",     "bookingCount": 4  }
  ]
}
```
 
> `totalUsers` counts only active users with role Tourist or Operator — not Admins.
 
---
 
### GET `/api/analytics/bookings`
**Called by:** `dashboard.html` (detailed analytics)
**Auth required:** Yes — Admin only
 
**Response `200`:**
```json
{
  "byNationality": [
    { "country": "Belize",        "bookingCount": 12 },
    { "country": "United States", "bookingCount": 18 },
    { "country": "United Kingdom","bookingCount": 7  }
  ],
  "bySeason": [
    { "season": "Peak",     "bookingCount": 20, "revenue": 8250.00 },
    { "season": "Standard", "bookingCount": 18, "revenue": 5400.00 },
    { "season": "Off-Peak", "bookingCount": 5,  "revenue": 1275.00 }
  ],
  "byMonth": [
    { "month": "January",  "bookingCount": 14 },
    { "month": "February", "bookingCount": 9  }
  ]
}
```
 
---
 
## JWT Payload
 
What lives inside every token — never includes sensitive data:
 
```json
{
  "id":   3,
  "role": "Tourist",
  "name": "Gavin Harban",
  "iat":  1741234567,
  "exp":  1741238167
}
```
 
| Field | Description |
|---|---|
| id | userID from Users table |
| role | roleName from Role table |
| name | fName + lName concatenated |
| iat | Issued at (set automatically) |
| exp | Expires at — 60 minutes after iat |
 
---
 
## Which Page Calls What
 
| Frontend Page | Endpoints Called |
|---|---|
| `login.html` | `POST /api/auth/login` |
| `register.html` | `POST /api/auth/register` |
| `home.html` | `GET /api/attractions` `GET /api/tours` |
| `description.html` | `GET /api/attractions/:id` `GET /api/tours?attrID=x` `GET /api/reviews/tour/:tourID` |
| `tours.html` | `GET /api/tours?attrID=x` |
| `bookings.html` | `GET /api/tours/:id` `GET /api/availability/:tourID` `POST /api/bookings` |
| `mybookings.html` | `GET /api/bookings/mine` `PATCH /api/bookings/:id/cancel` |
| `Review.html` | `GET /api/reviews/tour/:tourID` `POST /api/reviews` |
| `managetour.html` | `GET /api/operators/:id/tours` `POST /api/tours` `PUT /api/tours/:id` `DELETE /api/tours/:id` `POST /api/availability` `PUT /api/availability/:id` |
| `admindashboard.html` | `GET /api/attractions` `POST /api/attractions` `GET /api/operators` `PUT /api/operators/:id` |
| `dashboard.html` | `GET /api/analytics/summary` `GET /api/analytics/bookings` |
 
---
 
## Pricing Formula Reference
 
Applied server-side in `PricingService.ts` — never trusted from client:
 
```
Peak     months (Dec, Jan):        multiplier = 1.25
Standard months (all others):      multiplier = 1.00
Off-Peak months (Jun, Jul, Aug):   multiplier = 0.85
 
Total = tour.price × personCount × multiplier
```
 
---
 
## Sustainability Formula Reference
 
Applied in `SustainabilityService.ts`:
 
```
CarbonScore = personCount × tour.duration × EmissionFactor
 
EmissionFactor by category:
  Marine:        0.8
  Wildlife:      0.5
  Archaeological: 0.3
  Cultural:      0.2
 
Capacity warning threshold:
  IF (slots / maxCap) < 0.10 → flag attraction as nearing capacity
```
 