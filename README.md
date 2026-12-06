# Quran Connect Operations

### Full-Stack Academy Management Platform

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_Portal-16a34a?style=for-the-badge)](https://quranconnect-operations-demo.adminqc.workers.dev)

Quran Connect Operations is a full-stack operations management platform developed for [Quran Connect](https://quranconnect.co), an online Quran academy. It centralizes student management, international class scheduling, attendance, reminders, compensation calculations and monthly reporting.

## Live Demo

**[Explore the interactive demo](https://quranconnect-operations-demo.adminqc.workers.dev)**

- No login or installation required.
- Interactive administration dashboard.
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

## Application Screenshots

All screenshots contain synthetic demonstration data.

### Weekly Scheduling

<img width="100%" alt="Weekly teaching calendar" src="https://github.com/user-attachments/assets/669ac072-dcd5-4f39-ace8-8286113d8b38" />

### International Class Scheduling

![International Class Scheduling](screenshots/create-class.webp)

### Student Management

![Student Management Dashboard](screenshots/students.webp)

### Attendance & Audit History

![Attendance Tracking and Audit History](screenshots/attendance-history.webp)

### Invoice & Compensation Calculator

![Invoice and Billing Calculator](screenshots/billing.webp)

### Monthly Reporting

![Monthly Report Preview](screenshots/monthly-report.webp)

The platform generates mobile-friendly PDF reports combining compensation calculations, attendance statistics, student check-ins and individual billing breakdowns.

**[View Example Monthly Report (PDF)](samples/sample-monthly-report.pdf)**

<details>
<summary><strong>Additional Screenshots</strong></summary>

### Daily Schedule & Attendance

![Daily Attendance](screenshots/daily-attendance.webp)

### Teacher Management

![Teacher Management](screenshots/teachers.webp)

### Add Student

![Add Student Modal](screenshots/add-student.webp)

### Edit Student

![Edit Student Modal](screenshots/edit-student.webp)

### Upcoming Class Reminders

![Upcoming Class Reminders](screenshots/reminders.webp)

</details>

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

### Production Environment

```mermaid
flowchart TD
    A[React Frontend] --> B[ASP.NET Core API]
    A --> C[Supabase Auth]
    B --> D[Entity Framework Core]
    D --> E[PostgreSQL]
    B --> F[NodaTime Scheduling]
    A --> G[Client-side PDF Reports]
```

### Demo Environment

```mermaid
flowchart TD
    A[Public Demo - Cloudflare Workers] --> B[React Frontend]
    B --> C[Simulated Authentication]
    B --> D[In-memory Mock Backend]
    D --> E[Seeded Synthetic Data]
    B --> F[Client-side PDF Reports]
```

The public demo uses a separate frontend build with simulated authentication and an in-memory mock backend. It does not access real student records or production services.

## Engineering Highlights

- Daylight saving time-aware recurring scheduling.
- Atomic multi-day class creation.
- Chronological attendance and makeup reconciliation.
- Immutable, versioned financial records.
- Cross-device reminder persistence.
- Server-side validation and role-based access control.
- Build-time isolation between production and demo environments.
- Reproducible synthetic datasets using seeded generation.
- Client-side PDF generation without external reporting services.

## Project Status

Developed and deployed as a real-world operational application for an online Quran academy, with a publicly accessible interactive demonstration.

The production source code is maintained in a private repository to protect internal business logic and operational information. This repository serves as the public project showcase.

## Links

- **[Interactive Portal Demo](https://quranconnect-operations-demo.adminqc.workers.dev)**
- **[Official Academy Website](https://quranconnect.co)**
- **[Example Monthly Report](samples/sample-monthly-report.pdf)**

## Developer

**Rahim Hasan**

Full-Stack Development · Software Engineering

[GitHub Profile](https://github.com/rahimh06)
