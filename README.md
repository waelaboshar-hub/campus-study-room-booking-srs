# Campus Study Room Booking System — Software Requirements Specification (SRS)

A comprehensive, industry-standard Software Requirements Specification (SRS v1.0) adapted from **ISO/IEC/IEEE 29148:2018** for a web-based group study room reservation system at Prince Sultan University (SE311).

## Overview
Students frequently lack real-time visibility into study room availability, while library staff need a centralized way to manage schedules, room closures, and booking disruptions. This specification defines **Release 1** of a browser-based booking portal integrated with university identity and email services.

## Key System Capabilities & Business Rules
* **Student Booking Window:** Authenticated students can search available rooms and reserve slots up to **48 hours in advance** for a maximum duration of **2 hours**.
* **Cancellation Policy:** Supports ordinary cancellations up to **30 minutes** before the session start time, plus emergency staff overrides for unexpected room closures.
* **Priority Replacement Queue:** When library staff cancel a reservation due to a room closure, the affected student is automatically placed in a FIFO priority queue (ordered by cancellation timestamp) and receives a timed **10-minute portal hold** when a suitable slot opens.
* **Role-Based Access Control (RBAC):** Strict separation between `Student`, `Authorized Library Staff`, and `Other` roles authenticated via the University Account Service.
* **Compliance & Data Privacy:** Designed with data minimization rules, 180-day historical retention policies, immutable audit logging, and an explicit compliance release gate aligned with the **Saudi Personal Data Protection Law (PDPL)**.

## Specification Architecture & Artifacts
The specification consists of **66 active requirements** categorized by Functional (`FR`), External Interface (`IR`), Data (`DR`), Quality Attribute (`QA`), Constraint (`CON`), and Other (`OR`) identifiers, prioritized using a quantitative **MoSCoW** scoring formula (`SI + BV + U + R + D − E`).

### System Models
* **System Context Model (`M1`):** Defines system boundaries and data flows between Students, Library Staff, University Account Service, and Campus Email Service.
  ![System Context Model](images/M1.png)
* **Use Case Model (`M2`):** Covers 8 core use cases (`UC-01` through `UC-08`) including booking, cancellations, room maintenance, closures, and replacement offer workflows.
  ![Use Case Diagram](images/M2.png)
* **Booking Activity View (`M3`):** Models atomic conflict-rechecking and reservation persistence logic to prevent race conditions and double-bookings.
  ![Activity Diagram](images/M3.png)
* **Domain Conceptual Class Model (`M4`):** Maps 9 core domain entities (`Account`, `Room`, `OperatingInterval`, `RoomClosure`, `Reservation`, `QueueEntry`, `ReplacementPreference`, `ReplacementOffer`, `Notification`, and `AuditEvent`).
  ![Class Diagram](images/M4.png)
* **Replacement Offer State Machine (`M5`):** Models offer lifecycles (`Held`, `Accepted`, `Declined`, `Expired`, `Invalidated`, `DeliveryFailed`, `Withdrawn`) with deterministic guard conditions.
  ![State Machine](images/M5.png)

## Repository Structure
```text
├── docs/
│   └── SE311_SRS_Project.pdf       # Full ISO/IEC/IEEE 29148:2018 SRS Document
├── images/
│   ├── M1.png                      # System Context Diagram
│   ├── M2.png                      # Use Case Diagram
│   ├── M3.png                      # Booking Activity Diagram
│   ├── M4.png                      # Domain Conceptual Class Diagram
│   └── M5.png                      # ReplacementOffer State Machine
└── README.md
