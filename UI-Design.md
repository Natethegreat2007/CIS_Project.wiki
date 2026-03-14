# UI Design
## Tourist Tome — Interface Design Reference
 
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
 
## Design Language
 
| Property | Value |
|---|---|
| Primary colour | Dark green (`#1b4332`) |
| Accent colour | Yellow-gold (`#f9c74f`) |
| Background | Deep forest green with vertical stripe texture |
| Typography | Luckiest Guy (headings), bold sans-serif (body) |
| Style | Adventure / tropical — jungle aesthetic throughout |
| Tone | Engaging, minimalistic, travel-forward |
 
All pages share the same jungle-themed background and colour palette. UI elements use rounded corners, gold accents, and the Tourist Tome toucan mascot appears across key screens.
 
---
 
## Pages
 
---
 
### Login Page
**File:** `public/html/login.html`
**Route:** Entry point — no auth required
 
**Layout:**
```
┌─────────────────────────────────────────┐
│              [LOGO / MASCOT]            │
│                                         │
│               L O G I N                │
│                                         │
│         ┌─────────────────┐             │
│         │     EMAIL       │             │
│         └─────────────────┘             │
│         ┌─────────────────┐             │
│         │    PASSWORD     │             │
│         └─────────────────┘             │
│              [FORGOT]                   │
│                                         │
│  [GO!]                    [REGISTER]    │
└─────────────────────────────────────────┘
```
 
**Description:**
The login page acts as the portal between the website and users. The system uses personal and business emails for entry paired with a user-created password. Two text fields with placeholder hints of `Email` and `Password` handle input. A `FORGOT` button sits below the password field for password recovery. `GO!` submits the login and `REGISTER` redirects to the registration screen.
 
**Elements:**
| Element | Type | Action |
|---|---|---|
| Email | Text input | Auth field |
| Password | Password input | Auth field |
| FORGOT | Button | Password recovery flow |
| GO! | Button (bottom left) | Submit login → `POST /api/auth/login` |
| REGISTER | Button (bottom right) | Redirect to `register.html` |
 
**API call:** `POST /api/auth/login`
 
---
 
### Registration Page
**File:** `public/html/register.html`
**Route:** No auth required
 
**Layout:**
```
┌─────────────────────────────────────────┐
│                                         │
│          REGISTER AND BEGIN             │
│            THE ADVENTURE!              │
│                                         │
│    ┌───────────────────────────────┐    │
│    │      CONTINUE WITH GOOGLE     │    │
│    └───────────────────────────────┘    │
│    ┌───────────────────────────────┐    │
│    │      CONTINUE WITH EMAIL      │    │
│    └───────────────────────────────┘    │
│                                         │
│            [TOUCAN MASCOT]              │
└─────────────────────────────────────────┘
```
 
**Description:**
The registration page contains two buttons allowing users to create accounts via their native email or directly through Google. Once registered, users receive a confirmation email and upon verification are redirected to the login screen.
 
**Elements:**
| Element | Type | Action |
|---|---|---|
| Continue with Google | Button | Google OAuth flow |
| Continue with Email | Button | Expand email/password form → `POST /api/auth/register` |
 
**API call:** `POST /api/auth/register`
 
---
 
### Home Page
**File:** `public/html/home.html`
**Route:** Auth required — all roles
 
**Layout:**
```
┌─────────────────────────────────────────────────────┐
│  HOME   ATTRACTION   MYBOOKING      ☰  [  Search  🔍]│
├─────────────────────────────────────────────────────┤
│  TOP ATTRACTIONS:                                   │
│  ┌───────────┐  ┌───────────┐  ┌───────────┐       │
│  │           │  │           │  │           │       │
│  │  Ruins    │  │ Blue Hole │  │   Reef    │       │
│  └───────────┘  └───────────┘  └───────────┘       │
│                                                     │
│  POPULAR TOURS:                                     │
│  ┌───────┐  ┌───────┐  ┌───────┐  ┌───────┐        │
│  │  (○)  │  │  (○)  │  │  (○)  │  │  (○)  │        │
│  └───────┘  └───────┘  └───────┘  └───────┘        │
└─────────────────────────────────────────────────────┘
```
 
**Description:**
The home screen displays top attractions and the most popular user tours. A search bar sits in the top right and a filters button to its left opens filtering options by location, price range, and category.
 
Hovering over attraction or tour images reveals the name and average user score. Clicking navigates to the details page for that attraction or tour.
 
**Navbar by role:**
| Role | Visible Links |
|---|---|
| Tourist | HOME · MYBOOKING · Search |
| Operator | HOME · ATTRACTION · Search |
| Admin | HOME · ATTRACTION · DASHBOARD · Search |
 
**Elements:**
| Element | Behaviour |
|---|---|
| Top Attractions | Rectangular cards — hover shows name + rating, click goes to `description.html` |
| Popular Tours | Circular cards — hover shows name + rating, click goes to `description.html` |
| Search bar | Filters attractions and tours by keyword |
| Filters button | Dropdown with category, location, price range filters |
| ATTRACTION nav | Operator/Admin only — goes to `managetour.html` |
| MYBOOKING nav | Tourist only — goes to `mybookings.html` |
 
**API calls:**
- `GET /api/attractions` — top attractions
- `GET /api/tours` — popular tours
 
---
 
### Details Page
**File:** `public/html/description.html`
**Route:** Auth required — all roles
 
**Layout:**
```
┌───────────────────────────────────────────────────┐
│  ←   BLUE HOLE          │  AVAILABLE TOURS        │
│                          │  FILTERS ▾              │
│  ┌───────────────────┐   │  ┌──────────────────┐   │
│  │                   │   │  │  TOUR NAME       │   │
│  │   [attraction     │   │  │  description     │ ◄ │►│
│  │    image]         │   │  │  description     │   │
│  │                   │   │  └──────────────────┘   │
│  └───────────────────┘   │  ● ● ● ● ● ● ● ●       │
│                          │  [MORE]        [BOOK]   │
│  The Great Blue Hole     │                         │
│  is one of Belize's...   │  REVIEWS                │
│                          │  ┌──────────────────┐   │
│                          │  │ USERNAME  ★★★★★  │   │
│                          │  │ review text...   │   │
│                          │  └──────────────────┘   │
│                          │              See more..  │
└───────────────────────────────────────────────────┘
```
 
**Description:**
The details page shows detailed information for a specific attraction. The attraction image and description sit on the left. Available tours and reviews sit on the right.
 
Scrolling through tours also updates the displayed review. The `MORE` button expands to the full tours list. `See more` in the reviews section navigates to the full review page. `BOOK` navigates to `bookings.html` for the selected tour.
 
**Elements:**
| Element | Behaviour |
|---|---|
| ← back arrow | Returns to `home.html` |
| Attraction image | Full display of primary attraction media |
| Attraction description | Full text description of the site |
| Tour carousel | Left/right arrows scroll through available tours |
| Tour dots | Indicate current tour position in carousel |
| FILTERS | Dropdown to filter tours by price, duration |
| MORE | Navigates to `tours.html` filtered to this attraction |
| BOOK | Navigates to `bookings.html` for selected tour |
| Reviews section | Shows top review for currently selected tour |
| See more | Navigates to `Review.html` for selected tour |
 
**Operator additions:**
- EDIT TOUR button replaces BOOK on their own tours
- Reviews section is expanded read-only view
 
**API calls:**
- `GET /api/attractions/:id`
- `GET /api/tours?attrID=x`
- `GET /api/reviews/tour/:tourID`
 
---
 
### Tours Page
**File:** `public/html/tours.html`
**Route:** Auth required — all roles
 
**Layout:**
```
┌────────────────────────────────────────────────────┐
│  TOURS   FILTERS ▾                                 │
├──────────────┬──────────────┬──────────────────────┤
│ ┌──────────┐ │ ┌──────────┐ │ ┌──────────┐         │
│ │  (tour   │ │ │  (tour   │ │ │  (tour   │         │
│ │  image)  │ │ │  image)  │ │ │  image)  │         │
│ └──────────┘ │ └──────────┘ │ └──────────┘         │
│  TOUR NAME   │  TOUR NAME   │  TOUR NAME           │
│  description │  description │  description         │
│  description │  description │  description         │
│  description │  description │  description         │
│ [BOOK NOW]   │ [BOOK NOW]   │ [BOOK NOW]           │
├──────────────┼──────────────┼──────────────────────┤
│ ┌──────────┐ │ ┌──────────┐ │ ┌──────────┐         │
│ │  (tour   │ │ │  (tour   │ │ │  (tour   │         │
│ │  image)  │ │ │  image)  │ │ │  image)  │         │
│ └──────────┘ │ └──────────┘ │ └──────────┘         │
│  TOUR NAME   │  TOUR NAME   │  TOUR NAME           │
│ [BOOK NOW]   │ [BOOK NOW]   │ [BOOK NOW]           │
└──────────────┴──────────────┴──────────────────────┘
```
 
**Description:**
The tours page is an extended grid view of all tours for an attraction. Each card shows a circular tour image, tour name, description, and pricing details. `BOOK NOW` navigates to `bookings.html` for that specific tour.
 
**Elements:**
| Element | Behaviour |
|---|---|
| FILTERS dropdown | Filter by price, duration, operator |
| Tour card image | Circular crop of tour photo |
| Tour description | Name, details, price summary |
| BOOK NOW | Tourist only — navigates to `bookings.html` |
| EDIT (operator) | Operator only — navigates to `managetour.html` |
 
**API call:** `GET /api/tours?attrID=x`
 
---
 
### Booking Page
**File:** `public/html/bookings.html`
**Route:** Auth required — Tourist, Admin only
 
**Layout:**
```
┌──────────────────────────────────────────────────────┐
│  BOOKING   MYBOOKING              ☰  [  Search  🔍]  │
├───────────────────────┬──────────────────────────────┤
│  Select tour date:    │  Number of persons           │
│                       │  ┌──────────────┐            │
│  ◄   February 2026  ► │  │  1 person  ▾ │            │
│  S  M  T  W  T  F  S  │  └──────────────┘            │
│  1  2  3  4  5  6  7  │                              │
│  8  9  10 11 12 13 14 │  Availability:               │
│  15 16 17 18 19 20 21 │  ┌──────────────┐            │
│  22 23 24 25 26 27 28 │  │ 12 spots left│            │
│                       │  │ Total: $100  │            │
│  ■ Available          │  └──────────────┘            │
│  □ Unavailable        │                              │
│                       │      [BOOK NOW]              │
│                       │                              │
│                       │  Accepted Payment Methods    │
│                       │  VISA · AMEX · MC · PayPal   │
└───────────────────────┴──────────────────────────────┘
```
 
**Description:**
The booking page allows tourists to select a tour date, specify party size, and view real-time availability and pricing. Total price is calculated with seasonal multiplier applied server-side. Accepted payment methods displayed at bottom.
 
**Elements:**
| Element | Behaviour |
|---|---|
| Calendar | Monthly view — available dates highlighted, unavailable greyed out |
| ◄ ► arrows | Navigate between months |
| Number of persons | Dropdown selector — updates total price |
| Availability panel | Shows spots remaining and calculated total |
| BOOK NOW | Submits booking → `POST /api/bookings` |
| Payment icons | Visual only — Visa, Amex, Mastercard, PayPal |
 
**Seasonal pricing display:**
```
Peak     (Dec, Jan)        → total × 1.25
Standard (all others)      → total × 1.00
Off-Peak (Jun, Jul, Aug)   → total × 0.85
```
 
**API calls:**
- `GET /api/availability/:tourID` — populate calendar
- `POST /api/bookings` — submit booking
 
---
 
### MyBooking Page
**File:** `public/html/mybookings.html`
**Route:** Auth required — Tourist only
 
**Layout:**
```
┌────────────────────────────────────────────────────────────────┐
│  MYBOOKING   HOME   ATTRACTION   REVIEW    ☰  [  Search  🔍]  │
├────────────────────────────────────────────────────────────────┤
│  MY BOOKINGS:                      [Search Bookings  🔍]       │
├────────────┬──────────────┬────────────┬──────┬───────┬────────┤
│ Booking ID │  Tour Name   │ Attraction │ Loc  │ Date  │ Status │
├────────────┼──────────────┼────────────┼──────┼───────┼────────┤
│     1      │ Exploring    │ Xunantunich│ Cayo │Feb 25 │CONFIRM │
│            │ Maya Ruins   │            │      │       │        │
├────────────┼──────────────┼────────────┼──────┼───────┼────────┤
│     2      │ Snorkeling   │ Belize     │ LHR  │Feb 25 │CANCEL  │
│            │ Coral Reef   │ Barrier    │      │       │        │
├────────────┼──────────────┼────────────┼──────┼───────┼────────┤
│     3      │ Blue Hole    │ Great Blue │ LHR  │Feb 25 │PENDING │
│            │ Explore      │ Hole       │      │       │        │
└────────────┴──────────────┴────────────┴──────┴───────┴────────┘
```
 
**Description:**
The MyBooking page is a personal dashboard where tourists view and manage all reserved tours. Status badges use colour coding for instant recognition. A search widget filters bookings by any column.
 
**Status badge colours:**
| Status | Colour |
|---|---|
| CONFIRMED | Green |
| CANCELLED | Red |
| PENDING | Yellow/Orange |
 
**Elements:**
| Element | Behaviour |
|---|---|
| Search Bookings | Filters table rows in real time |
| Table rows | One row per booking |
| Status badge | Colour-coded — Confirmed, Cancelled, Pending |
| Cancel button | Appears on Confirmed and Pending rows → `PATCH /api/bookings/:id/cancel` |
 
**API calls:**
- `GET /api/bookings/mine` — load all bookings
- `PATCH /api/bookings/:id/cancel` — cancel a booking
 
---
 
### Review Page
**File:** `public/html/Review.html`
**Route:** Auth required — all roles (different views)
 
**Layout:**
```
┌──────────────────────────────────────────────────┐
│  REVIEW                                          │
├───────────────────────┬──────────────────────────┤
│  AVERAGE SCORE        │  BARRETTSHO67  ★☆☆☆☆    │
│                       │  I RUINED MY TRIP        │
│  ★ ★ ★ ☆ ☆           ├──────────────────────────┤
│                       │  SOFIA DE PAZ  ★★☆☆☆    │
│  ┌─────────────────┐  │  THE TRIP WAS BAD        │
│  │ REVIEW A SITE   │  ├──────────────────────────┤
│  │ RATING: ★★★★★   │  │  ANDREW CABLE  ★★★★★   │
│  │                 │  │  BEST DAY OF MY VACATION │
│  │ Write your      │  ├──────────────────────────┤
│  │ review...       │  │  EDWARDO COCOM ★★★★★   │
│  │                 │  │  NO CHIHUAHUA IN SIGHT   │
│  └─────────────────┘  ├──────────────────────────┤
│                       │  STACY SUTHERLAND ★★★☆☆ │  ▲
│                       │  WOULD NOT RECOMMEND     │  │
│                       ├──────────────────────────┤  │
│                       │  HILARY ROBERT  ★★☆☆☆   │  │
│                       │  NO WATER WAS OFFERED    │  ▼
└───────────────────────┴──────────────────────────┘
```
 
**Description:**
The review page gives an in-depth look at reviews for a specific tour. The left panel shows the average score prominently and contains the write-a-review form for tourists. The right panel is a scrollable list of all user reviews.
 
Operators see an expanded read-only version without the write form — the left panel instead shows a breakdown of ratings by star count.
 
**Tourist view — left panel:**
| Element | Behaviour |
|---|---|
| Average score stars | Display only — calculated from all reviews |
| Rating input | Interactive star selector (1–5) |
| Review textarea | Free text comment |
| Submit button | `POST /api/reviews` |
 
**Operator view — left panel:**
| Element | Behaviour |
|---|---|
| Average score stars | Display only |
| Rating breakdown | Count of 5★, 4★, 3★, 2★, 1★ reviews |
| No write form | Operators cannot write reviews |
 
**Right panel — all roles:**
| Element | Behaviour |
|---|---|
| Review cards | Username, star rating, comment text |
| Scrollbar | Scroll through all reviews |
 
**API calls:**
- `GET /api/reviews/tour/:tourID` — load reviews and average
- `POST /api/reviews` — submit review (tourist only)
 
---
 
### Manage Tour Page
**File:** `public/html/managetour.html`
**Route:** Auth required — Operator, Admin only
 
**Layout:**
```
┌─────────────────────────────────────────────────────┐
│  ←   MANAGE TOUR                                    │
│                                                     │
│  CREATE / EDIT TOUR                                 │
│                                                     │
│  Price:          Tour name:         Upload images:  │
│  ┌───────────┐   ┌───────────┐      ┌───────────┐   │
│  │  Enter..  │   │  Enter..  │      │           │   │
│  └───────────┘   └───────────┘      │    [📷]   │   │
│                                     │           │   │
│  Duration:       Tour Description:  └───────────┘   │
│  ┌───────────┐   ┌───────────┐                       │
│  │  Enter..  │   │  Enter..  │                       │
│  └───────────┘   └───────────┘                       │
│                                                     │
│  Location:       Max Capacity:                      │
│  ┌───────────┐   ┌───────────┐                       │
│  │  Enter..  │   │  Enter..  │                       │
│  └───────────┘   └───────────┘                       │
│                                                     │
│                          [SAVE TOUR]                │
└─────────────────────────────────────────────────────┘
```
 
**Description:**
The manage tour page allows operators to create and edit tours for attractions they manage. Operators enter price, tour name, description, duration, location, max capacity, and an optional image. Admins can access and edit any tour regardless of operator.
 
**Form fields:**
| Field | Type | Required | API field |
|---|---|---|---|
| Price | Number | Yes | price |
| Tour Name | Text | Yes | title |
| Duration | Number (hours) | Yes | duration |
| Tour Description | Textarea | Yes | descr |
| Location | Text | Yes | location |
| Max Capacity | Number | Yes | maxCap |
| Upload Images | File | No | mediaPath |
 
**API calls:**
- `POST /api/tours` — create new tour
- `PUT /api/tours/:id` — update existing tour
- `DELETE /api/tours/:id` — delete tour
- `POST /api/availability` — add available date
- `PUT /api/availability/:id` — update slot count
 
---
 
### Admin Dashboard Page
**File:** `public/html/admindashboard.html`
**Route:** Auth required — Admin only
 
**Layout:**
```
┌─────────────────────────────────────────────────────┐
│  ←   ADMIN DASHBOARD                               │
│                                                     │
│  CREATE ATTRACTION                                  │
│                                                     │
│  Attraction name:   Attraction Type:               │
│  ┌──────────────┐   ┌──────────────┐               │
│  │   Enter..    │   │   Enter..    │               │
│  └──────────────┘   └──────────────┘               │
│                     Attraction Price:               │
│  Attraction Description:  ┌──────────────┐         │
│  ┌──────────────┐         │   Enter..    │         │
│  │   Enter..    │         └──────────────┘         │
│  └──────────────┘                                   │
│                                    [CREATE]         │
│  USER MANAGER                                       │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐            │
│  │  👤  │  │  👤  │  │  👤  │  │  👤  │            │
│  │ Name │  │ Name │  │ Name │  │ Name │            │
│  │[EDIT]│  │[EDIT]│  │[EDIT]│  │[EDIT]│            │
│  └──────┘  └──────┘  └──────┘  └──────┘            │
└─────────────────────────────────────────────────────┘
```
 
**Description:**
The admin dashboard allows administrators to create attractions and manage operators. The top section is the attraction creation form. The bottom section is the user manager showing all operators with edit capability.
 
**Create Attraction form:**
| Field | Type | Required | API field |
|---|---|---|---|
| Attraction Name | Text | Yes | title |
| Attraction Type | Dropdown | Yes | catID |
| Attraction Description | Textarea | Yes | descr |
| Attraction Price | Number | Yes | basePrice |
 
**User Manager:**
| Element | Behaviour |
|---|---|
| Operator cards | Avatar, name, EDIT button |
| EDIT button | Opens inline edit for company name, email, phone |
 
**API calls:**
- `POST /api/attractions` — create attraction
- `GET /api/operators` — load operator cards
- `PUT /api/operators/:id` — update operator
 
---
 
### Dashboard Page
**File:** `public/html/dashboard.html`
**Route:** Auth required — Admin only
 
**Layout:**
```
┌──────────────────────────────────────────────────┐
│  DASHBOARD                                       │
│                                                  │
│  TOTAL USERS              TOTAL BOOKINGS         │
│  ┌──────────────────┐     ┌──────────────────┐   │
│  │       117        │     │        43        │   │
│  └──────────────────┘     └──────────────────┘   │
│                                                  │
│  MOST POPULAR TOURS                              │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐         │
│  │  (○) │  │  (○) │  │  (○) │  │  (○) │         │
│  └──────┘  └──────┘  └──────┘  └──────┘         │
└──────────────────────────────────────────────────┘
```
 
**Description:**
The dashboard provides a summary of website activity. Total Users shows the count of active tourists and operators (not admins). Total Bookings shows all bookings made. Most Popular Tours shows circular image cards ordered by booking count.
 
**Elements:**
| Element | Data Source | API field |
|---|---|---|
| Total Users | GET /api/analytics/summary | totalUsers |
| Total Bookings | GET /api/analytics/summary | totalBookings |
| Popular Tour cards | GET /api/analytics/summary | popularTours array |
 
**API call:** `GET /api/analytics/summary`
 
---
 
## Page Summary
 
| Page | File | Auth | Roles |
|---|---|---|---|
| Login | login.html | No | All |
| Register | register.html | No | All |
| Home | home.html | Yes | All |
| Details | description.html | Yes | All |
| Tours | tours.html | Yes | All |
| Booking | bookings.html | Yes | Tourist, Admin |
| MyBooking | mybookings.html | Yes | Tourist |
| Review | Review.html | Yes | All (different views) |
| Manage Tour | managetour.html | Yes | Operator, Admin |
| Admin Dashboard | admindashboard.html | Yes | Admin only |
| Dashboard | dashboard.html | Yes | Admin only |
 