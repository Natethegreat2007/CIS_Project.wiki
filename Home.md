# 🌿 Tourist Tome Wiki
## Belize Tourism Board — Integrated Destination Management System
 
> A web-based platform centralising tourist attraction information, tour operator management, booking simulation, visitor analytics, sustainability monitoring, and emergency services for Belize's growing tourism industry.
 
---
 
## Quick Links
DOCUMENTATION: https://drive.google.com/file/d/15sOYkUrblFk94hZXSUd3bFvGmW_QuL8r/view
 
| | | |
|---|---|---|
| 🚀 [Setup Guide](Setup-Guide) | 📋 [Project Charter](Project-Charter) | 📄 [Assignment Spec](Assignment-Specification) |
| ⚙️ [API Contract](API-Contract) | 🎨 [Role Views Spec](Role-Views-Spec) | 🗄️ [Database Design](Database-Design) |
| 📐 [Architecture](Architecture-Design) | 📝 [Requirements](Requirements-Gathering) | 🤝 [Contributing](Contributing) |
 
---
 
## The Team
 
| Name | Role |
|---|---|
| Nathan Scott | Backend Developer / Team Leader |
| Nicole Burke | Backend Developer |
| Jon Moore | Frontend Developer |
| Jayden Sosa | Frontend Developer |
| Gavin Harban | Database Developer / Designer |
 
---
 
## Tech Stack
 
| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Node.js, Express.js, TypeScript |
| Database | MySQL |
| Auth | JWT, Argon2 |
| Hosting | Raspberry Pi (Nginx + PM2) |
| Version Control | Git, GitHub |
 
---
 
## System Architecture
 
```
Browser (HTML / CSS / JS)
         ↓ HTTPS
       Nginx :80
      ↙        ↘
 /            /api/
 ↓              ↓
public/      Express :3000
HTML files      ↓
             MySQL
```
 
---
 
## User Roles
 
| Role | Access Level | Primary Pages |
|---|---|---|
| Tourist | Level 3 | Home, Attractions, Tours, Booking, MyBooking, Reviews |
| Operator | Level 2 | Home, Attractions, Manage Tour, Reviews (read only) |
| Admin | Level 1 | All pages + Dashboard, Admin Dashboard |
 
**Demo accounts for testing:**
```
admin@touristtome.bz     /  admin123
operator@touristtome.bz  /  operator123
tourist@touristtome.bz   /  tourist123
```
 
---
 
## API Overview
 
All endpoints prefixed with `/api`. Protected routes require `Authorization: Bearer <token>`.
 
| Resource | Endpoint | Public |
|---|---|---|
| Auth | `/api/auth` | Yes |
| Attractions | `/api/attractions` | Yes |
| Tours | `/api/tours` | Yes |
| Bookings | `/api/bookings` | No |
| Reviews | `/api/reviews` | Yes (read) |
| Operators | `/api/operators` | No |
| Availability | `/api/availability` | Yes |
| Analytics | `/api/analytics` | No |
 
Full details → [API Contract](API-Contract)
 
---
 
## Project Phases
 
| Sprint | Focus | Status |
|---|---|---|
| Sprint 1 | Planning, requirements, architecture, database design | ✅ Done |
| Sprint 2 | Tourist information portal, tour operator management | 🔄 In Progress |
| Sprint 3 | Booking prototype, analytics dashboard, sustainability monitoring | ⏳ Upcoming |
| Sprint 4 | Testing, documentation, refinement, final presentation | ⏳ Upcoming |
 
---
 
## Documentation Index
 
### 📋 Project
- [Home](Home) — You are here
- [Project Charter](Project-Charter) — Objectives, scope, team roles, budget, methodology
- [Assignment Specification](Assignment-Specification) — Original project brief as issued
 
### 📐 Planning
- [Project Planning](Project-Planning) — Sprint planning and task breakdown
- [Requirements Gathering](Requirements-Gathering) — Functional and non-functional requirements, feasibility study
 
### 🎨 Design
- [Design Document](Design-Document) — Full UI, database, architecture, and system specification
- [UI Design](UI-Design) — Page mockups and design decisions
- [Database Design](Database-Design) — Schema, ERD, table descriptions, MySQL DDL
- [Architecture Design](Architecture-Design) — Three-tier architecture, deployment, security
 
### ⚙️ Backend
- [API Contract](API-Contract) — Every endpoint, request/response shapes, which page calls what
- [Role Views Spec](Role-Views-Spec) — Operator and admin UI spec for frontend developers
 
### 🚀 Development
- [Setup Guide](Setup-Guide) — How to run the project locally
- [Contributing](Contributing) — Git workflow, branch rules, commit conventions
 
---
 
## Repository Structure
 
```
CISPROJECT/
├── docs/                    ← all documentation
├── public/                  ← frontend HTML, CSS, JS, images
│   ├── html/
│   └── images/
├── server/                  ← Express backend (TypeScript)
│   ├── server.ts
│   ├── db.ts
│   ├── routes/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── middleware/
│   └── types/
├── database/
│   ├── schema.sql
│   └── seed.sql
├── .env.example
├── tsconfig.json
└── package.json
```
 
---
 
## Getting Started
 
```bash
# Clone the repo
git clone https://github.com/yourrepo/tourist-tome
cd CISPROJECT
 
# Install dependencies
npm install
 
# Set up environment variables
cp .env.example .env
# fill in your database credentials in .env
 
# Set up the database
mysql -u root -p < database/schema.sql
mysql -u root -p touristtome < database/seed.sql
 
# Run the development server
npm run dev
```
 
Full setup instructions → [Setup Guide](Setup-Guide)
 
---
 
*Tourist Tome — Built for the Belize Tourism Board as part of a Computer Information Systems capstone project.*