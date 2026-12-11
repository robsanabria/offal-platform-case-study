# Offal internal systems platform — case study

> How one developer replaced paper forms and spreadsheets at a meat-processing plant with 20+ internal web apps that share one login, one database and one deploy pipeline.

<p align="right"><a href="README.md">🇦🇷 Versión en español</a></p>

**Role:** sole developer and maintainer (design, build, deploy, support). **Company:** Offal Exp S.A., Buenos Aires, Argentina. **Period:** 2025 – present.

This repository contains **documentation only**. The application code lives in private company repositories.

---

## The problem

The plant ran its day-to-day controls on Microsoft Forms, Excel sheets, PowerApps and paper: label approvals, supplier check-in, truck washing, driver registration, maintenance rounds, purchasing contracts, quality checks on dispatch. Each one had its own list of users, its own copy of the data and nobody could cross-reference anything. Management KPIs were typed by hand every week.

## The approach

Instead of one monolith or twenty unrelated apps, every system follows the **same pattern**, so a new module takes days instead of weeks and anyone who learns one can maintain all of them.

```
User ──▶ Portal (one landing page, cards by permission)
            │
            ├──▶ App Service of the module  (Entra ID single sign-on via Easy Auth)
            │         ├──▶ acceso.Usuarios / acceso.Permisos   who is this person, what role here
            │         └──▶ module's own schema                 the module's data
            │
            └──▶ Per-module integrations:
                   Quality ──────hybrid connection──▶ on-prem ERP SQL (product master data)
                   Logistics ─────────────────────▶ access control SQL, GPS API
                   Suppliers ─────────────────────▶ third-party REST APIs (visitors, HR)
                   KPIs ──────────────────────────▶ Microsoft Graph (SharePoint budgets)
                   Labels ────────────────────────▶ Azure Blob Storage (attachments)
```

### The standard module

| Layer | Choice | Why |
|---|---|---|
| Backend | Node.js + Express, one server per module | Small, boring, easy to hand over |
| Frontend | React + Vite, served as static files by the same Express | One process, one deploy, no CORS |
| Database | **One shared Azure SQL database, one schema per module** | Cross-module queries are possible, cost stays low, modules never touch each other's tables |
| Identity | Azure App Service Authentication (Easy Auth) against Entra ID | Zero password handling in code; one session for all modules |
| Authorization | Central `acceso` schema: users, permissions per app, app catalog | Onboarding someone = one row; the portal and every navbar read the same source |
| Hosting | One Linux App Service per module on a shared plan | Isolation per module, shared cost |
| Deploy | GitHub Actions on push to `main`; `develop` → test environment | Reproducible; `concurrency` guard avoids 409 conflicts on simultaneous deploys |
| Mobile | PWA where the user is on the floor (maintenance rounds, truck wash) | No app store, works on the plant's phones |

Shared pieces live in a `plataforma` repo: templates for a new module, the two-row navbar used everywhere, contextual help component, security defaults (helmet, rate limiting behind a proxy), PR template and ESLint config.

## The modules

| Module | Users | What it replaced |
|---|---|---|
| Portal | Everyone | Bookmarks and "which link was it?" |
| Label control (digital forms) | Quality, IT | Paper approval flow for technical labels, with multi-step sign-off and full traceability |
| Supplier / visitor check-in | Security, HR | Paper logbook at the gate; integrates with the visitor and HR systems |
| Dispatch quality check | Quality, Shipping | Clipboard checklist; reads product master data from the on-prem ERP and keeps a snapshot per record |
| Route sheet | Transport | Printed route sheets |
| Driver registration / logistics | Logistics | Spreadsheet; integrates with access control and GPS |
| Trip invoicing | Transport, Admin | Manual reconciliation of truck trips against the route sheets |
| Purchasing contracts | Purchasing | Excel contract register |
| Budget | Management, Admin | Monthly Excel from SharePoint, now read through Microsoft Graph |
| Management KPIs | Management | Hand-typed weekly dashboard; now reads live from the other modules |
| Truck & ice-factory wash (.NET / Blazor) | Wash bay | Paper wash log; timing per stage, operator assignment |
| Maintenance rounds (engine room) | Maintenance | PowerApp with 14 QR-coded rounds; migrated to a configurable form engine |
| Tool crib | Maintenance | Paper tool loans |
| Printer / scanner checks | IT | Weekly manual check of label printers and barcode readers |
| Users & permissions | IT | SQL inserts by hand; now a screen with audit trail |
| Tunnel entry, ice, quality | Production, Quality | In progress |

## Integrations worth mentioning

- **ERP (on-prem SQL Server) from Azure** through a hybrid connection, with a snapshot strategy so screens keep working when the tunnel is down.
- **Access control (Hikvision) → HR (Humand)**: webhook middleware that turns door events into clock-in/out records.
- **EDI for a retail customer**: fixed-width ORDERS files picked up over SFTP and imported into the ERP; Excel → ORDERS converter for the sales team.
- **Industrial weighing**: dynamic checkweigher project with a PLC vendor; the ERP exposes a SQL view with per-product weight limits and the scale reports weights over RS-232.
- **Microsoft Graph**: budgets read straight from SharePoint, no manual Excel uploads.

## Decisions and lessons

- **Shared database, schema per module** beat "one database per app". Cross-module reporting became trivial and cost stayed flat. The rule "a module never touches another module's tables" is enforced by review, not by the engine, and it has held.
- **Central identity first.** Before the `acceso` schema, every app had its own user table and onboarding was a mess. Moving to one padrón plus Easy Auth removed all password code from the platform.
- **Easy Auth + Front Door bites on POST.** Easy Auth's anti-CSRF rejects POSTs without a Referer or with a Host different from the Origin. Fix: `referrerPolicy: same-origin` and set the origin host header to the custom domain.
- **Never deploy code that assumes a migration already ran.** Verify the schema first, tolerate its absence, check the log afterwards.
- **Preview before merge.** There is no hosted staging for every module, so every PR ships with screenshots of the app running locally.
- **`concurrency` in every workflow.** Two pushes in a row used to produce 409s from App Service; the guard Azure's generated workflow lacks fixed it.
- **Rate limiting behind App Service** needs a key generator that strips the port from `X-Forwarded-For`, or every request counts as a new client.

## By the numbers

| | |
|---|---|
| Modules in production | 15+ |
| Shared Azure SQL schemas | 12+ |
| App Services | one per module, one plan |
| Deploys | GitHub Actions, push to `main` |
| Team | 1 developer, with the IT office for infrastructure and support |

## Stack

Node.js · Express · React · Vite · SQL Server / Azure SQL · Azure App Service · Entra ID / Easy Auth · GitHub Actions · .NET 9 / Blazor · Python · Microsoft Graph · Hybrid Connections · PWA

---

*Written by Roberto Sanabria. Screenshots are redacted where they show production data.*
