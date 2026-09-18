# CarePush — Digital Healthcare Record System

A QR-linked digital patient record system designed to replace slow, paper-based
file retrieval in South African public healthcare facilities. Built by **DTS Team 2**
as part of a Design Thinking Sprint on the challenge: *Improving Access to Healthcare
Services*.

---

## 📌 Table of Contents
- [Problem](#problem)
- [Our Process](#our-process)
- [Key Research Findings](#key-research-findings)
- [Solution](#solution)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Data Flow Diagram](#data-flow-diagram)
- [Infrastructure](#infrastructure)
- [Prototype](#prototype)
- [Presentation](#presentation)
- [Design Thinking Documentation](#design-thinking-documentation)
- [Team](#team)

---

## Problem

Public healthcare patients frequently experience fragmented care and administrative
delays caused by reliance on physical, decentralised record-keeping. Patients become
the sole, unsupported stewards of their own medical histories — leading to recurring
document loss and repeated history-taking at every visit.

**Problem statement:**
> Public healthcare patients frequently experience fragmented care and administrative
> delays due to the current reliance on physical, decentralised record-keeping that
> forces them to serve as the sole, unsupported stewards of their own complex medical
> histories, resulting in recurring document loss and redundant history-taking at
> each visit.

---

## Our Process

This project was built by following the full Design Thinking methodology:

| Phase | Focus | Outcome |
|---|---|---|
| **1. Empathise** | Observations, online research, an 11-response survey | 3 core user insights, empathy map |
| **2. Define** | Persona (Nozipho), theme analysis, prioritisation matrix | POV statement, problem statement, "As-Is" BPMN model |
| **3. Ideate** | 22 brainstormed ideas + SCAMPER | Selected concept: Digital Healthcare Record System |
| **4. Prototype** | Clickable, no-code prototype (Lovable) | 18 screens covering patient, staff, and offline flows |
| **5. Test** | Think-aloud testing with 2 participants | Prioritised iteration plan |

Full write-up of every phase is in [`docs/design-thinking-sprint.pdf`](./docs/design-thinking-sprint.pdf).

---

## Key Research Findings

From an 11-response survey and clinic observations:

- **10/11** respondents said public clinics primarily rely on physical paper files
- **7/11** respondents reported taking **45+ minutes** to retrieve their records
- **10/11** respondents had lost or misplaced a medical document
- **9/11** respondents had arrived at a facility without required documentation
- **10/11** respondents had to repeat their medical history because records weren't available
- **0/11** respondents relied on any clinic-driven reminder system
- **81.8%** wanted clinic/hospital records accessible from their phone

**Biggest bottleneck:** file search and retrieval — the root cause of repeated
history-taking and unpredictable wait times.

---

## Solution

**Digital Healthcare Record System** — a QR-linked digital record that lets:
- **Patients** register once, view their own read-only record, and present a QR
  code at any participating facility
- **Staff** scan a patient's QR code to retrieve their record instantly instead of
  manually searching paper files
- The system to keep working **offline**, syncing changes once connectivity returns

This directly targets the strongest opportunity identified during Define:
> *How might we ensure patients have instant, secure access to their complete
> medical history, regardless of which facility they visit?*

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend framework | ASP.NET Core MVC (C#) |
| Architecture | Onion Architecture (Domain → Application → Infrastructure → Web) |
| Database | PostgreSQL, hosted on **Supabase** |
| ORM | Entity Framework Core (`Npgsql.EntityFrameworkCore.PostgreSQL`) |
| Auth | JWT (staff/patient roles) |
| Email verification | **Brevo** (transactional email API) |
| Containerisation | **Docker** / Docker Compose |
| Prototype (design phase) | Lovable (no-code, clickable) |
| Frontend | Razor Views (MVC) |

---

## Project Structure

```
CarePush.sln
├── src/
│   ├── CarePush.Domain/            # Entities, enums, value objects, interfaces — no dependencies
│   │   ├── Entities/                (Patient, MedicalRecord, Consultation, Appointment, Document, StaffMember, Facility)
│   │   ├── Enums/                   (ConsultationStatus, SyncStatus, AppointmentStatus)
│   │   └── Interfaces/              (IRepository<T>)
│   │
│   ├── CarePush.Application/        # Use cases, DTOs, validation — depends on Domain only
│   │   ├── Interfaces/              (IPatientRepository, IUnitOfWork, IQrCodeService, IEmailService, IOfflineSyncService)
│   │   ├── DTOs/
│   │   ├── UseCases/                 (RegisterPatient, RetrievePatientByQr, CreateConsultation, SyncOfflineChanges)
│   │   ├── Validators/               (FluentValidation)
│   │   └── Mappings/
│   │
│   ├── CarePush.Infrastructure/      # EF Core, Supabase Postgres, external services
│   │   ├── Persistence/
│   │   │   ├── CarePushDbContext.cs
│   │   │   ├── Configurations/       (IEntityTypeConfiguration<T> per entity)
│   │   │   └── Migrations/
│   │   ├── Repositories/             (PatientRepository, MedicalRecordRepository, UnitOfWork)
│   │   ├── Services/
│   │   │   ├── QrCodeService.cs
│   │   │   ├── BrevoEmailService.cs  # email verification
│   │   │   └── OfflineSyncService.cs
│   │   └── DependencyInjection.cs
│   │
│   └── CarePush.Web/                 # MVC — composition root
│       ├── Controllers/              (PatientController, StaffController, ConsultationController, QrScanController, AuthController)
│       ├── Views/
│       ├── ViewModels/
│       ├── wwwroot/
│       └── Program.cs
│
├── tests/
│   ├── CarePush.Domain.Tests/
│   ├── CarePush.Application.Tests/
│   └── CarePush.IntegrationTests/
│
├── docs/
│   └── design-thinking-sprint.pdf
│
├── docker-compose.yml
├── Dockerfile
└── README.md
```

---

## Data Flow Diagram

```mermaid
flowchart TD
    A[Patient opens Web App] --> B[POST /Patient/Register]
    B --> C[Application: RegisterPatientCommand]
    C --> D[(Supabase PostgreSQL)]
    C --> E[Brevo API: Send Verification Email]
    E --> F[Patient Clicks Verification Link]
    F --> D
    D --> G[QR Code Generated & Linked to Patient ID]
    G --> H[Patient Views/Downloads QR Code]

    I[Staff Logs In - JWT Issued] --> J[Staff Scans Patient QR]
    J --> K[Application: RetrievePatientByQrQuery]
    K --> D
    D --> L[Patient Record Returned to Staff View]
    L --> M[Staff Creates Consultation]
    M --> N{Connectivity Available?}
    N -->|Yes| D
    N -->|No| O[Local Offline Store]
    O -->|Connection Restored| P[OfflineSyncService] --> D
```

---

## Infrastructure

- **Docker** — each service (Web app, and a local Postgres for offline dev) runs in its own container via `docker-compose.yml`; production DB is Supabase, so the Postgres container is dev/test-only
- **Supabase** — hosted PostgreSQL database; connection string supplied via environment variable, consumed through `Npgsql`
- **Brevo** — handles transactional email for account/email verification during patient and staff registration
- **Environment variables** (`.env` / `appsettings.Development.json`, never committed):
  ```
  ConnectionStrings__DefaultConnection=Host=...supabase.co;Database=postgres;Username=...;Password=...
  Brevo__ApiKey=...
  Jwt__Secret=...
  Jwt__Issuer=CarePush
  ```

### Example `docker-compose.yml` (dev)
```yaml
version: "3.9"
services:
  web:
    build: .
    ports:
      - "5000:80"
    environment:
      - ConnectionStrings__DefaultConnection=${DEFAULT_CONNECTION}
      - Brevo__ApiKey=${BREVO_API_KEY}
    depends_on:
      - db
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: carepush
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
```

---

## Prototype

🔗 **Live clickable prototype:** https://preview--prototype-buddy-63.lovable.app/

18 screens across three flows:

**Patient flow (1–9):** Landing → Registration → Registration Success → Dashboard →
Health Record → QR Code → Appointments → Document Checklist → Clinic Services

**Staff flow (10–15):** Staff Login → Staff Dashboard → Scan Patient QR → Patient
Record (Staff View) → New Consultation → Record Updated

**Offline reliability (16–18):** Offline Mode → Connection Restored → Sync Complete

Screenshots of all 18 screens are included in the design thinking document
(`docs/design-thinking-sprint.pdf`, Phase 4).

---

## Presentation

- 🎞️ **Slides:** [add link here]
- 🎥 **Presentation video:** [add link here]

---

## Design Thinking Documentation

The complete sprint documentation (Empathise → Define → Ideate → Prototype → Test,
including survey data, affinity mapping, empathy map, BPMN process model, SCAMPER
analysis, testing notes, and iteration plan) is available at:

📄 [`docs/design-thinking-sprint.pdf`](./docs/design-thinking-sprint.pdf)

---

## Team

**DTS Team 2**

---

## Next Steps (from Test phase iteration plan)

- [ ] Add real-time patient self check-in / volume visibility for staff
- [ ] Add scan-to-digitise option for staff who prefer handwritten notes
- [ ] Clarify offline/sync status messaging
- [ ] Add multi-language support
- [ ] Add anonymous consultation/staff feedback feature
