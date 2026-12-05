# Office AI ERP

**A centralised office system for a publishing group: one database, role-based access, and an AI assistant that answers only within each employee's rules.**

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![Client](https://img.shields.io/badge/client%20project-private-informational)
![Demo](https://img.shields.io/badge/demo-on%20request-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![RBAC](https://img.shields.io/badge/access-RBAC-5C2D91)
![WhatsApp](https://img.shields.io/badge/WhatsApp-Business%20API-25D366?logo=whatsapp&logoColor=white)

> **Showcase repository.** This repo is documentation only. The Office AI ERP source code is private and will remain private at the client's request. The product is in development. A walkthrough or demo is available on request (see [Contact](#contact)).

---

## What problem does it solve?

A publishing group runs three operations together: a monthly magazine, a children's magazine, and a university press. Staff work in different departments — accounts, customer management, graphics, writing, composition, editing, proofreading and dispatch — but their records live in separate places.

That creates two everyday problems. People cannot easily find the data they need for their own work. And when records are shared informally, people can see more than they should: salaries, customer lists, unfinished issues, or another department's files.

Customer communication has the same split. WhatsApp and social media messages are handled apart from the orders, subscriptions and deliveries they refer to, so follow-ups depend on whoever happens to remember the latest status.

## The solution

Office AI ERP puts the group's records in **one central database**, reached through a **web app with role-based access control (RBAC)**. Each employee has a profile tied to a role, and can see or change only what that role allows.

An **AI layer** sits on the same database. Staff can ask questions in ordinary language and get answers drawn only from records they are already allowed to see. The assistant does not bypass permissions.

**WhatsApp and social media** for the group's customers are managed from the same records, so messages follow live orders, renewals and deliveries rather than a separate contact list.

The system is designed to run on the client's own infrastructure, including a local GPU server for on-premises tasks such as lighter OCR and face identification.

This repository describes the design. It does not include source code, credentials, staff names, customer data or internal diagrams of the office.

## Roles and permissions

Access is granted by role, not by informal sharing. The client sets the exact permissions; the matrix below is the design view. Real staff names are not used here.

| Role | What this role can typically use |
| --- | --- |
| Boss / Admin | Sets roles and permissions; full operational view of the system |
| Head of Accounts | Accounts, payroll, salaries and financial records |
| Head of Customer Management | Customer records, orders, subscriptions, renewals and delivery |
| Accounts staff | Payroll and accounts data only |
| Customer management and sales | Customers, orders, renewals and delivery status |
| Dispatch and packing | Open orders, sticker printing and packing verification |
| Graphics department | Design files and production assets for their work |
| Writer | Assigned writing work and related editorial material |
| Composer | Composition and typography work in progress |
| Magazine editor | Editor desk for their title: issues, articles and review status |
| Proofreader | The proofreading queue and corrections |
| Other staff | A limited, role-specific view only |

The same rules apply to AI answers. If a role cannot open a record, the assistant will not use that record in a reply.

## Architecture at a glance

```mermaid
flowchart TB
    subgraph People
        U[Staff on laptops, phones and browsers]
    end

    subgraph App[Central web app + RBAC]
        HR[HR, attendance and payroll]
        Sales[Customers, orders, subscriptions and delivery]
        Pack[Sticker printing and packing checks]
        Edit[Editor desk, OCR and proofreading]
        Social[Social and WhatsApp automation]
        KB[AI knowledge base]
    end

    subgraph AI[AI layer]
        LLM[LLM API]
        RAG[RAG with pgvector]
        OCR[Urdu OCR]
        Face[Face ID and small models]
    end

    subgraph Data[Data layer]
        DB[(PostgreSQL + pgvector)]
    end

    subgraph Integrations
        WA[WhatsApp Business API]
        SM[Social integrations]
        CAM[Office cameras]
        GPU[Local GPU server]
    end

    U --> App
    App --> DB
    App <--> AI
    AI --> DB
    Social --> WA
    Social --> SM
    Face --> GPU
    OCR --> GPU
    CAM --> Face
```

A longer overview is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Modules

**HR, attendance and payroll**
- Staff profiles, departments and roles.
- Daily check-in and check-out from an attendance device (fingerprint and/or face).
- Payroll calculated from attendance, with salaries visible only to accounts roles.

**Customers, orders, subscriptions, renewals and delivery**
- One customer record shared by the group's products: magazines, books and related orders.
- Magazine subscriptions with renewal dates, issue delivery and outstanding copies.
- Payments and order status in the same place as the customer.

**Sticker printing and packing verification**
- An order can print its own packing sticker or label.
- A packing-station check confirms that the right items are in the package before dispatch.

**Editor desk, Urdu OCR and proofreading**
- A desk for editors, composers and proofreaders to move an issue through writing, composition and review.
- PDF-to-text and Urdu OCR so printed or scanned pages can be searched and reused.
- A proofreading assistant that works from the queue the proofreader is allowed to see.

**AI knowledge base**
- The AI layer reads approved archives and builds memories and tags.
- Retrieval uses embeddings stored with pgvector, so answers can cite the right material.
- After the first archive pass, only new or changed material is processed.

**Social media and WhatsApp automation**
- Customer and campaign messages are managed from the same database as orders and subscriptions.
- Access is limited to the roles that handle customer communication.

**Camera snapshot face ID attendance**
- Optional office cameras support snapshot face identification: who is present, for how long, and alerts for unrecognised visitors.
- This module is rolled out only after written staff consent and posted notices. See [Privacy and consent](#privacy-and-consent).

## How AI is used

- **Archive reading and knowledge.** An LLM API (the xAI Grok API in this design) reads existing books, pages, images and records, then builds memories and tags. This is a planned first pass over the archive, then an ongoing pass over new or changed material only.
- **Role-scoped answers.** Staff questions are answered with retrieval-augmented generation (RAG) against PostgreSQL and pgvector, filtered by the same RBAC rules as the rest of the app.
- **Urdu OCR.** Printed and scanned Urdu pages are turned into text with Tesseract and, where needed, Google Cloud Vision.
- **On-premises models.** A local GPU server runs smaller models for lighter OCR and related tasks, so not every job has to leave the office.
- **Face identification.** Snapshot face ID uses on-premises software such as CompreFace or Frigate. Biometric templates stay on the office server.
- **Proofreading.** The proofreader's queue can be assisted by the AI layer, still inside that role's permissions.

The AI layer is a component of a system designed by **Shamshad Khalil**. It does not replace editorial or accounts judgement, and it does not grant extra access.

## Tech stack

| Layer | Technology |
| --- | --- |
| Data | PostgreSQL with pgvector |
| Backend | FastAPI |
| Access control | Role-based access control (RBAC) on the server |
| OCR | Tesseract, with Google Cloud Vision where needed |
| Face ID and cameras | CompreFace or Frigate, on a local GPU server |
| Messaging | WhatsApp Business API and social integrations |
| AI | LLM API (xAI Grok API) for archive reading, memories, tags and role-scoped answers |
| Hosting | Client-owned server, with encrypted local and off-site backups |

## Roadmap

The product is in development. Work is planned in five phases:

1. **Foundation.** Central database, user accounts, departments and RBAC. Graphics production tools for the design team. Existing publisher records are imported as read-only; staff work only in the new system.
2. **Attendance and payroll.** Fingerprint and/or face attendance, with payroll calculated from daily records and visible only to accounts roles.
3. **Sales and dispatch.** Customers, orders, magazine subscriptions, renewals and delivery, plus sticker printing, packing verification, and WhatsApp / social messaging from the same records.
4. **Editor tools and AI learning.** Editor desk, Urdu OCR, proofreading, and the first archive pass that builds memories and tags, followed by incremental updates.
5. **Cameras and snapshot face ID.** Office cameras and presence alerts, only after posted notices and written consent from staff.

## Privacy and consent

Biometric attendance and cameras are designed around staff rights, not around collecting as much as possible.

- **Written consent.** Cameras and face identification are not turned on until every member of staff has given written consent.
- **Notices.** Before cameras are installed, the office posts a clear notice: where cameras are, how long recordings are kept, and who may view them.
- **No cameras in private areas.** There are no cameras in washrooms or prayer areas.
- **Retention limits.** Recordings are kept only for a short, stated period, then deleted.
- **On-premises biometrics.** Fingerprint and face templates are encrypted and stored only on the office server. They are not sent to a public cloud.
- **Limited footage access.** Video is visible only to a very small number of authorised people.
- **Unknown visitors.** Alerts for unrecognised people are limited to the entrance and camera views covered by the notice.

## Who is it for?

- Publishing houses and similar organisations that need one system for staff, customers, subscriptions and editorial work.
- Teams that must keep salaries, customer lists and unpublished work visible only to the right roles.
- Offices that want WhatsApp or social follow-ups tied to live operational data.
- Organisations exploring practical AI on their own records, with permissions enforced at every step.

## Important notes

- This product is **in development**. The repository is a design showcase, not a claim that every module is already live.
- **Source code is private** at the client's request. Walkthroughs and demos are available on request.
- This repository contains **no source code, no credentials, no staff names, no customer data and no biometric data**.

## Contact

Designed and built by **Shamshad Khalil**.

- Email: [hello@shamshadkhalil.dev](mailto:hello@shamshadkhalil.dev)
- Website: [shamshadkhalil.dev](https://shamshadkhalil.dev)
- LinkedIn: [linkedin.com/in/shamshad-khalil-7446b1142](https://www.linkedin.com/in/shamshad-khalil-7446b1142/)
- GitHub: [@shamshadkhalil](https://github.com/shamshadkhalil)

## License

Copyright (c) 2026 Shamshad Khalil. All rights reserved. See [LICENSE](LICENSE).
