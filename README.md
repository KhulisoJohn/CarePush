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

📄 [`Documentation/design-thinking-sprint.pdf`](./Documentation/design-thinking-sprint.pdf)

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
