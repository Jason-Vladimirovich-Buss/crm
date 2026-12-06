# 01 – Architektur & Tech-Stack

> **Umsetzungsstand (03.12.2026):** Abweichend vom ursprünglichen Plan
> - **npm-Workspaces** statt pnpm/Turborepo (keine Zusatzinstallation nötig)
> - Datenbankzugriff über eine **schlanke SQL-Schicht** (`apps/api/src/db`) + SQL-Migrationen statt Drizzle – einfacher, voll kontrollierbar; Drizzle kann später ergänzt werden
> - **Lokal ohne Docker:** PostgreSQL läuft eingebettet (**PGlite**). Mit `DATABASE_URL` wird ohne Codeänderung eine echte PostgreSQL genutzt.
> - Docker Compose (PostgreSQL + Nexus + Caddy) liegt in `docker/`; Redis/MinIO/Worker folgen, sobald Dokumente und Hintergrundjobs gebaut werden (Phase 1)
> - Dokumente: eigene inhaltsadressierte Dateiablage (`FileStore`, SHA-256, schreibgeschützt) statt MinIO – austauschbar gegen S3/Object-Lock
> - Hintergrund-Jobs: Warteschlange in PostgreSQL (`jobs`-Tabelle, `SKIP LOCKED`) statt Redis/BullMQ – ausreichend bis zu mittleren Lasten
> - OCR/PDF komplett in Node.js (Tesseract.js, pdf.js, pdfmake) – kein Gotenberg/OCRmyPDF nötig, läuft offline
> - CRM (Firmen, Personen, Leads, Verkaufschancen) als **geschützte Systemobjekte auf dem Objekt-Baukasten** statt eigener Tabellen – dadurch gelten Akten, Rechte, Suche, Import, Verlauf und eigene Felder automatisch; Fachlogik über Regeln vor dem Speichern (z. B. Pipeline-Wahrscheinlichkeit)
> - E-Mail: IMAP (imapflow), SMTP (nodemailer), Original-Nachrichten in der revisionssicheren Dateiablage
> - Datensicherung als logischer JSON-Export (`apps/api/src/db/backup.ts`) – treiberunabhängig, ermöglicht Umzug lokal ↔ Server

## 1. Systemüberblick

```
 ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐
 │  Browser     │  │ Desktop-App  │  │  PWA Mobile  │  │ Fremdsysteme │
 │ (jedes OS)   │  │ Tauri Win/   │  │ iOS/Android  │  │ Shop, Bank,  │
 │              │  │ macOS/Linux  │  │              │  │ DATEV, ...   │
 └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘
        └─────────────────┴────────┬────────┴─────────────────┘
                                   │ HTTPS (REST + WebSocket)
                           ┌───────▼────────┐
                           │  Caddy (Proxy, │
                           │  TLS, Gzip)    │
                           └───────┬────────┘
                    ┌──────────────┴──────────────┐
            ┌───────▼────────┐            ┌───────▼────────┐
            │ API (NestJS)   │            │ Worker (NestJS)│
            │ Module/Plugins │◄──Redis───►│ BullMQ Jobs    │
            └───┬───────┬────┘            └───┬───────┬────┘
                │       │                     │       │
        ┌───────▼──┐ ┌──▼──────┐       ┌──────▼──┐ ┌──▼──────────┐
        │PostgreSQL│ │ MinIO   │       │ OCR     │ │ ERiC/ELSTER │
        │ Daten    │ │ Dateien │       │(Tesser.)│ │ KoSIT-Valid.│
        └──────────┘ └─────────┘       └─────────┘ └─────────────┘
```

## 2. Tech-Stack im Detail

### Backend
| Bereich | Technologie | Zweck |
|---|---|---|
| Laufzeit | Node.js 22 LTS | |
| Framework | **NestJS** | Modulare Struktur, Dependency Injection, Guards für Rechte |
| ORM | **Drizzle ORM** (alternativ Prisma) | Typsicher, SQL-nah, Migrationen |
| Validierung | **Zod** (geteilt mit Frontend) | Gleiche Regeln in UI und API |
| API | REST (OpenAPI automatisch generiert) + WebSocket für Live-Updates | |
| Jobs | **BullMQ** + Redis | E-Mail-Abruf, OCR, Exporte, Bank, Erinnerungen |
| PDF | **Gotenberg** (HTML → PDF/A) | Rechnungen, Briefe, PDF/A-3 für ZUGFeRD |
| E-Rechnung | eigene XRechnung/ZUGFeRD-Erzeugung + **KoSIT-Validator** (Java-Container) | |
| OCR | **Tesseract** (deu) bzw. OCRmyPDF | Gescannte Dokumente durchsuchbar |
| E-Mail | IMAP/SMTP (ImapFlow, Nodemailer), später Microsoft Graph / Gmail API | |
| ELSTER | **ERiC**-Bibliothek in eigenem Container (C-Bibliothek, Anbindung per FFI oder kleinem Dienst) | |
| Auth | Eigene Sessions + **Argon2**-Passwörter, **2FA (TOTP, Passkeys/WebAuthn)**, später OIDC/SSO (Entra ID, Google) | |

### Frontend
| Bereich | Technologie |
|---|---|
| Framework | **React 19 + Vite + TypeScript** |
| Routing/Daten | TanStack Router + TanStack Query |
| UI | **shadcn/ui** + Tailwind CSS |
| Tabellen | TanStack Table (virtuell, 100.000+ Zeilen) |
| Formulare | React Hook Form + Zod |
| Kalender/Gantt | FullCalendar, eigene Gantt-Komponente oder Frappe Gantt |
| Diagramme | Recharts / ECharts |
| Editor | TipTap (Notizen, Vorlagen) |
| Offline | Service Worker + IndexedDB (PWA, Außendienst) |
| i18n | Deutsch zuerst, Englisch vorbereitet |

### Daten & Infrastruktur
| Bereich | Technologie |
|---|---|
| Datenbank | **PostgreSQL 17** – JSONB für eigene Felder, Volltextsuche, Row-Level-Security pro Mandant |
| Cache/Queue | Redis (bzw. Valkey) |
| Dateien | MinIO (lokal) → S3-kompatibel auf dem Server, Object-Lock für GoBD-Archiv |
| Suche | PostgreSQL FTS → später **Meilisearch** |
| Proxy | **Caddy** (automatisches HTTPS über Let's Encrypt) |
| Container | Docker + Docker Compose |
| Monitoring | Prometheus + Grafana + Loki, Uptime Kuma |
| Fehler | Sentry (selbst gehostet: GlitchTip) |

## 3. Monorepo-Struktur

```
Custom EPR CMR/
├── apps/
│   ├── api/                 # NestJS-Backend
│   │   └── src/
│   │       ├── core/        # Auth, Mandanten, Rechte, Audit, Objekte, Akten, Workflows
│   │       ├── modules/     # Fachmodule (crm, sales, finance, hr, ...)
│   │       ├── integrations/# datev, elster, bank, email, peppol, shops
│   │       └── plugins/     # Plugin-Loader
│   ├── worker/              # Hintergrundjobs
│   ├── web/                 # React-Frontend (auch PWA)
│   └── desktop/             # Tauri-Wrapper
├── packages/
│   ├── shared/              # Typen, Zod-Schemas, Konstanten
│   ├── ui/                  # Gemeinsame UI-Komponenten
│   ├── einvoice/            # XRechnung/ZUGFeRD-Bibliothek
│   └── plugin-sdk/          # SDK für Branchenpakete/Plugins
├── plugins/                 # Branchenpakete (handwerk, immobilien, kanzlei, ...)
├── docker/
│   ├── compose.yml          # Basis (lokal + Server identisch)
│   ├── compose.prod.yml     # Server-Zusätze (Backups, Monitoring)
│   └── caddy/Caddyfile
├── scripts/                 # Setup, Backup, Restore, Seed
├── tests/                   # E2E (Playwright)
└── docs/                    # Diese Planung
```

Werkzeuge: **pnpm** Workspaces + **Turborepo**, ESLint + Prettier, Vitest, Playwright, Husky (Pre-Commit).

## 4. Modularität & Plugins

- Jedes Fachmodul ist ein **NestJS-Modul** mit eigenem Manifest:
  `name, version, abhängigkeiten, objekte, rechte, menüeinträge, einstellungen, migrationen, ereignisse`
- Module können **pro Mandant ein- und ausgeschaltet** werden.
- Module kommunizieren über **Ereignisse** (z. B. `invoice.posted`, `contact.created`), nicht direkt über interne Funktionen → lose Kopplung.
- Branchenpakete nutzen das **Plugin-SDK** und dürfen: Objekte/Felder anlegen, Ansichten, Workflows, Vorlagen, Berichte und eigene API-Endpunkte mitliefern.

## 5. Lokal → Server (ohne Umbau)

| | Lokal | Server |
|---|---|---|
| Start | `docker compose up` | `docker compose -f compose.yml -f compose.prod.yml up -d` |
| Adresse | `http://localhost:8080` | `https://crm.deinefirma.de` |
| HTTPS | nicht nötig | Caddy automatisch |
| Daten | Docker-Volumes auf dem PC | Volumes + tägliche verschlüsselte Backups extern |
| Umzug | `scripts/backup.ps1` → Datei kopieren → `scripts/restore.sh` auf dem Server | |

Konfiguration ausschließlich über `.env`-Dateien (nie im Git).

## 6. Plattformen

| Plattform | Lösung | Hinweis |
|---|---|---|
| Windows / macOS / Linux | Browser **oder** Tauri-Desktop-App | Tauri: ~10 MB, Auto-Update, Systembenachrichtigungen, Dateizugriff (Drag & Drop, Scanner-Ordner) |
| iOS / Android | **PWA** (über Browser installieren) | Push-Benachrichtigungen, Kamera (Belege fotografieren), Offline-Modus |
| Später optional | Tauri Mobile oder Capacitor für App Stores | nur falls Store-Präsenz gewünscht |

## 7. Qualitätsregeln

- Jede Funktion mit **Tests** (Unit für Logik, E2E für wichtige Abläufe wie „Rechnung erstellen → buchen → DATEV-Export“).
- **Datenbank-Migrationen** versioniert, nie manuelle Änderungen.
- **Semantische Versionierung** und Changelog.
- Code-Review vor jedem Merge (auch mit KI-Unterstützung).
- **Barrierefreiheit** (Tastaturbedienung, Kontraste, Screenreader) – Pflicht für Kundenportale (BFSG).
