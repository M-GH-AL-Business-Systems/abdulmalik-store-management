# Abdulmalik Store Management System

<p align="center">
  <strong>نظام إدارة متجر عبدالملك للاتصالات والإلكترونيات</strong>
  <br />
  Arabic-first · Local-first · Windows Desktop · Prototype
</p>

<p align="center">
  <strong>Project status: Initial / Experimental Version</strong>
</p>

> **Status statement:** This repository contains an initial experimental version. It is not a completed commercial product and is not represented as production-ready. The implemented scope described below is limited to what can be traced to the current source code, database migrations, and tests.

---

## Table of contents

- [1. Product identity](#1-product-identity)
- [2. Project overview](#2-project-overview)
- [3. Current status and evidence policy](#3-current-status-and-evidence-policy)
- [4. Problem context and intended value](#4-problem-context-and-intended-value)
- [5. Current implemented scope](#5-current-implemented-scope)
- [6. Planned or incomplete areas](#6-planned-or-incomplete-areas)
- [7. Technology stack](#7-technology-stack)
- [8. System architecture](#8-system-architecture)
- [9. Repository structure](#9-repository-structure)
- [10. Data model and persistence](#10-data-model-and-persistence)
- [11. Point-of-sale workflow](#11-point-of-sale-workflow)
- [12. Development environment](#12-development-environment)
- [13. Installation and local development](#13-installation-and-local-development)
- [14. Quality checks and tests](#14-quality-checks-and-tests)
- [15. Security, privacy, and data safety](#15-security-privacy-and-data-safety)
- [16. Known limitations and technical risks](#16-known-limitations-and-technical-risks)
- [17. Roadmap boundaries](#17-roadmap-boundaries)
- [18. Contribution and change policy](#18-contribution-and-change-policy)
- [19. Licensing and provenance](#19-licensing-and-provenance)
- [20. Project documentation](#20-project-documentation)
- [21. M.GH.AL Technology Ecosystem](#21-mghal-technology-ecosystem)
- [22. References](#22-references)

---

## 1. Product identity

| Field | Information |
|---|---|
| Product name in repository documentation | **Abdulmalik Store Management System** |
| In-application Arabic identity | **عبدالملك للاتصالات والإلكترونيات** |
| Repository | [abdulmalik-store-management](https://github.com/M-GH-AL-Business-Systems/abdulmalik-store-management) |
| Product category | Store-management desktop application |
| Business context | Telecommunications and electronics retail |
| Primary interface direction | Arabic / RTL |
| Intended desktop platform | Windows |
| Application shell | Tauri 2 |
| Current lifecycle state | Initial / experimental version |
| Data model | Local SQLite database |
| Network dependency for the local database | Not required for the local Tauri database path |

The product identity is independent. Its name, interface, and product-specific decisions are not replaced by the name of the parent organization.

## 2. Project overview

Abdulmalik Store Management System is an early-stage desktop application foundation for a telecommunications and electronics store. The current codebase combines a React and TypeScript interface with a Tauri desktop shell and a local SQLite persistence layer.

The repository includes an initial product catalog and stock-management path, together with a point-of-sale workflow that records a sale and related inventory effects in a database transaction. The current application also contains navigation or placeholder screens for business areas that have not yet been implemented as complete operational workflows.

The project is structured as a local-first application: the SQLite database is accessed through the Tauri runtime. Running the Vite interface in an ordinary browser is a development preview and does not provide the same local database capabilities.

### Design direction

- Arabic-first user experience and right-to-left layout.
- Desktop-first workflow for a single local store context.
- Local persistence through SQLite.
- Separation between interface components and data-access modules.
- Incremental implementation with explicit boundaries between available functionality and future modules.

These are project design decisions, not claims of completed enterprise functionality.

## 3. Current status and evidence policy

<details>
<summary><strong>Authoritative lifecycle classification</strong></summary>

**Initial version / experimental prototype.**

The current repository must not be described as a finished product, a production-ready system, or a commercially validated deployment.

</details>

This README uses three evidence categories:

1. **Implemented in source:** a behavior can be followed to application code and its data-access path.
2. **Present as schema or interface only:** a database table, navigation item, component shell, or placeholder exists, but a complete user workflow has not been demonstrated.
3. **Planned:** an item is described in the roadmap or project goals but is not implemented in the current application.

A file, table, route, label, or menu item alone does not establish that a feature is operational. Likewise, a CI workflow definition does not prove that the latest CI run passed.

No customer count, sales volume, deployment count, performance benchmark, certification, or independent security assessment is claimed by this README.

## 4. Problem context and intended value

Small telecommunications and electronics retailers may need to coordinate product records, stock quantities, and sales without relying on several disconnected records or continuous internet connectivity.

The project explores a local desktop foundation for these workflows. The initial technical value is to connect product lookup and sale recording to local persistence, while keeping inventory changes associated with the sale operation.

This is a design motivation, not a claim that a field study has measured the problem or established quantified business impact. No survey, customer interview dataset, controlled experiment, or before-and-after operational measurement is included in the repository evidence reviewed for this documentation.

## 5. Current implemented scope

The following items are traceable to the current application source and database access modules:

### 5.1 Product catalog and inventory foundation

- Read product records from the local database when running in the Tauri environment.
- Create product records through the product data-access module.
- Store product attributes such as SKU, barcode, category, brand, pricing fields, and quantity where supported by the current schema.
- List and search products.
- Search products using identifying text and barcode-related fields.
- Display low-stock information in the dashboard where the current query and UI provide it.

Relevant source areas include:

- `src/lib/products.ts`
- `src/lib/database.ts`
- `src/App.tsx`
- `database/migrations/`

### 5.2 Initial point-of-sale workflow

The current point-of-sale component provides an initial workflow for:

- Finding a product.
- Adding products to a sale cart.
- Adjusting quantities.
- Applying a discount within the implemented validation rules.
- Entering the amount received.
- Calculating the displayed total and change.
- Submitting the sale through the sales service.
- Displaying the resulting invoice information for printing.

Relevant source areas include:

- `src/components/PointOfSale.tsx`
- `src/lib/sales.ts`
- `src/lib/validation.test.ts`

### 5.3 Transactional sale persistence

The sale service uses a SQLite transaction for the sale operation. The current implementation begins a write transaction, checks product availability, records the sale header and sale items, updates product quantities, records stock movement and payment information, writes an audit event, and commits. On an error, the transaction is rolled back.

This describes the observed code path; it is not a claim that every financial, inventory, cancellation, or concurrency scenario has been exhaustively tested.

### 5.4 Browser preview boundary

The application can be started through Vite for interface development. The browser preview does not provide the local Tauri SQL database runtime. Database-backed workflows therefore require the desktop runtime.

## 6. Planned or incomplete areas

The repository includes product goals and database structures that extend beyond the currently demonstrated workflows. The following must not be presented as completed modules solely because related tables, navigation items, or roadmap entries exist.

| Area | Current documentation classification |
|---|---|
| Customer management | Schema or planned area; complete workflow not established |
| Supplier management | Schema or planned area; complete workflow not established |
| Purchasing and receiving | Schema or planned area; complete workflow not established |
| Returns | Schema or planned area; complete workflow not established |
| Repairs and warranty | Schema or planned area; complete workflow not established |
| Staff accounts and permissions | Not established as a complete implemented module |
| Accounting and double-entry bookkeeping | Not established as implemented |
| Financial and operational reporting | Placeholder / incomplete |
| Cash sessions and reconciliation | Schema presence does not establish a complete workflow |
| Backup and restore | No verified operational recovery procedure established |
| Cloud synchronization | Future direction, not current functionality |
| Multi-branch operation | Future direction, not current functionality |
| Mobile or e-commerce applications | Future direction, not current functionality |

The roadmap is maintained separately in [docs/ROADMAP.md](docs/ROADMAP.md). Its entries should be treated as planned work until implementation and verification evidence is available.

## 7. Technology stack

The following technologies are identified by the repository manifests and configuration:

| Layer | Technology | Role |
|---|---|---|
| Desktop application shell | Tauri 2 | Native desktop host |
| Native layer | Rust | Tauri application layer |
| UI library | React 19 | Component-based interface |
| Programming language | TypeScript | UI and application logic |
| Development server and bundler | Vite 6 | Local development and web build |
| Local database | SQLite | Persistent local data |
| Database integration | Tauri SQL plugin | SQLite access from the desktop runtime |
| Test framework | Vitest | JavaScript/TypeScript unit tests |
| Icons | Lucide React | Interface iconography |
| Automation | GitHub Actions | Configured CI checks |

Exact dependency versions are defined in `package.json`, the lockfile, and the Rust manifests. This README intentionally does not duplicate version numbers that can become stale.

## 8. System architecture

### 8.1 High-level component view

```mermaid
flowchart TD
    Operator[Store operator] --> UI[React and TypeScript UI]
    UI --> App[Application components]
    App --> ProductService[Product service]
    App --> POS[Point of Sale component]
    POS --> SalesService[Sales service]
    ProductService --> SQL[Tauri SQL plugin]
    SalesService --> SQL
    SQL --> SQLite[(Local SQLite database)]
    Tauri[Tauri 2 and Rust host] --> SQL
    Browser[Vite browser preview] -. UI preview only .-> UI
    Browser -. no local Tauri database runtime .-> SQL
```

### 8.2 Architecture boundaries

- The UI presents product and sale workflows.
- Product and sales modules encapsulate database operations used by those workflows.
- The Tauri runtime provides the native desktop context and local SQL plugin integration.
- SQLite stores local application data.
- Browser preview is useful for interface work but is not equivalent to the desktop runtime.

The diagram is a high-level view of the source paths identified in the repository. It does not claim the presence of a remote API, cloud service, multi-tenant backend, or synchronization service.

## 9. Repository structure

The main source areas include:

| Path | Purpose |
|---|---|
| `src/` | React application and UI components |
| `src/components/` | Interface components, including the point-of-sale view |
| `src/lib/` | Data access, business logic, and validation |
| `src-tauri/` | Tauri and Rust desktop application configuration |
| `database/migrations/` | Versioned SQLite schema migrations |
| `docs/` | Architecture, domain model, security, roadmap, and research documentation |
| `.github/workflows/` | CI workflow definitions |
| `package.json` | JavaScript package scripts and dependencies |

This is a functional orientation, not a complete inventory of every file. The repository tree remains the authoritative source for current paths.

## 10. Data model and persistence

The database is SQLite and is initialized through versioned SQL migrations. The migration directory contains structures for several business domains, including products, categories, units, stock movements, customers, suppliers, sales, sale items, payments, repairs, purchases, purchase items, returns, and cash sessions.

**Important:** database schema presence is not equivalent to an implemented user-facing module. The operational scope must be verified from the UI, services, and tests for each workflow.

### Data integrity considerations

- Product and sale operations should preserve consistent stock values.
- Sale persistence is performed through a transaction in the current sales service.
- Posted financial or inventory records should not be silently deleted.
- Schema changes should be introduced through reviewed migrations.
- Backups must be validated through restoration tests.
- Financial calculations require a deliberate currency and rounding policy before accounting use.

The current schema uses SQLite numeric fields for monetary values in places. A production accounting design should evaluate integer minor units or an explicitly specified decimal strategy before relying on those values for high-integrity financial calculations.

## 11. Point-of-sale workflow

The source-level sale path can be summarized as follows:

```mermaid
sequenceDiagram
    actor Cashier
    participant UI as Point of Sale UI
    participant S as Sales service
    participant DB as SQLite
    Cashier->>UI: Select products and quantities
    Cashier->>UI: Enter discount and amount received
    UI->>S: Submit sale
    S->>DB: BEGIN IMMEDIATE
    S->>DB: Validate product availability
    S->>DB: Insert sale header and items
    S->>DB: Update product quantities
    S->>DB: Insert stock movements
    S->>DB: Insert payment and audit event
    S->>DB: COMMIT
    S-->>UI: Return invoice details
    UI-->>Cashier: Display printable invoice
```

The diagram represents the current intended code path in the sales service. It does not establish that all exceptional cases, simultaneous sales, refunds, or accounting reconciliation have been verified.

## 12. Development environment

### Prerequisites

- Node.js LTS compatible with the repository's tooling.
- pnpm.
- Rust stable toolchain.
- Tauri prerequisites for the target operating system.
- Windows environment for validating the intended Windows desktop build.

Use the versions and package manager specified by the repository manifests and lockfile. Avoid changing dependency versions as part of documentation-only work.

## 13. Installation and local development

Clone the repository:

```bash
git clone https://github.com/M-GH-AL-Business-Systems/abdulmalik-store-management.git
cd abdulmalik-store-management
```

Install dependencies:

```bash
pnpm install
```

Run the Vite interface preview:

```bash
pnpm dev
```

Run the Tauri desktop application:

```bash
pnpm tauri dev
```

Run the repository-defined checks:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
```

Build the desktop application on a correctly configured Windows environment:

```bash
pnpm tauri build
```

These commands describe the scripts and intended development workflow. They are not a statement that the commands were executed successfully during this documentation update.

## 14. Quality checks and tests

The repository includes a Vitest test file for validation behavior, and a GitHub Actions workflow defining quality checks such as linting, type checking, tests, and build steps.

### Verification policy

A verification report should identify:

- Commit SHA tested.
- Operating system and runtime versions.
- Exact command executed.
- Exit code and result.
- Relevant CI run URL.
- Known skipped tests or environment limitations.

The presence of `.github/workflows/ci.yml` is evidence of configured automation, not evidence of a passing CI run. No new build, test, or Windows installer validation is claimed by this README change.

## 15. Security, privacy, and data safety

This application may eventually process store, customer, sales, and inventory information. Until the security and operational controls are implemented and verified, use only synthetic development data.

### Minimum handling rules

- Never commit credentials, API keys, database secrets, or private customer information.
- Do not use real customer or financial data in tests or screenshots.
- Review database access and input validation when adding new workflows.
- Preserve auditability for posted sales and stock movements.
- Do not hard-delete posted financial or inventory events as a substitute for correction workflows.
- Test backups by restoring them into an isolated environment.
- Review the Tauri permission and capability configuration before adding native commands or plugins.
- Review dependencies and security advisories before releases.
- Do not claim security certification or a completed penetration test without independent evidence.

See [docs/SECURITY.md](docs/SECURITY.md) for the repository's security guidance.

## 16. Known limitations and technical risks

The following limitations are visible from the current implementation scope and should remain explicit:

1. Database-backed workflows depend on the Tauri runtime; browser preview is not a full application environment.
2. Customer, supplier, purchasing, repairs, returns, and cash-session schemas do not prove complete workflows.
3. Authentication and role-based access control are not established as complete application features.
4. A complete accounting ledger and double-entry workflow are not established.
5. A verified backup and disaster-recovery process is not established.
6. Monetary storage and rounding need a formal design before accounting-grade use.
7. Tax handling in the current sale path is not evidence of a configurable tax engine.
8. Automated tests visible in the repository cover only a limited portion of the business domain.
9. No independent penetration test, performance benchmark, or production deployment certification is claimed here.

These limitations describe the reviewed repository state and should be revisited as implementation changes.

## 17. Roadmap boundaries

The roadmap may include future work such as:

- Completing customer and supplier workflows.
- Purchasing, receiving, and supplier balances.
- Returns and controlled correction operations.
- Repair and warranty lifecycle.
- User authentication and role-based permissions.
- Accounting and cash reconciliation.
- Operational reporting.
- Backup, restore, and data migration procedures.
- Improved automated integration testing.
- Optional synchronization and multi-branch capabilities.

Roadmap items are not current product claims. Each item should move to implemented status only after code, tests, documentation, and acceptance evidence are available.

## 18. Contribution and change policy

Contributions should preserve the prototype's explicit scope and data integrity.

Before submitting a change:

1. Review the architecture, domain model, security guidance, and roadmap.
2. Keep database changes in versioned migrations.
3. Add tests for new business logic and transaction boundaries.
4. Avoid introducing destructive data operations.
5. Document limitations and assumptions.
6. Do not add third-party code without reviewing its license and attribution requirements.
7. Do not represent a planned workflow as implemented.

Suggested change process:

- Create a focused branch.
- Keep changes scoped to one concern.
- Run relevant checks.
- Explain schema or behavior changes.
- Submit a pull request for review.
- Do not merge without repository-owner approval.

## 19. Licensing and provenance

No root-level license grant is asserted by this README. A repository's visibility or ownership does not by itself establish permission for third parties to copy, modify, or redistribute its code.

Before distribution or reuse:

- Review the repository's actual license files and notices.
- Preserve copyright notices and third-party attributions.
- Review dependency licenses.
- Record the provenance of imported or adapted code.
- Do not add or replace a license without the rights holder's authorization.

This README does not claim that all code is exclusively owned by the organization or by the developer. The rights status must be determined from the source history, contributions, and applicable license notices.

## 20. Project documentation

| Document | Purpose |
|---|---|
| [Architecture](docs/ARCHITECTURE.md) | System structure and technical boundaries |
| [Domain model](docs/DOMAIN-MODEL.md) | Business entities and data concepts |
| [Security](docs/SECURITY.md) | Security and data-safety guidance |
| [Roadmap](docs/ROADMAP.md) | Planned and incomplete work |
| [Research study](docs/research/PROJECT_STUDY.md) | Fourteen-axis technical and research study |

## 21. M.GH.AL Technology Ecosystem

**Part of the M.GH.AL Technology Ecosystem.**

**Developed and maintained by Mohammed Ghaleb Alaosimi.**

This project is one independent product within the wider ecosystem. Its product identity, name, and interface remain distinct from the organization and other products.

| Official profile | Link |
|---|---|
| Portfolio | https://mghalaosimi-web.vercel.app |
| GitHub | https://github.com/mghalaosimi-web |
| LinkedIn | https://www.linkedin.com/in/mohammed-alaosimi-038155443/ |
| ORCID | https://orcid.org/0009-0000-6007-3170 |
| Credly | https://www.credly.com/users/mohammed-ghaleb-al-aosimi |
| Instagram | https://www.instagram.com/q_v94/ |
| TikTok | https://www.tiktok.com/@m.gh.al.2006 |

## 22. References

### Project sources

- [Repository](https://github.com/M-GH-AL-Business-Systems/abdulmalik-store-management)
- [Architecture document](docs/ARCHITECTURE.md)
- [Domain model](docs/DOMAIN-MODEL.md)
- [Security document](docs/SECURITY.md)
- [Roadmap](docs/ROADMAP.md)
- [Database migrations](database/migrations/)
- [CI workflow](.github/workflows/ci.yml)

### Official technical documentation

- [React documentation](https://react.dev/learn)
- [TypeScript documentation](https://www.typescriptlang.org/docs/)
- [Vite documentation](https://vite.dev/guide/)
- [Tauri 2 documentation](https://v2.tauri.app/)
- [SQLite documentation](https://www.sqlite.org/docs.html)
- [Vitest documentation](https://vitest.dev/guide/)

---

*This document describes the repository as reviewed for the current documentation change. Update the implementation status only when supported by source code, tests, and review evidence.*
