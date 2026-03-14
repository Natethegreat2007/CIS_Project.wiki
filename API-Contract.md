# Tourist Tome — API Contract
## Frontend ↔ B ackend Data Flow Specification
---

📋 Project — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
📐 Planning — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
🎨 Design — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
⚙️ Backend — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
🚀 Dev — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>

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

---

---

# Addendum — Backend Layer Conventions
## How Controllers, Middleware, Repositories, Services, and Types Are Written

This section defines the format, responsibility, and attribute decisions for every backend layer. Follow these conventions across all files so the codebase stays consistent regardless of who writes what.

---

## Types — `server/types/index.ts`

### What Types Are For

Types define the shape of data as it moves between layers. They are not database table definitions — they define what a query **result** looks like after joins, what a request body contains, and what a response sends back.

### The Rule for Which Attributes to Include

Ask three questions for every field:

```
1. Does the frontend display it?          → include it
2. Does backend logic depend on it?       → include it
3. Is it sensitive or purely internal?    → exclude it
```

### Field Decisions by Type

**User**
```ts
export interface User {
    userID:  number;    // kept — backend joins use it
    email:   string;    // kept — displayed on profile
    fName:   string;    // kept — displayed in navbar
    lName:   string;    // kept — displayed in navbar
    role:    'Admin' | 'Operator' | 'Tourist'; // kept — controls UI rendering
    active:  boolean;   // kept — admin needs to see suspension status

    // excluded:
    // passwordHash  → NEVER include, security risk
    // roleID        → replaced by role string, raw ID not needed
    // natID         → internal join field, not displayed
    // createdAt     → no page displays this
    // updatedAt     → internal only
}
```

**Tour**
```ts
export interface Tour {
    tourID:      number;   // kept — needed for booking and edit links
    attrID:      number;   // kept — needed for filtering tours by attraction
    operatorID:  number;   // kept — needed for ownership check on edit/delete
    title:       string;   // kept — displayed on tour cards
    companyName: string;   // kept — JOINed from Operator, displayed on cards
    duration:    number;   // kept — displayed as "X hrs"
    price:       number;   // kept — displayed on booking page
    maxCap:      number;   // kept — needed for availability logic
    attrTitle:   string;   // kept — JOINed from Attraction, displayed on cards
    avgRating:   number;   // kept — calculated from Review, displayed as stars

    // why companyName and attrTitle are here even though
    // they aren't Tour table columns:
    // the repository JOINs Operator and Attraction when fetching tours
    // the interface describes the query RESULT, not a single table
    // the frontend needs all three to render a tour card in one request
}
```

**Booking**
```ts
export interface Booking {
    bookingID:     number;   // kept — needed for cancel action
    userID:        number;   // kept — internal, used for ownership checks
    tourID:        number;   // kept — internal, used for review linking
    tourName:      string;   // kept — JOINed from Tour, displayed in table
    attraction:    string;   // kept — JOINed from Attraction, displayed in table
    location:      string;   // kept — JOINed from Attraction, displayed in table
    tourDate:      string;   // string not Date — MySQL returns strings
    personCount:   number;   // kept — displayed in party size column
    price:         number;   // kept — stored at booking time with multiplier applied
    season:        string;   // kept — shown on confirmation
    status:        'Pending' | 'Confirmed' | 'Cancelled'; // union type not string
    bookedAt:      string;   // kept — when the booking was made
    paymentMethod: string;   // kept — shown on confirmation

    // why price is stored on Booking and not recalculated:
    // if the operator changes tour.price later, historical
    // bookings must still show what the tourist actually paid
    // storing it at booking time locks that value permanently
}
```

**Review**
```ts
export interface Review {
    reviewID:  number;   // kept — needed for future delete/edit actions
    tourID:    number;   // kept — internal, used for grouping
    userID:    number;   // kept — internal, used for one-review enforcement
    userName:  string;   // kept — JOINed from Users, displayed on review card
    rating:    number;   // kept — displayed as stars
    comment:   string;   // kept — displayed as review text
    createdAt: string;   // string not Date — matches DB field name exactly

    // excluded:
    // email     → not displayed on public reviews
    // fName/lName → replaced by userName for display
}
```

### Date Fields Are Always `string` Not `Date`

```ts
// WRONG
tourDate: Date;

// RIGHT
tourDate: string;
```

MySQL returns date values as strings like `"2026-04-15"`. TypeScript won't error if you type it as `Date` but you'll get runtime failures when you try to call `.toLocaleDateString()` on what is actually a string. Always type DB date fields as `string` and parse them on the frontend when you need date operations.

### Role Values Are Capitalised

```ts
// WRONG — won't match what the DB returns
role: 'admin' | 'operator' | 'tourist';

// RIGHT — matches DB roleName column exactly
role: 'Admin' | 'Operator' | 'Tourist';
```

Your DB stores `Admin`, `Operator`, `Tourist` with capital letters. Your JWT carries those exact strings. If your types use lowercase, every role check silently fails because `'admin' !== 'Admin'`.

### Use Union Types for Fixed Value Fields

```ts
// WRONG — accepts any string including typos
status: string;

// RIGHT — only accepts valid values, typos are caught at compile time
status: 'Pending' | 'Confirmed' | 'Cancelled';
```

Use union types on any field that only ever holds one of a known set of values. TypeScript will catch `'Cancled'` as a compile error instead of a runtime bug.

---

## Middleware — `server/middleware/`

### What Middleware Is For

Middleware runs before the controller on protected routes. Each middleware file does exactly one thing and either calls `next()` to continue or sends a response to stop the chain.

```
Request → authenticate → authorize → validate → controller
```

### authenticate.ts

Verifies the JWT on every protected route. Adds `req.user` to the request so controllers know who is calling.

```ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';
import { JWTPayload } from '../types';

export default (req: Request, res: Response, next: NextFunction): void => {
    const header = req.headers.authorization;

    // check header exists and has correct format
    if (!header || !header.startsWith('Bearer ')) {
        res.status(401).json({ error: 'No token provided.' });
        return;   // ← return after sending response, never call next() after res
    }

    try {
        const token   = header.split(' ')[1];
        const payload = jwt.verify(token, process.env.JWT_SECRET as string) as JWTPayload;
        req.user      = payload;   // ← attaches to req for controllers to use
        next();                    // ← passes to next middleware or controller
    } catch {
        res.status(401).json({ error: 'Invalid or expired token.' });
        // no next() here — chain stops
    }
};
```

**Why `return` after `res.status().json()`:**
Without `return`, execution continues past the response. If `next()` is called after a response is already sent Node throws a "headers already sent" error.

**Why the token is split on `' '`:**
The Authorization header format is `Bearer <token>`. `.split(' ')[1]` extracts just the token part after the space.

---

### authorize.ts

Checks the role on `req.user` after authenticate has run. Uses a rest parameter so you can pass multiple allowed roles.

```ts
import { Request, Response, NextFunction } from 'express';

export default (...roles: string[]) => {
    return (req: Request, res: Response, next: NextFunction): void => {
        if (!req.user || !roles.includes(req.user.role)) {
            res.status(403).json({ error: 'Forbidden.' });
            return;
        }
        next();
    };
};

// Usage in routes:
// authorize('Admin')                → admin only
// authorize('Operator', 'Admin')    → either role
// authorize('Tourist')              → tourist only
```

**Why it returns a function:**
`authorize('Admin')` is called when defining the route, not when handling the request. It needs to return the actual middleware function that runs on each request. This pattern is called a middleware factory.

**Why 403 not 401:**
401 means "you aren't logged in". 403 means "you are logged in but you don't have permission". A tourist hitting an admin endpoint is authenticated (401 is fine) but not authorised (403 is correct).

---

### rateLimiter.ts

Limits login attempts to prevent brute force attacks. Applied only to `POST /api/auth/login`.

```ts
import rateLimit from 'express-rate-limit';

export default rateLimit({
    windowMs: 15 * 60 * 1000,   // 15 minutes
    max:      5,                  // 5 attempts per window
    message:  { error: 'Too many attempts. Try again in 15 minutes.' }
});
```

**Why only on login and not all routes:**
Rate limiting every route would break legitimate users making multiple API calls on a single page load. The attack vector is specifically brute-forcing passwords so the limiter belongs only where passwords are checked.

---

## Controllers — `server/controllers/`

### What Controllers Are For

Controllers handle the HTTP layer only. They extract data from the request, call a service, and send a response. No SQL, no business logic, no calculations.

```
controller knows about: req, res, services
controller does not know about: database, SQL, pricing logic
```

### Format

```ts
import { Request, Response } from 'express';
import TourService from '../services/TourService';

const TourController = {

    getAll: async (req: Request, res: Response): Promise<void> => {
        try {
            // 1. extract from request
            const { attrID, page, limit } = req.query;

            // 2. call service
            const tours = await TourService.getAll({
                attrID: attrID as string,
                page:   Number(page)  || 1,
                limit:  Number(limit) || 10
            });

            // 3. send response
            res.status(200).json(tours);
        } catch (err) {
            res.status(500).json({ error: 'Server error.' });
        }
    },

    getOne: async (req: Request, res: Response): Promise<void> => {
        try {
            const tour = await TourService.getByID(Number(req.params.id));
            if (!tour) {
                res.status(404).json({ error: 'Tour not found.' });
                return;
            }
            res.status(200).json(tour);
        } catch (err) {
            res.status(500).json({ error: 'Server error.' });
        }
    },

    create: async (req: Request, res: Response): Promise<void> => {
        try {
            // operatorID comes from JWT, never from req.body
            const operatorID = req.user?.id;
            const tourID     = await TourService.create({ ...req.body, operatorID });
            res.status(201).json({ tourID, message: 'Tour created.' });
        } catch (err) {
            res.status(500).json({ error: 'Server error.' });
        }
    },

    update: async (req: Request, res: Response): Promise<void> => {
        try {
            const result = await TourService.update(
                Number(req.params.id),
                req.user?.id as number,
                req.body
            );
            if (!result.ok) {
                res.status(result.status).json({ error: result.error });
                return;
            }
            res.status(200).json({ message: 'Tour updated.' });
        } catch (err) {
            res.status(500).json({ error: 'Server error.' });
        }
    },

    remove: async (req: Request, res: Response): Promise<void> => {
        try {
            const result = await TourService.remove(
                Number(req.params.id),
                req.user?.id as number
            );
            if (!result.ok) {
                res.status(result.status).json({ error: result.error });
                return;
            }
            res.status(200).json({ message: 'Tour deleted.' });
        } catch (err) {
            res.status(500).json({ error: 'Server error.' });
        }
    }

};

export default TourController;
```

### Controller Rules

**Never put SQL in a controller.**
If you find yourself writing `db.query()` inside a controller, stop and move it to a repository.

**Never put calculations in a controller.**
Pricing, carbon scores, averages — all of that belongs in a service.

**Always wrap in try/catch.**
If an async function throws and you don't catch it, Express hangs and never sends a response.

**Always `return` after sending a response.**
```ts
// WRONG — sends two responses, crashes Node
if (!tour) {
    res.status(404).json({ error: 'Not found.' });
}
res.status(200).json(tour); // ← also runs, headers already sent error

// RIGHT
if (!tour) {
    res.status(404).json({ error: 'Not found.' });
    return;  // ← stops here
}
res.status(200).json(tour);
```

**Never trust user-supplied identity.**
```ts
// WRONG — user could send any operatorID in the body
const operatorID = req.body.operatorID;

// RIGHT — take it from the JWT which the server signed
const operatorID = req.user?.id;
```

---

## Services — `server/services/`

### What Services Are For

Services contain all business logic. They sit between controllers and repositories. They know about business rules but not about HTTP.

```
service knows about: repositories, business rules, other services
service does not know about: req, res, HTTP status codes
```

### Format

```ts
import TourRepository    from '../repositories/TourRepository';
import PricingService    from './PricingService';
import { Tour }          from '../types';

const TourService = {

    getAll: async ({ attrID, page, limit }: {
        attrID?: string;
        page:    number;
        limit:   number;
    }): Promise<Tour[]> => {
        return await TourRepository.findAll({ attrID, page, limit });
    },

    getByID: async (tourID: number): Promise<Tour | null> => {
        return await TourRepository.findByID(tourID);
    },

    create: async (data: {
        attrID:      number;
        operatorID:  number;
        title:       string;
        duration:    number;
        price:       number;
        maxCap:      number;
    }): Promise<number> => {
        return await TourRepository.create(data);
    },

    update: async (
        tourID:     number,
        operatorID: number,
        fields:     Partial<Tour>
    ): Promise<{ ok: boolean; status: number; error?: string }> => {

        // business rule: operators can only edit their own tours
        const tour = await TourRepository.findByID(tourID);
        if (!tour) return { ok: false, status: 404, error: 'Tour not found.' };
        if (tour.operatorID !== operatorID) {
            return { ok: false, status: 403, error: 'Forbidden.' };
        }

        await TourRepository.update(tourID, fields);
        return { ok: true, status: 200 };
    },

    remove: async (
        tourID:     number,
        operatorID: number
    ): Promise<{ ok: boolean; status: number; error?: string }> => {

        const tour = await TourRepository.findByID(tourID);
        if (!tour) return { ok: false, status: 404, error: 'Tour not found.' };
        if (tour.operatorID !== operatorID) {
            return { ok: false, status: 403, error: 'Forbidden.' };
        }

        await TourRepository.remove(tourID);
        return { ok: true, status: 200 };
    }

};

export default TourService;
```

### Service Rules

**Services return data or result objects, never HTTP responses.**
```ts
// WRONG — services don't know about HTTP
return res.status(403).json({ error: 'Forbidden.' });

// RIGHT — return a result the controller interprets
return { ok: false, status: 403, error: 'Forbidden.' };
```

**Business rules live here, nowhere else.**
The operator ownership check belongs in the service because it's a business rule — "operators can only edit their own tours." It doesn't belong in the controller (too high) or repository (too low).

**Services can call other services.**
```ts
// BookingService calls PricingService
const { total, season } = PricingService.calculateTotal(
    tour.price, personCount, tourDate
);
```

---

## Repositories — `server/repositories/`

### What Repositories Are For

Repositories contain all SQL queries. They are the only layer that talks to the database. Everything else calls repositories — nothing else touches `db.query()`.

```
repository knows about: db pool, SQL, table names
repository does not know about: business rules, HTTP, JWT
```

### Format

```ts
import db        from '../db';
import { Tour }  from '../types';

const TourRepository = {

    findAll: async ({ attrID, page = 1, limit = 10 }: {
        attrID?: string;
        page?:   number;
        limit?:  number;
    }): Promise<Tour[]> => {
        const offset = (page - 1) * limit;
        const [rows] = await db.query(`
            SELECT
                t.tourID,
                t.attrID,
                t.operatorID,
                t.title,
                t.duration,
                t.price,
                t.maxCap,
                o.companyName,
                a.title    AS attrTitle,
                ROUND(AVG(r.rating), 1) AS avgRating
            FROM Tour t
            JOIN Operator   o ON t.operatorID = o.operatorID
            JOIN Attraction a ON t.attrID     = a.attrID
            LEFT JOIN Review r ON t.tourID    = r.tourID
            WHERE (? IS NULL OR t.attrID = ?)
            GROUP BY t.tourID
            LIMIT ? OFFSET ?
        `, [attrID ?? null, attrID ?? null, limit, offset]);
        return rows as Tour[];
    },

    findByID: async (tourID: number): Promise<Tour | null> => {
        const [rows] = await db.query(`
            SELECT
                t.*,
                o.companyName,
                a.title AS attrTitle,
                ROUND(AVG(r.rating), 1) AS avgRating
            FROM Tour t
            JOIN Operator   o ON t.operatorID = o.operatorID
            JOIN Attraction a ON t.attrID     = a.attrID
            LEFT JOIN Review r ON t.tourID    = r.tourID
            WHERE t.tourID = ?
            GROUP BY t.tourID
        `, [tourID]);
        const results = rows as Tour[];
        return results[0] || null;
    },

    create: async (data: {
        attrID:     number;
        operatorID: number;
        title:      string;
        duration:   number;
        price:      number;
        maxCap:     number;
    }): Promise<number> => {
        const [result] = await db.query(`
            INSERT INTO Tour (attrID, operatorID, title, duration, price, maxCap)
            VALUES (?, ?, ?, ?, ?, ?)
        `, [data.attrID, data.operatorID, data.title,
            data.duration, data.price, data.maxCap]);
        return (result as any).insertId;
    },

    update: async (tourID: number, fields: Partial<Tour>): Promise<void> => {
        await db.query(`UPDATE Tour SET ? WHERE tourID = ?`, [fields, tourID]);
    },

    remove: async (tourID: number): Promise<void> => {
        await db.query(`DELETE FROM Tour WHERE tourID = ?`, [tourID]);
    }

};

export default TourRepository;
```

### Repository Rules

**Only raw SQL here — no business logic.**
```ts
// WRONG — ownership check is business logic, belongs in service
findByID: async (tourID: number, operatorID: number) => {
    if (tour.operatorID !== operatorID) throw new Error('Forbidden');
}

// RIGHT — just fetch the data, let the service decide what to do with it
findByID: async (tourID: number): Promise<Tour | null> => {
    // just the query
}
```

**Always use parameterised queries — never string concatenation.**
```ts
// WRONG — SQL injection vulnerability
await db.query(`SELECT * FROM Tour WHERE tourID = ${tourID}`);

// RIGHT — parameterised, mysql2 handles escaping
await db.query(`SELECT * FROM Tour WHERE tourID = ?`, [tourID]);
```

**Use LEFT JOIN not JOIN for optional relationships.**
```ts
// avgRating uses LEFT JOIN because a tour might have no reviews yet
// INNER JOIN would exclude tours with zero reviews from results
LEFT JOIN Review r ON t.tourID = r.tourID
```

**Cast query results to your interface type.**
```ts
const [rows] = await db.query(`SELECT ...`);
return rows as Tour[];       // array result
return (rows as Tour[])[0];  // single result
```

mysql2 returns `RowDataPacket[]` which TypeScript doesn't know the shape of. Casting to your interface tells TypeScript what the data looks like downstream.

---

## The Full Layer Summary

```
types/         defines shapes — what data looks like at each boundary
middleware/    gates — verify token, check role, limit requests
routes/        maps URL + method to controller + middleware chain
controllers/   HTTP layer — extract from req, call service, send res
services/      business rules — pricing, ownership, validation logic
repositories/  data layer — all SQL queries, all db.query() calls
```

Every request flows through these layers in order:

```
HTTP Request
    ↓
Route          → which controller handles this?
    ↓
Middleware     → is this person allowed?
    ↓
Controller     → what are they asking for?
    ↓
Service        → is this request valid by business rules?
    ↓
Repository     → what does the database say?
    ↓
Database       → raw rows
    ↑
(same path back — data typed at each layer boundary)
```

Nothing skips a layer. A controller never calls `db.query()`. A repository never checks `req.user`. A service never sends `res.status()`. These rules are what keep the codebase maintainable as it grows.

---
 
# Addendum II — Database Attribute Display Reference
## Every DB Field and Whether It Reaches the Frontend
 
The following tables map every column in every database table to its frontend display status. Three possible values:
 
| Status | Meaning |
|---|---|
| ✅ Displayed | Shown directly to the user on a page |
| ⚙️ Logic only | Sent to frontend but used for logic not display (IDs, ownership checks) |
| 🔒 Internal | Never leaves the server — excluded from all API responses |
 
---
 
## Users
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| userID | INT | ⚙️ Logic only | Used for ownership checks and joins, never shown | All protected pages |
| email | VARCHAR | ✅ Displayed | Shown on profile, used for login | Profile, Login |
| passwordHash | VARCHAR | 🔒 Internal | Never — critical security risk | — |
| fName | VARCHAR | ✅ Displayed | Shown in navbar chip and profile | All pages (navbar) |
| lName | VARCHAR | ✅ Displayed | Shown in profile and booking confirmation | Profile, MyBooking |
| roleID | INT | 🔒 Internal | Raw FK integer — replaced by roleName in responses | — |
| natID | INT | 🔒 Internal | Raw FK integer — used in analytics queries server-side | — |
| createdAt | TIMESTAMP | 🔒 Internal | No page displays account creation date | — |
| updatedAt | TIMESTAMP | 🔒 Internal | Internal audit field only | — |
| active | BOOLEAN | ✅ Displayed | Admin sees suspension status in user manager | Admin Dashboard |
 
---
 
## Role
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| roleID | INT | 🔒 Internal | Raw FK integer — never sent directly | — |
| roleName | VARCHAR | ⚙️ Logic only | Included in JWT payload, drives UI rendering — not displayed as text | All pages |
 
> `roleName` is in the JWT as `role`. The frontend reads it to show/hide elements but the user never sees the word "Tourist" or "Operator" printed on screen.
 
---
 
## Nationality
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| natID | INT | 🔒 Internal | Raw FK integer — used in analytics joins | — |
| cName | VARCHAR | ✅ Displayed | Shown in analytics dashboard breakdown | Dashboard |
| iso | CHAR | ⚙️ Logic only | Used for flag icons or ISO lookups if implemented | Dashboard |
 
---
 
## Attraction
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| attrID | INT | ⚙️ Logic only | Used in tour filtering and navigation links | Home, Details, Tours |
| title | VARCHAR | ✅ Displayed | Shown on attraction cards and detail page header | Home, Details, MyBooking |
| descr | TEXT | ✅ Displayed | Shown on attraction detail page left panel | Details |
| catID | INT | 🔒 Internal | Raw FK integer — replaced by catName in responses | — |
| location | VARCHAR | ✅ Displayed | Shown on cards, detail page, and MyBooking table | Home, Details, MyBooking |
| basePrice | DECIMAL | ✅ Displayed | Shown on detail page and booking page | Details, Booking |
 
---
 
## AttrCategory
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| catID | INT | ⚙️ Logic only | Used as filter parameter `?catID=2` in API calls | Home (filters) |
| catName | VARCHAR | ✅ Displayed | Shown as category label on attraction cards | Home, Details |
 
---
 
## AttrMedia
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| mediaID | INT | 🔒 Internal | Internal identifier, never needed by frontend | — |
| attrID | INT | 🔒 Internal | Internal join field | — |
| mediaPath | VARCHAR | ✅ Displayed | The actual image/video URL rendered on screen | Home, Details |
| mediaType | VARCHAR | ⚙️ Logic only | Frontend uses this to render `<img>` vs `<video>` | Home, Details |
| displayOrder | INT | ⚙️ Logic only | Frontend uses to order images in gallery/carousel | Details |
| alt | VARCHAR | ✅ Displayed | Rendered as `alt=""` attribute on img tags — accessibility | Details |
| uploadedTime | TIMESTAMP | 🔒 Internal | Internal telemetry only | — |
 
---
 
## Operator
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| operatorID | INT | ⚙️ Logic only | Used for filtering operator's own tours | Manage Tour |
| companyName | VARCHAR | ✅ Displayed | Shown on tour cards and detail page | Home, Details, Tours |
| contactEmail | VARCHAR | ✅ Displayed | Shown in admin user manager | Admin Dashboard |
| phoneNum | VARCHAR | ✅ Displayed | Shown in admin user manager | Admin Dashboard |
 
---
 
## Tour
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| tourID | INT | ⚙️ Logic only | Used in booking links, review links, edit links | All tour pages |
| attrID | INT | ⚙️ Logic only | Used for filtering and navigation | Details, Tours |
| operatorID | INT | ⚙️ Logic only | Used for ownership check on edit/delete — not displayed | Manage Tour |
| title | VARCHAR | ✅ Displayed | Shown on tour cards, booking page, MyBooking table | All tour pages |
| duration | INT | ✅ Displayed | Shown as "X hrs" on tour cards and detail page | Details, Tours, Booking |
| price | DECIMAL | ✅ Displayed | Shown on tour cards, booking page total calculation | Tours, Booking |
| maxCap | INT | ⚙️ Logic only | Used in capacity threshold calculation — not displayed raw | Booking (via slots) |
 
> `maxCap` is not shown directly. The frontend shows `slots` from Availability. `maxCap` is used server-side to calculate the capacity warning threshold (`slots / maxCap < 0.10`).
 
---
 
## Booking
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| bookingID | INT | ✅ Displayed | Shown as Booking ID in MyBooking table | MyBooking |
| userID | INT | ⚙️ Logic only | Used to filter `GET /bookings/mine` — not displayed | MyBooking |
| tourID | INT | ⚙️ Logic only | Used for review linking after booking | MyBooking, Review |
| tourDate | DATE | ✅ Displayed | Shown in Date column of MyBooking table | MyBooking |
| bookingDate | TIMESTAMP | ✅ Displayed | Shown as "booked on" in booking confirmation | MyBooking |
| personCount | INT | ✅ Displayed | Shown in Party Size column of MyBooking table | MyBooking |
| price | DECIMAL | ✅ Displayed | Shown as total in MyBooking table and confirmation | MyBooking, Booking |
| status | VARCHAR | ✅ Displayed | Shown as coloured badge (Confirmed/Cancelled/Pending) | MyBooking |
 
> `price` is stored at booking time with the seasonal multiplier already applied. The frontend displays this stored value — it does not recalculate.
 
---
 
## Payment
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| paymentID | INT | 🔒 Internal | Internal identifier — never shown | — |
| bookingID | INT | 🔒 Internal | Internal join field | — |
| amount | DECIMAL | ✅ Displayed | Shown on booking confirmation | Booking confirmation |
| method | VARCHAR | ✅ Displayed | Shown on booking confirmation ("Paid via Visa") | Booking confirmation |
| success | BOOLEAN | ⚙️ Logic only | Determines booking status — not shown directly | Booking |
| date | TIMESTAMP | ✅ Displayed | Shown as payment timestamp on confirmation | Booking confirmation |
 
> `success = FALSE` keeps booking status as `Pending`. The frontend shows the status badge not the raw boolean.
 
---
 
## Review
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| reviewID | INT | ⚙️ Logic only | Needed for future edit/delete actions | Review |
| userID | INT | 🔒 Internal | Internal — replaced by userName for display | — |
| tourID | INT | 🔒 Internal | Internal join field — context already known from URL | — |
| rating | DECIMAL | ✅ Displayed | Rendered as star icons on review cards | Review, Details |
| comment | TEXT | ✅ Displayed | Shown as review text body | Review, Details |
| createdAt | TIMESTAMP | ✅ Displayed | Shown as review date on review cards | Review |
 
> `userID` is never sent in review responses. `userName` (JOINed from Users) is sent instead. The reviewer's identity is shown by name not by ID.
 
---
 
## Availability
 
| Column | Type | Frontend Status | Reason | Page(s) |
|---|---|---|---|---|
| availabilityID | INT | ⚙️ Logic only | Needed for `PUT /api/availability/:id` updates | Manage Tour |
| tourID | INT | 🔒 Internal | Internal — context already known from URL | — |
| date | DATE | ✅ Displayed | Rendered on booking calendar — green = available | Booking |
| slots | INT | ✅ Displayed | Shown as "X spots left" on booking page | Booking |
 
---
 
## Summary by Status
 
### ✅ Displayed — shown directly to users
 
```
Users:        email, fName, lName, active
Attraction:   title, descr, location, basePrice
AttrCategory: catName
AttrMedia:    mediaPath, alt
Operator:     companyName, contactEmail, phoneNum
Tour:         title, duration, price
Booking:      bookingID, tourDate, bookingDate, personCount, price, status
Payment:      amount, method, date
Review:       rating, comment, createdAt
Availability: date, slots
Nationality:  cName
```
 
### ⚙️ Logic only — sent to frontend but not shown as text
 
```
Users:        userID
Role:         roleName (in JWT)
AttrCategory: catID (filter param)
AttrMedia:    mediaType, displayOrder
Operator:     operatorID
Tour:         tourID, attrID, operatorID, maxCap
Booking:      userID, tourID
Payment:      success
Review:       reviewID
Availability: availabilityID
Nationality:  iso
```
 
### 🔒 Internal — never leaves the server
 
```
Users:        passwordHash, roleID, natID, createdAt, updatedAt
Role:         roleID
Nationality:  natID
Attraction:   catID
AttrMedia:    mediaID, attrID, uploadedTime
Operator:     (all columns sent to admin — nothing hidden)
Tour:         (nothing hidden beyond what's listed above)
Booking:      (nothing hidden beyond what's listed above)
Payment:      paymentID, bookingID
Review:       userID, tourID
Availability: tourID
```
 