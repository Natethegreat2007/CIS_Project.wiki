# Tourist Tome — Role-Based UI Specification
## Frontend Developer Reference: Operator & Admin Views
---
 
**📋 Project** — [Home](Home) · [Project Charter](Project-Charter) · [Assignment Specification](Assignment-Specification)<br>
**📐 Planning** — [Project Planning](Project-Planning) · [Requirements Gathering](Requirements-Gathering)<br>
**🎨 Design** — [Design Document](Design-Document) · [Database Design](Database-Design) · [Architecture](Architecture-Design) · [UI Design](UI-Design)<br>
**⚙️ Backend** — [API Contract](API-Contract) · [Role Views Spec](Role-Views-Spec)<br>
**🚀 Dev** — [Setup Guide](Setup-Guide) · [Contributing](Contributing)<br>
 
---
This document outlines exactly what needs to be built for the Operator and Admin roles across every page. The Tourist view is the default — everything documented here is what changes, appears, or disappears based on role.
 
---
 
## How Role Detection Works
 
After login the JWT token is stored in session. Every page reads the role from there:
 
```js
const session = TT.auth.session();
const role = session.role; // 'Tourist' | 'Operator' | 'Admin'
```
 
Use `data-role` attributes on HTML elements to show/hide based on role. Add this function to `tt-data.js` and call it on every page load:
 
```js
function applyRoleUI() {
  const session = TT.auth.session();
  if (!session) return;
 
  const role = session.role;
 
  document.querySelectorAll('[data-role="operator"]').forEach(el => {
    el.style.display = (role === 'Operator' || role === 'Admin') ? '' : 'none';
  });
 
  document.querySelectorAll('[data-role="tourist"]').forEach(el => {
    el.style.display = role === 'Tourist' ? '' : 'none';
  });
 
  document.querySelectorAll('[data-role="admin"]').forEach(el => {
    el.style.display = role === 'Admin' ? '' : 'none';
  });
}
```
 
Tag elements in HTML like this:
```html
<button data-role="tourist">BOOK NOW</button>
<button data-role="operator">MANAGE TOUR</button>
<a data-role="admin" href="dashboard.html">DASHBOARD</a>
```
 
---
 
## Page Guards
 
Some pages must redirect users who don't belong there. Put this at the very top of the page script before anything else renders:
 
```js
// managetour.html — operators and admins only
const session = TT.auth.session();
if (!session || session.role === 'Tourist') {
  window.location.href = 'home.html';
}
 
// admindashboard.html and dashboard.html — admin only
const session = TT.auth.session();
if (!session || session.role !== 'Admin') {
  window.location.href = 'home.html';
}
```
 
---
 
## Navbar Changes by Role
 
The navbar is the first thing that changes. Same base navbar, different links visible.
 
```
Tourist:   HOME | MYBOOKING | [search] [filter]
Operator:  HOME | ATTRACTION | [search] [filter]
Admin:     HOME | ATTRACTION | DASHBOARD | [search] [filter]
```
 
### Implementation
 
```html
<nav>
  <!-- visible to all -->
  <a href="home.html">HOME</a>
 
  <!-- operator + admin only -->
  <a href="managetour.html" data-role="operator">ATTRACTION</a>
 
  <!-- admin only -->
  <a href="dashboard.html"     data-role="admin">DASHBOARD</a>
  <a href="admindashboard.html" data-role="admin">ADMIN</a>
 
  <!-- tourist only -->
  <a href="mybookings.html" data-role="tourist">MYBOOKING</a>
 
  <!-- visible to all -->
  <span id="navUser"></span>
  <button id="navLogout">LOGOUT</button>
</nav>
```
 
---
 
## Page by Page Specification
 
---
 
### home.html
 
**What changes for Operator:**
- MYBOOKING nav link hidden
- ATTRACTION nav link visible
- No BOOK button visible on tour cards
- Tour cards show a subtle "Manage" indicator if the tour belongs to the logged-in operator
 
**What changes for Admin:**
- MYBOOKING nav link hidden
- ATTRACTION nav link visible
- DASHBOARD nav link visible
- Full controls visible
 
**Implementation notes:**
```html
<!-- tour card buttons -->
<button data-role="tourist" onclick="goToBooking(tour.id)">BOOK</button>
<button data-role="operator" onclick="goToManage(tour.id)">MANAGE</button>
```
 
---
 
### description.html
 
**Tourist view (default):**
- Attraction image + description on left
- Available tours list on right with BOOK button
- Reviews section below with See More link
- Can navigate to Review page
 
**Operator view — changes:**
- BOOK button hidden on all tours
- Tours that belong to the logged-in operator show an EDIT button instead
- Reviews section is read-only expanded view (no write form)
- Additional panel shows: total bookings for their tours at this attraction
 
```html
<!-- available tours section -->
<div class="tour-card">
  <h3 class="tour-name">Tour Name</h3>
  <p class="tour-desc">Tour description...</p>
 
  <!-- tourist sees this -->
  <button data-role="tourist" onclick="goToBooking()">BOOK</button>
 
  <!-- operator sees this only on their own tours -->
  <button data-role="operator" class="operator-edit-btn" onclick="goToManage()">
    EDIT TOUR
  </button>
</div>
```
 
**Admin view — changes:**
- Sees everything
- Edit Attraction button visible in the attraction header
- Can access manage tour for any tour regardless of operator
 
```html
<!-- attraction header -->
<div class="attraction-header">
  <h1>Blue Hole</h1>
  <button data-role="admin" onclick="goToEditAttraction()">EDIT ATTRACTION</button>
</div>
```
 
---
 
### tours.html
 
**Tourist view (default):**
- Grid of tour cards
- Each card has BOOK NOW button
- Filter dropdown at top
 
**Operator view — changes:**
- BOOK NOW button hidden
- Tours belonging to the logged-in operator show EDIT button
- Tours from other operators show no action button
- ADD TOUR button visible at top of page
 
```html
<!-- page header -->
<div class="tours-header">
  <h1>TOURS</h1>
  <div class="filters-dropdown">FILTERS</div>
 
  <!-- operator only -->
  <button data-role="operator" onclick="goToCreateTour()">+ ADD TOUR</button>
</div>
 
<!-- tour card -->
<div class="tour-card">
  <img src="..." />
  <h3>Tour Name</h3>
  <p>Tour description...</p>
 
  <!-- tourist -->
  <button data-role="tourist" onclick="goToBooking()">BOOK NOW</button>
 
  <!-- operator - only shown on their own tours, hide on others -->
  <button class="operator-only-btn" onclick="goToManage()">EDIT</button>
</div>
```
 
**Note for dev:** The operator EDIT button should only appear on tours where `tour.operatorID === session.operatorID`. Hide it entirely on other operators' tours — don't grey it out, just don't show it.
 
---
 
### bookings.html
 
**Tourist view (default):**
- Full booking experience — calendar, person count, price, payment, BOOK NOW
 
**Operator view:**
- Redirect to home.html immediately
- Operators do not book tours
 
**Admin view:**
- Full access — admins can book on behalf of testing
 
**Page guard:**
```js
const session = TT.auth.session();
if (session && session.role === 'Operator') {
  window.location.href = 'home.html';
}
```
 
---
 
### mybookings.html
 
**Tourist view (default):**
- Table of own bookings only
- Columns: Booking ID | Tour Name | Attraction | Location | Date | Party Size | Status
- Status badge: CONFIRMED (green) | CANCELLED (red) | PENDING (yellow)
- Cancel button on rows where status is Confirmed or Pending
- Search bookings widget
 
**Operator view:**
- Redirect to home.html
- Operators don't have bookings
 
**Admin view:**
- Same page but shows ALL bookings system-wide
- Additional column: User Name
- No cancel button (admins manage from admin dashboard)
- Export or filter by status option
 
```html
<!-- table header -->
<tr>
  <th>Booking ID</th>
  <th data-role="admin">User</th>  <!-- hidden for tourists -->
  <th>Tour Name</th>
  <th>Attraction</th>
  <th>Location</th>
  <th>Date</th>
  <th>Party Size</th>
  <th>Status</th>
  <th data-role="tourist">Action</th>  <!-- cancel button column, tourist only -->
</tr>
```
 
---
 
### Review.html
 
**Tourist view (default):**
- Average score stars displayed prominently
- Scrollable list of all reviews on the right
- Write a review form on the left (rating + comment + submit)
 
**Operator view — changes:**
- No write review form
- Full expanded review list takes full width
- Average score displayed prominently
- Reviews are for their tours — this is their feedback dashboard
- Operator sees this as a read-only analytics view of customer feedback
 
```html
<!-- left panel -->
<div class="review-left">
  <div class="avg-score">
    <h2>AVERAGE SCORE</h2>
    <!-- star display -->
  </div>
 
  <!-- tourist only — write review form -->
  <div data-role="tourist" class="write-review">
    <h3>REVIEW A SITE</h3>
    <div class="star-rating-input"><!-- interactive stars --></div>
    <textarea placeholder="Write your review..."></textarea>
    <button>SUBMIT</button>
  </div>
 
  <!-- operator only — summary stats -->
  <div data-role="operator" class="review-summary">
    <p>Total Reviews: <strong id="totalReviews"></strong></p>
    <p>5 Star: <strong id="fiveStar"></strong></p>
    <p>4 Star: <strong id="fourStar"></strong></p>
    <p>3 Star: <strong id="threeStar"></strong></p>
    <p>2 Star: <strong id="twoStar"></strong></p>
    <p>1 Star: <strong id="oneStar"></strong></p>
  </div>
</div>
 
<!-- right panel — same for all roles -->
<div class="review-right">
  <!-- scrollable list of reviews -->
</div>
```
 
---
 
### managetour.html — OPERATOR PRIMARY PAGE
 
This is the main page operators use. Tourists and unauthenticated users are redirected away.
 
**Page guard:**
```js
const session = TT.auth.session();
if (!session || session.role === 'Tourist') {
  window.location.href = 'home.html';
}
```
 
**What this page contains:**
 
```
┌─────────────────────────────────────────────┐
│  ← MANAGE TOUR                              │
│                                             │
│  MY TOURS                    [+ CREATE NEW] │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐       │
│  │ Tour 1  │ │ Tour 2  │ │ Tour 3  │       │
│  │ [EDIT]  │ │ [EDIT]  │ │ [EDIT]  │       │
│  │[DELETE] │ │[DELETE] │ │[DELETE] │       │
│  └─────────┘ └─────────┘ └─────────┘       │
│                                             │
│  CREATE / EDIT TOUR                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
│  │ Price    │  │ Tour Name│  │  Upload  │  │
│  │ Enter..  │  │ Enter..  │  │  Image   │  │
│  └──────────┘  └──────────┘  │   [📷]   │  │
│  ┌──────────┐  ┌──────────┐  └──────────┘  │
│  │ Duration │  │ Tour Desc│                 │
│  │ Enter..  │  │ Enter..  │                 │
│  └──────────┘  └──────────┘                 │
│  ┌──────────┐  ┌──────────┐                 │
│  │ Location │  │ Max Cap  │                 │
│  │ Enter..  │  │ Enter..  │                 │
│  └──────────┘  └──────────┘                 │
│                                             │
│  AVAILABILITY                               │
│  ┌──────────┐  ┌──────────┐  [ADD DATE]    │
│  │ Date     │  │ Slots    │                 │
│  │ Pick date│  │ Enter..  │                 │
│  └──────────┘  └──────────┘                 │
│                                             │
│               [SAVE TOUR]                   │
└─────────────────────────────────────────────┘
```
 
**Fields in the create/edit form:**
 
| Field | Type | Validation | API field |
|---|---|---|---|
| Tour Name | text input | required | title |
| Tour Description | textarea | required | descr |
| Price | number input | required, ≥ 0 | price |
| Duration | number input | required, > 0, hours | duration |
| Location | text input | required | location |
| Max Capacity | number input | required, > 0 | maxCap |
| Attraction | dropdown | required, from GET /api/attractions | attrID |
| Image | file upload | optional, image files only | mediaPath |
 
**Availability section:**
 
| Field | Type | Validation |
|---|---|---|
| Date | date picker | required, future dates only |
| Slots | number input | required, > 0, ≤ maxCap |
 
**Behaviour:**
- Clicking EDIT on an existing tour populates the form with that tour's data
- Clicking CREATE NEW clears the form
- SAVE TOUR either POSTs (new) or PUTs (existing) to the API
- DELETE prompts a confirmation before calling DELETE /api/tours/:id
- Attraction dropdown populated from GET /api/attractions on page load
 
**Admin behaviour on this page:**
- Admin sees ALL operators' tours, not just their own
- Dropdown to filter by operator at the top
- Can edit or delete any tour
 
---
 
### admindashboard.html — ADMIN ONLY
 
**Page guard:**
```js
const session = TT.auth.session();
if (!session || session.role !== 'Admin') {
  window.location.href = 'home.html';
}
```
 
**What this page contains:**
 
```
┌─────────────────────────────────────────────┐
│  ADMIN DASHBOARD                            │
│                                             │
│  CREATE ATTRACTION                          │
│  ┌──────────────┐  ┌──────────────┐         │
│  │ Attraction   │  │ Attraction   │         │
│  │ Name         │  │ Type         │         │
│  │ Enter..      │  │ Enter..      │         │
│  └──────────────┘  └──────────────┘         │
│  ┌──────────────────────────────────┐        │
│  │ Attraction Description           │        │
│  │ Enter..                          │        │
│  └──────────────────────────────────┘        │
│  ┌──────────────┐                            │
│  │ Base Price   │           [CREATE]         │
│  │ Enter..      │                            │
│  └──────────────┘                            │
│                                             │
│  USER MANAGER                               │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ 👤   │ │ 👤   │ │ 👤   │ │ 👤   │       │
│  │ Name │ │ Name │ │ Name │ │ Name │       │
│  │[EDIT]│ │[EDIT]│ │[EDIT]│ │[EDIT]│       │
│  └──────┘ └──────┘ └──────┘ └──────┘       │
└─────────────────────────────────────────────┘
```
 
**Create Attraction form fields:**
 
| Field | Type | Validation | API field |
|---|---|---|---|
| Attraction Name | text input | required | title |
| Attraction Type | dropdown | required (Archaeological, Marine, Wildlife, Cultural) | catID |
| Attraction Description | textarea | required | descr |
| Base Price | number input | required, ≥ 0 | basePrice |
| Location | text input | required | location |
 
**User Manager section:**
- Displays all operators fetched from GET /api/operators
- Each card shows operator name and avatar placeholder
- EDIT button opens an inline edit form or modal with:
  - Company name
  - Contact email
  - Phone number
  - Save button → PUT /api/operators/:id
 
**Behaviour:**
- CREATE button → POST /api/attractions
- On success, show confirmation and clear form
- User manager cards fetched from GET /api/operators on page load
- EDIT inline — no page navigation, edit in place
 
---
 
### dashboard.html — ADMIN ONLY
 
**Page guard:**
```js
const session = TT.auth.session();
if (!session || session.role !== 'Admin') {
  window.location.href = 'home.html';
}
```
 
**What this page contains:**
 
```
┌─────────────────────────────────────────────┐
│  DASHBOARD                                  │
│                                             │
│  TOTAL USERS          TOTAL BOOKINGS        │
│  ┌─────────────┐      ┌─────────────┐       │
│  │     117     │      │      43     │       │
│  └─────────────┘      └─────────────┘       │
│                                             │
│  MOST POPULAR TOURS                         │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐       │
│  │  🌊  │ │  🏛  │ │  🐠  │ │  🌿  │       │
│  └──────┘ └──────┘ └──────┘ └──────┘       │
│                                             │
└─────────────────────────────────────────────┘
```
 
**Data sources:**
 
| UI Element | API Call | Field |
|---|---|---|
| Total Users count | GET /api/analytics/summary | totalUsers |
| Total Bookings count | GET /api/analytics/summary | totalBookings |
| Popular tour images | GET /api/analytics/summary | popularTours array |
 
**Behaviour:**
- All data fetched from GET /api/analytics/summary on page load
- Popular tours shown as circular image cards matching the home page style
- Clicking a popular tour card navigates to description.html for that tour
- Numbers animate counting up on load (nice touch if time allows)
 
---
 
## Quick Reference — What Each Role Can Do
 
| Action | Tourist | Operator | Admin |
|---|---|---|---|
| Browse attractions | ✓ | ✓ | ✓ |
| Browse tours | ✓ | ✓ | ✓ |
| Book a tour | ✓ | ✗ | ✓ |
| Cancel own booking | ✓ | ✗ | ✓ |
| View own bookings | ✓ | ✗ | ✓ |
| View all bookings | ✗ | ✗ | ✓ |
| Write a review | ✓ | ✗ | ✗ |
| Read reviews | ✓ | ✓ | ✓ |
| Create a tour | ✗ | ✓ (own) | ✓ (any) |
| Edit a tour | ✗ | ✓ (own) | ✓ (any) |
| Delete a tour | ✗ | ✓ (own) | ✓ (any) |
| Manage availability | ✗ | ✓ (own) | ✓ (any) |
| Create attraction | ✗ | ✗ | ✓ |
| Edit attraction | ✗ | ✗ | ✓ |
| Manage operators | ✗ | ✗ | ✓ |
| View analytics | ✗ | ✗ | ✓ |
| Access dashboard | ✗ | ✗ | ✓ |
 
---
 
## Pages Each Role Can Access
 
| Page | Tourist | Operator | Admin |
|---|---|---|---|
| login.html | ✓ | ✓ | ✓ |
| register.html | ✓ | ✓ | ✓ |
| home.html | ✓ | ✓ | ✓ |
| description.html | ✓ | ✓ | ✓ |
| tours.html | ✓ | ✓ | ✓ |
| bookings.html | ✓ | ✗ redirect | ✓ |
| mybookings.html | ✓ | ✗ redirect | ✓ |
| Review.html | ✓ | ✓ (read only) | ✓ |
| managetour.html | ✗ redirect | ✓ | ✓ |
| admindashboard.html | ✗ redirect | ✗ redirect | ✓ |
| dashboard.html | ✗ redirect | ✗ redirect | ✓ |
 
---
 
## Notes for Frontend Devs
 
**Do not build separate pages for each role.** The same HTML files serve all three roles. Use `data-role` attributes and the `applyRoleUI()` function to show and hide elements. Page guards handle access control.
 
**Always check role before rendering sensitive UI.** Don't just hide buttons — make sure the JS logic also doesn't execute. A tourist shouldn't be able to trigger a tour creation even if they somehow see the button.
 
**Operator ID matters.** When showing EDIT/DELETE buttons on tours for operators, check that the tour's `operatorID` matches the logged-in operator's ID before showing those controls. The API will also enforce this server-side but don't show the button if it's not their tour.
 
**The API enforces everything server-side.** Role-based UI is UX — it makes the experience clean. But the backend middleware is the real security. If someone bypasses the frontend they still can't call protected endpoints without the right role in their JWT.
 
**Test all three roles in Postman before touching the frontend.** Use the three demo accounts:
```
admin@touristtome.bz    / admin123
operator@touristtome.bz / operator123
tourist@touristtome.bz  / tourist123
```
 