# Quran Connect

### Full-Stack Academy Management Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Try_it_now-16a34a?style=for-the-badge)](https://quranconnect-operations-demo.adminqc.workers.dev)

Quran Connect is a production-oriented web application designed to streamline the daily operations of an online Quran academy. It centralizes student management, international class scheduling, attendance, reminders, compensation calculations and monthly reporting.

## Live Demo

**[Explore the interactive demo](https://quranconnect-operations-demo.adminqc.workers.dev)**

- No login or installation required.
- Fully interactive administration dashboard.
- Randomly generated synthetic data.
- Changes reset upon refreshing the page.
- Isolated from the production database and backend.

## Key Features

- **International Scheduling:** DST-aware timezone conversion, recurring classes, trial lessons, makeup sessions and multi-day scheduling.
- **Student & Teacher Management:** Individual profiles, teacher assignments, student notes and enrollment management.
- **Attendance Tracking:** Per-occurrence attendance, audit history and automatic makeup balance calculation.
- **Reminders:** WhatsApp contact integration and database-backed reminder synchronization across devices.
- **Student Check-ins:** Configurable monthly targets, feedback notes and progress tracking.
- **Billing:** Configurable eligibility cutoffs, compensation calculations, prorating and immutable invoice snapshots.
- **Reporting:** Automated monthly PDF reports and structured data exports.
- **Security:** Role-based access control, authenticated API endpoints and teacher-specific data isolation.
- **Responsive Interface:** Desktop and mobile support with dark and light themes.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS, JavaScript |
| Backend | ASP.NET Core, C#, Minimal APIs |
| Database | PostgreSQL, Supabase, Entity Framework Core |
| Authentication | Supabase Auth |
| Timezone Management | NodaTime, IANA Timezones |
| Reporting | jsPDF, AutoTable |
| Deployment | Docker, Render, Cloudflare Workers |
| Testing | .NET Console Smoke Tests, Node.js Test Runner |

## Architecture

```mermaid
flowchart TD
    A[React Frontend] --> B[ASP.NET Core API]
    A --> C[Supabase Auth]
    B --> D[Entity Framework Core]
    D --> E[PostgreSQL]
    B --> F[NodaTime Scheduling]
    A --> G[Client-side PDF Reports]
```

The public demo uses a separate frontend build with simulated authentication and an in-memory mock backend. It does not access real student records or production services.

## Engineering Highlights

- Daylight saving time-aware recurring scheduling.
- Atomic multi-day class creation.
- Chronological attendance and makeup reconciliation.
- Immutable, versioned financial records.
- Cross-device reminder persistence.
- Server-side validation and access control.
- Build-time isolation between production and demo environments.

## Project Status

Developed as a real-world operational application, with a publicly accessible interactive demonstration.

The production source code is maintained in a private repository to protect internal business logic and operational information. This repository serves as the public project showcase.

## Developer

**Rahim Hasan**

Full-Stack Development · Software Engineering

[GitHub Profile](https://github.com/rahimh06)
