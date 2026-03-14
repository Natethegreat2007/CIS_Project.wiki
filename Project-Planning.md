# Project Charter
## Tourist Tome — Belize Tourism Board Integrated Destination Management System (IDMS)

---

## Problem Statement

Belize's tourism industry is a major contributor to the national economy, yet information about tourist attractions, tour operators, booking options, sustainability efforts, and visitor analytics is fragmented across multiple platforms. This lack of integration makes it difficult for tourists to plan trips efficiently and for the Belize Tourism Board (BTB) to manage tourism growth sustainably, monitor environmental impact, and make data-driven decisions.

---

## Project Purpose

The purpose of this project is to design and develop a web-based Integrated Destination Management System that centralizes tourism information, supports booking and tour management, provides visitor analytics, and promotes sustainable tourism practices in Belize.

---

## Project Objectives

- Develop an interactive tourist information portal showcasing major attractions and eco-tourism sites in Belize
- Provide a management system for licensed tour operators and guides
- Implement a prototype booking system with seasonal pricing logic
- Deliver an analytics dashboard for tourism planning and decision-making
- Incorporate sustainability and environmental impact monitoring features
- Ensure the system is mobile-responsive and user-friendly

---

## Project Scope

### In Scope
- Web-based application
- Tourist information portal with maps and multimedia content
- Tour operator registration and availability management
- Simulated booking and payment processing
- Visitor analytics dashboard using sample or generated data
- Sustainability monitoring tools (carbon footprint estimation, capacity tracking)
- Emergency services information module
- Multi-language interface (prototype level)

### Out of Scope
- Full real-time integration with government systems
- Live airline reservation systems
- Real financial transactions
- Native mobile applications — mobile compatible, not mobile built

---

## Stakeholders

| Stakeholder | Role |
|---|---|
| Belize Tourism Board | Primary stakeholder |
| Tour operators and guides | System users — operator role |
| Local businesses and accommodation providers | Indirect stakeholders |
| Tourists and visitors | System users — tourist role |
| Project development team | Builders and maintainers |
| Academic supervisors / lecturers | Evaluators |

---

## Team Roles

| Name | Role |
|---|---|
| Nathan Scott | Backend Developer / Team Leader |
| Nicole Burke | Backend Developer |
| Jon Moore | Frontend Developer |
| Jayden Sosa | Frontend Developer |
| Gavin Harban | Database Developer / Designer |

---

## Deliverables

- Project Charter and planning documentation
- Requirements specification (functional and non-functional)
- Feasibility study
- System architecture and database design
- Working web-based prototype
- Final project report and presentation

---

## Assumptions and Constraints

### Assumptions
- Sample or mock data may be used where real APIs are unavailable
- Stakeholders are available for simulated interviews and surveys

### Constraints
- Limited project timeline
- Academic budget constraints
- Restricted access to proprietary tourism and airline systems

---

## Success Criteria

- System meets documented functional requirements
- User interface is intuitive and mobile-responsive
- Core modules are demonstrated successfully
- Documentation is complete and clear

---

## Resource Planning

### Budget Estimation

**Hardware Costs**

| Item | Estimated Cost |
|---|---|
| Raspberry Pi | $120 — $160 |
| Power Supply | $30 |

**Hosting Costs**

| Item | Estimated Cost |
|---|---|
| Domain | $10 — $15 per year |
| Cloud Hosting | $0 — $120 per year |

**Development Costs** *(if outside help is needed)*

| Role | Rate |
|---|---|
| Backend Developer | $10 — $15 / hour |
| Frontend Developer | $10 — $15 / hour |
| Database Developer | $10 — $15 / hour |

**Total Estimate: $190 — $370**

---

## Technology Requirements

| Layer | Technology |
|---|---|
| User Interface | HTML5, CSS3, JavaScript |
| Frameworks & Libraries | React |
| Backend | Node.js / Express, REST API |
| Database | MySQL / PostgreSQL (SQL) |
| Hosting | Raspberry Pi, Cloud VM, or web server |
| Security | Hashing, salting, JWT authentication |

---

## Technical Requirements

### System Architecture

- Client-server architecture due to the web-based nature of the application
- Separated frontend and backend to support a modular, scalable, and maintainable system
- REST API communicates JSON data between the SQL database, client, and server over HTTP
- Separation of concerns allows UI and database/backend to be updated independently

### Hardware

- Server capable of hosting the web application 24/7
- Prototype target: Raspberry Pi with minimum 2GB RAM and 32GB storage running Debian Server
- Additional storage based on service demand
- Client-side access via laptops, desktops, tablets, and smartphones

### Software

- Web server (Nginx / Apache)
- Backend runtime environment (Node.js)
- SQL database system capable of managing map and location data
- Development environment (GitHub, Git, IDEs)

### Other Requirements

- Performance metrics and benchmarks
- Test environments
- Authentication and security (Argon2 hashing and salting)
- Payment processing simulation tools
- Storage efficiency analysis

---

## Risk Assessment

### Technical Risks

**Data Integration Complexity**
Combining fragmented data from multiple sources into a single database could lead to inconsistencies or errors in the prototype.
*Mitigation: Modular API design with strict schema validation.*

**Mobile Compatibility Issues**
Complex features like interactive maps may not work well on older mobile browsers or low-end devices.
*Mitigation: Mobile-first responsive design using React components.*

**Database Deadlocks**
Multiple users accessing the system simultaneously creates risk of data conflicts during real-time booking and pricing updates.
*Mitigation: Transaction isolation levels and proper database indexing.*

---

### Operational & Environmental Risks

**Unreliable Connectivity**
Tourists in remote areas of Belize may experience internet outages and be unable to access emergency services or booking vouchers.
*Mitigation: Lightweight UI design with offline-friendly static content where possible.*

**Inaccurate Mock Data**
Using sample or generated data due to limited access to live government APIs may result in analytics that do not reflect real-world tourism trends.
*Mitigation: Clearly document mock data usage in all demonstrations.*

**Stakeholder Availability**
Limited access to actual tour operators or BTB officials for interviews poses a risk of designing a system that does not fully meet practical industry needs.
*Mitigation: Simulated stakeholder interviews based on documented BTB requirements.*

---

### Project Management Risks

**Scope Creep**
The ambitious feature list — Carbon Tracking, Multi-language support, Analytics, Emergency Module — poses a risk of incomplete modules within the academic timeline.
*Mitigation: Agile sprint prioritization with core features delivered first.*

**Resource Constraints**
With specific roles assigned to each team member, the project faces a single point of failure risk if any member becomes unavailable.
*Mitigation: Cross-training and shared documentation so any member can cover another's area.*

---

## Development Methodology

### Selected Methodology: Agile (Scrum-based)

An Agile development methodology will be used for implementation. Agile was selected for its flexibility, iterative nature, and suitability for projects with evolving requirements and external dependencies.

### Justification

| Reason | Explanation |
|---|---|
| Evolving Requirements | Tourism systems depend on stakeholder input that may change during development |
| Incremental Delivery | Core features are completed first in manageable modules |
| Risk Reduction | Early development of high-risk components like booking logic reduces failure risk |
| Stakeholder Feedback | Regular reviews allow lecturer and stakeholder feedback throughout the lifecycle |
| Time Constraints | Agile prioritization ensures essential features are delivered within academic deadlines |

---

### Agile Framework — Key Roles

| Role | Responsibility |
|---|---|
| Product Owner | Represents stakeholder interests and prioritizes system features |
| Scrum Master | Oversees the Agile process and removes development obstacles |
| Development Team | Responsible for design, coding, testing, and documentation |

---

### Sprint Structure

| Phase | Activity |
|---|---|
| Sprint Duration | 1–2 weeks |
| Sprint Planning | Define sprint goals and select backlog items |
| Development | Design, implementation, and testing |
| Sprint Review | Demonstration of completed features |
| Sprint Retrospective | Reflection and process improvement |

---

### Project Phases

| Sprint | Focus |
|---|---|
| Sprint 1 | Planning, requirements analysis, system architecture, and database design |
| Sprint 2 | Tourist information portal and tour operator management module |
| Sprint 3 | Booking prototype, analytics dashboard, and sustainability monitoring |
| Sprint 4 | Testing, documentation, refinement, and final presentation preparation |

---

## Documentation and Control

Agile artifacts including the product backlog, sprint backlog, and sprint reviews will be maintained throughout the project to track progress and ensure alignment with project objectives.