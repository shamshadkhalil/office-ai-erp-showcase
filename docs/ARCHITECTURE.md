# Office AI ERP: architecture overview

A deeper description of how Office AI ERP is designed. It explains the system, not the internals, and it contains no source code, credentials, staff names or customer data.

The product is in development. This document is the architecture that the build follows.

## 1. Design goals

- **One record of truth.** Staff, customers, orders, subscriptions, editorial work and customer messages should live in one database, not in separate lists.
- **Permissions first.** Every screen, file and AI answer is filtered by role-based access control (RBAC). A person sees only what their role allows.
- **Three operations, one system.** A monthly magazine, a children's magazine and a university press share the platform, with clear separation where the work itself is separate (for example, each magazine's editor desk).
- **AI that respects the same rules.** The assistant reads approved records and answers in plain language, but it never grants access that the role does not already have.
- **Private by default.** The system is meant to run on the client's own server. Biometric data stays on that server. Source code stays private at the client's request.
- **Consent for cameras and biometrics.** Attendance devices and office cameras are introduced only with written staff consent, posted notices, and clear limits on recording and access.

## 2. The problem in more detail

Publishing work crosses departments every day. Accounts needs attendance to prepare payroll. Customer management needs the latest subscription and delivery status. Editors, writers, composers and proofreaders need a shared view of an issue without opening the whole archive to everyone. Graphics needs its production files. Dispatch needs a packing list that matches the order.

When those records are scattered, two failures show up at once:

- **Too little access.** People waste time asking colleagues for information they should be able to look up inside their own role.
- **Too much access.** Shared folders, exported spreadsheets or a single login can expose salaries, customer lists, or unfinished editorial work.

Customer messaging has the same gap. If WhatsApp and social media are run from a side system, the person sending a message may not see the live order, renewal or delivery state. Follow-ups become informal, and the audit trail is weak.

Office AI ERP is designed to close that gap: one database, one permission model, and one place to ask a question or send a customer message.

## 3. System overview

```mermaid
flowchart TB
    subgraph People
        U[Staff on laptops, phones and browsers]
    end

    subgraph App[Application layer]
        WEB[Central web app]
        RBAC[RBAC: roles, profiles and rules]
        HR[HR, attendance and payroll]
        SALES[Customers, orders, subscriptions, renewals and delivery]
        PACK[Sticker printing and packing verification]
        EDIT[Editor desk]
        OCR[Urdu OCR and PDF-to-text]
        PR[Proofreading]
        SOC[Social and WhatsApp automation]
        KB[Knowledge base: memories and tags]
    end

    subgraph AI[AI layer]
        LLM[LLM API - xAI Grok API]
        RAG[RAG over permitted records]
        VISION[Tesseract and document OCR]
        LOCAL[Small models on a local GPU]
        FACE[Face ID - CompreFace or Frigate]
    end

    subgraph Data[Data layer]
        DB[(PostgreSQL + pgvector)]
        FILES[File archive for pages, books and assets]
        BAK[Encrypted local and off-site backups]
    end

    subgraph Integrations
        ATT[Attendance device]
        WA[WhatsApp Business API]
        SM[Social integrations]
        CAM[Office cameras]
        GPU[Local GPU server]
    end

    U --> WEB
    WEB --> RBAC
    RBAC --> HR
    RBAC --> SALES
    RBAC --> PACK
    RBAC --> EDIT
    RBAC --> OCR
    RBAC --> PR
    RBAC --> SOC
    RBAC --> KB
    ATT --> HR
    HR --> DB
    SALES --> DB
    PACK --> DB
    EDIT --> DB
    OCR --> DB
    PR --> DB
    SOC --> DB
    KB --> DB
    FILES --> DB
    DB --> BAK
    WEB <--> AI
    AI --> DB
    SOC --> WA
    SOC --> SM
    VISION --> GPU
    LOCAL --> GPU
    FACE --> GPU
    CAM --> FACE
```

Staff reach a central web app from everyday devices. The app enforces RBAC before any module reads or writes data. Modules share one PostgreSQL database, with pgvector used for semantic search and retrieval. The AI layer talks only to the app and the database, never around the permission layer. Messaging APIs, attendance hardware, cameras and a local GPU server sit at the edge.

Existing publisher records can be imported as a **read-only** source so history is available without anyone writing back to the old system. Day-to-day work happens only in the new database.

## 4. Main layers

| Layer | Responsibility |
| --- | --- |
| **Clients** | Staff use a browser on a laptop, desktop or phone. There is one web app, not a separate tool for each department. |
| **Application + RBAC** | The FastAPI backend and web app authenticate the user, load their role, and apply permission rules to every request. |
| **Modules** | HR, sales, packing, editorial, knowledge base and messaging features, described in [section 6](#6-modules). |
| **AI layer** | Routes tasks to the LLM API, retrieval, OCR, proofreading assistance, smaller on-premises models, and face identification. |
| **Data layer** | PostgreSQL holds operational records. pgvector stores embeddings for memories, tags and retrieval. A file archive holds pages, books and design assets. Backups are encrypted, local and off-site. |
| **Integrations** | WhatsApp Business API, social platforms, an attendance device, office cameras, and a local GPU server. |

## 5. Roles and permissions

RBAC is not only a department label. Each user has a profile and a role, and the admin (the Boss / Admin role) assigns what that role may read, write or approve.

The design view of the roles is:

| Role | Typical scope | Typically held back |
| --- | --- | --- |
| Boss / Admin | Roles, permissions and a full operational view | Nothing operational; still bound by privacy rules for footage and biometrics |
| Head of Accounts | Accounts, payroll and financial records | Editorial drafts and graphics production files, unless separately granted |
| Head of Customer Management | Customers, orders, subscriptions, renewals and delivery | Payroll and salary data |
| Accounts staff | Payroll and accounts work | Customer exports, unpublished editorial work, graphics files |
| Customer management and sales | Customer and order records needed for sales and follow-up | Salaries and unrelated departmental files |
| Dispatch and packing | Orders to pack, labels and packing checks | Payroll; full customer financial history beyond what packing needs |
| Graphics department | Design files and production assets | Payroll; customer payment details; editorial queues they do not work on |
| Writer | Assigned writing and related material | Other writers' unpublished work unless shared; payroll; full customer lists |
| Composer | Composition and typography jobs | Payroll; customer payment details |
| Magazine editor | Editor desk for their title | Payroll; the other title's private editorial work unless shared |
| Proofreader | Proofreading queue and corrections | Payroll; customer management beyond editorial needs |
| Other staff | A narrow, job-specific view | Everything outside that view |

Two rules cut across every role:

1. **The server enforces access.** Hiding a button in the interface is not enough. The API refuses unauthorised reads and writes.
2. **The AI layer uses the same rules.** A question from an accounts user can draw on payroll data. The same question from a writer cannot.

## 6. Modules

### HR, attendance and payroll

Staff are stored as profiles grouped by department and role. An attendance device at the workplace records check-in and check-out, using fingerprint and/or face recognition depending on the device the client installs.

Payroll is calculated from those attendance records in the central database. Only accounts roles (and Admin) can see salaries and payroll runs. Other staff can see their own attendance as the client decides, but not other people's pay.

### Customers, orders, subscriptions, renewals and delivery

Phase 3 introduces a single customer and sales model for the group's products. A customer can hold magazine subscriptions and other orders in one record.

The module is designed to store:

- Customer profiles and communication preferences
- Orders and payments
- Magazine subscriptions, including renewal dates
- Issue delivery and outstanding copies
- Delivery status that dispatch and customer management can both see, inside their rules

This is also the source of truth for customer messaging, so a WhatsApp or social follow-up can refer to the same renewal or delivery state.

### Sticker printing and packing verification

When an order is ready to pack, the system can print a sticker or label for the package. At the packing station, a verification step checks that the items in the package match the order, so a missing copy or book is caught before dispatch.

Dispatch and packing roles use this module day to day. They do not receive accounts-level access as a side effect of packing.

### Editor desk, Urdu OCR and proofreading

The editor desk is the path an issue takes from writing through composition, proofreading and editorial review.

- **Editors** see the issues and articles for their magazine title, with review status.
- **Writers** see the work assigned to them.
- **Composers** see typography and composition jobs.
- **Proofreaders** see a dedicated queue.

**Urdu OCR and PDF-to-text** turn printed or scanned pages into searchable text, which then feeds both the editor desk and the knowledge base. OCR may run on the local GPU for lighter jobs, or through a document API such as Google Cloud Vision when the page volume or quality needs it. Tesseract is part of the same toolchain.

**Proofreading assistance** can suggest corrections in the proofreader's queue. Earlier corrections can be used to improve later suggestions, once that history has been collected. Suggestions remain under the proofreader's control.

### AI knowledge base, memories and tags

The knowledge base is how the office keeps institutional memory without opening every file to every person.

- An LLM API reads approved archives: books, page images, and records that have been migrated.
- It builds **memories** and **tags** so later questions can find the right material.
- Embeddings are stored with **pgvector** in PostgreSQL.
- The first pass covers the existing archive. After that, only new or changed material is processed, which keeps the ongoing workload smaller.
- Retrieval for a user is filtered by RBAC before any answer is produced.

### Social media and WhatsApp automation

WhatsApp Business API and social integrations are connected to the central database, not run as a side address book. Campaigns, contacts and message metadata belong to the same customer records as orders and subscriptions.

Only the roles that handle customer communication can use this module. Other roles do not see message inboxes just because they can log in.

### Camera snapshot face ID

A later phase can add office cameras and snapshot face identification, used together with the attendance record:

- Who is present, and for how long
- An alert when an unrecognised visitor appears in a covered entrance view

Face identification is designed to run on the local GPU server with software such as CompreFace or Frigate. It is not a reason to place cameras in private areas, and it is not rolled out before consent. The rules are in [section 9](#9-privacy-consent-and-on-premises-data).

## 7. How AI is used

The AI layer is a set of tools inside the product, designed by Shamshad Khalil. It is not the author of the system.

| Use | How it works | Where it runs |
| --- | --- | --- |
| Archive reading, memories and tags | An LLM API (the xAI Grok API in this design) reads approved text and images, then stores memories and tags | Cloud LLM API, with results stored in the office database |
| Role-scoped answers | RAG: the app retrieves only records the user may see, then the LLM answers from that set | App + PostgreSQL / pgvector + LLM API |
| Urdu OCR and PDF-to-text | Tesseract for on-premises OCR; Google Cloud Vision where a hosted document API is the better fit | Local GPU and/or document API |
| Smaller on-premises models | Lighter OCR and similar jobs that should stay in the office | Local GPU server |
| Face identification | Snapshot matching with CompreFace or Frigate | Local GPU server; templates stay on premises |
| Proofreading assistant | Suggestions in the proofreader's queue, using permitted text and past corrections | App + AI layer, RBAC-scoped |

The AI layer does not train a public model on the client's private records as part of this design, and it does not bypass RBAC to give a "helpful" answer.

## 8. Data, backups and integrations

- **PostgreSQL** is the operational database for staff, customers, orders, subscriptions, editorial work and messaging metadata.
- **pgvector** stores embeddings used for memories, tags and retrieval.
- A **file archive** holds page images, books and design assets referenced by the records.
- **Backups** are encrypted, kept locally and copied off-site.
- **Legacy records** from earlier publisher systems can be synced in read-only form for history. They are not the live working copy.
- **WhatsApp Business API** and **social integrations** send and receive customer communication under the messaging module's permissions.
- An **attendance device** and, later, **office cameras** feed HR and presence features only.

No connection strings, host names, internal addresses or file paths are documented in this repository.

## 9. Privacy, consent and on-premises data

Attendance biometrics and cameras are the most sensitive parts of the design. The architecture treats them as a consent project, not only as a technical feature.

- **Written staff consent** is required before cameras or snapshot face identification are used.
- **Posted notices** must state where cameras are, how long recordings are kept, and who may view them, and they must be in place before installation.
- **No cameras in washrooms or prayer areas.**
- **Retention limits:** recordings are kept only for a short, stated period and then deleted.
- **Encrypted biometrics, on premises only:** fingerprint and face templates are encrypted and stored on the office server, not in a public cloud.
- **Limited footage access:** only a very small number of authorised people can view recordings.
- **Visitor alerts** are limited to the entrance and other views covered by the notice.

Ordinary application data (customers, payroll, editorial files) is also protected by RBAC, encrypted backups, and the decision to keep the source code and the production system private.

## 10. Five-phase roadmap

The build is planned as a sequence, so the office gets a usable foundation before later modules are added.

1. **Foundation.** Central database, user accounts, departments and RBAC. Graphics production tools for the design team. Read-only import of existing publisher records. This is the base that every later module depends on.
2. **Attendance and payroll.** Connect the attendance device, record daily check-in and check-out, and calculate payroll in the central database, visible only to accounts roles.
3. **Sales and dispatch.** Customer database, orders, magazine subscriptions, renewals and delivery. Sticker printing and packing verification. WhatsApp and social messaging from the same records.
4. **Editor tools and AI learning.** Editor desk, Urdu OCR, proofreading, and the first archive pass that builds memories and tags, then incremental updates on new or changed material.
5. **Cameras and snapshot face ID.** Office cameras and presence alerts. Notices and written consent come first; the technical work follows.

Later phases assume the earlier ones are in place. For example, packing and WhatsApp messaging need the customer and order records from phase 3, and snapshot face ID needs the consent process as well as the server and attendance foundations.

## 11. Tech stack

| Area | Choice |
| --- | --- |
| Database | PostgreSQL |
| Vectors and retrieval | pgvector |
| Backend API | FastAPI |
| Access control | Server-enforced RBAC |
| OCR | Tesseract; Google Cloud Vision where needed |
| Face ID and camera processing | CompreFace or Frigate on a local GPU server |
| Customer messaging | WhatsApp Business API and social integrations |
| LLM | xAI Grok API, used for archive reading, memories, tags and role-scoped answers |
| Deployment | Client-owned server, encrypted local and off-site backups |

This list is the architecture, not a shopping list. Hardware models, vendors, budgets and deployment locations are intentionally omitted.

## 12. Source code

The source code is private and proprietary, at the client's request. This repository is documentation only.

A walkthrough or demo is available on request from Shamshad Khalil.
