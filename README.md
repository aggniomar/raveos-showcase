# RaveOS

RaveOS is a full-stack web platform for running an electronic music club's events. I built it during my 4th-year engineering internship (EMSI, Computer Science and Networks Engineering) at **Rave Club Morocco**, from July 15 to August 31, 2026.

> **This is a showcase repository.** The source code is kept in a private repository because it was built for the club. It is available on request, so feel free to contact me through my GitHub profile for access or a walkthrough.

## The problem

The club ran its nights through spreadsheets, messages and manual follow-ups. Artist bookings could clash, venue capacity was tracked by hand, and nobody knew for sure which equipment was free on a given date.

RaveOS replaces that with a single source of truth for events, artists, equipment, bookings and tickets. The business rules run on the server: artist scheduling conflicts, venue capacity, and equipment stock by date.

## Features

**Public portal (raver and artist)**
- Discover the club, upcoming raves and news.
- Join a party: browse open events and register for a ticket.
- Book an artist: send a booking request to a DJ or artist.
- Become an artist: apply for an artist profile, which staff approve or reject.
- Privacy and account: consent, personal data export and update, and account deletion requests.

**Back-office (staff, manager and admin)**
- Events: create, edit and delete events, a calendar view, equipment needs per event and capacity tracking.
- Artists: profiles, pricing, booking requests and artist applications.
- Equipment: inventory with availability by date.
- Bookings and tickets with status workflows.
- Dashboard with KPIs and charts.
- User and role management, plus an activity log.

## Roles

Five roles: `USER` (raver), `ARTIST`, `STAFF`, `MANAGER` and `ADMIN`. Ravers and artists use the public portal, while staff, managers and admins work in the back-office with increasing permissions.

Access is enforced twice: on the API with Spring Security and on the routes in the React app.

## Tech stack

| Layer | Technology |
|-------|------------|
| Frontend | React 18, Vite 5, React Router 6, Axios, React Hook Form, Chart.js |
| Backend | Spring Boot 3.3, Java 17, Spring Security, JWT (jjwt), Bean Validation, Lombok |
| Database | MongoDB with Spring Data MongoDB |
| Design | UML with PlantUML: use cases, sequence diagrams, class diagram, data model |

## Architecture

```
React SPA (Vite)  ──HTTP/JSON + JWT──>  Spring Boot REST API  ──>  MongoDB
  route guards by role                    Spring Security filter chain
  Axios client                            controller → service → repository
                                          business rules in the service layer
```

- **Stateless authentication.** Users log in once and get a signed JWT. Every API call carries it, and a security filter checks the token and the user's role before the request reaches a controller.
- **Feature-based packages.** Each domain (events, artists, equipment, bookings, tickets, users) has its own controller, DTOs, entity, repository and service.
- **Server-side business rules.** Booking an artist who is already playing elsewhere, overselling a venue, or assigning equipment that is out on that date is rejected by the API, not just by the UI.
- **Configuration through environment variables.** Database URI, JWT secret and admin credentials are never hard-coded.

## My role

I designed and built the whole platform during the internship: requirements and UML modelling, the MongoDB data model, the Spring Boot REST API with JWT security and role-based access, the React front end, and the internship report.

## Scope and next steps

Online payment, QR-code check-in, automatic emails and automated tests were out of scope for the internship. They are the planned next steps, and none of them requires changing the architecture.

## Author

**Omar Aggni**, 4th-year Computer Science and Networks Engineering student at EMSI.

© 2026 Omar Aggni. All rights reserved.
