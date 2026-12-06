# Custom ERP/CRM – Gesamtplanung

> Arbeitstitel: **„Nexus“** (Name frei änderbar)
> Stand: 02.12.2026 · Status: Planung

## Vision

Eine **einzige Plattform**, mit der jedes Unternehmen – egal welche Branche und Größe – **alle Bereiche** verwalten kann:
Kunden, Akten, Dokumente, Verkauf, Rechnungen, Finanzen, Personal, Lager, Projekte, Service und mehr.
Voll konform mit **deutschen Pflichten** (GoBD, E-Rechnung, DSGVO, DATEV, ELSTER).

## Leitprinzipien

1. **Baukasten statt Festprogrammierung** – Objekte, Felder, Akten, Abläufe und Rechte werden im System *konfiguriert*. Neue Bereiche entstehen überwiegend ohne Code.
2. **Lokal zuerst, Server später – ohne Umbau** – identisches Docker-Setup auf dem PC und auf dem Server.
3. **Jedes Betriebssystem** – Web-App (Browser), Desktop-App (Tauri: Windows/macOS/Linux), installierbare Mobile-App (PWA: iOS/Android).
4. **Compliance im Kern** – GoBD-Unveränderbarkeit, Protokoll, Archiv und DSGVO sind keine Zusatzmodule, sondern Grundfunktionen.
5. **Mandantenfähig von Tag 1** – funktioniert für eine Firma und kann später als SaaS an viele Firmen verkauft werden.
6. **Anbinden statt nachbauen** bei zertifizierungspflichtigen Themen (Lohn, TSE, Telematik, beA).
7. **API-first** – alles, was die Oberfläche kann, kann auch die Schnittstelle.

## Dokumente dieser Planung

| Datei | Inhalt |
|---|---|
| [01-ARCHITEKTUR.md](01-ARCHITEKTUR.md) | Tech-Stack, Systemaufbau, Ordnerstruktur, lokal → Server, Plattformen |
| [02-PLATTFORM-KERN.md](02-PLATTFORM-KERN.md) | Baukasten: Objekt-Designer, Rechte, Workflows, Akten, Datenmodell |
| [03-MODULE.md](03-MODULE.md) | Alle Unternehmensbereiche und Branchenpakete im Detail |
| [04-DEUTSCHE-PFLICHTEN.md](04-DEUTSCHE-PFLICHTEN.md) | GoBD, E-Rechnung, UStG, DATEV, ELSTER, DSGVO, Bank, Personal |
| [05-ROADMAP.md](05-ROADMAP.md) | Phasen, Meilensteine, Reihenfolge, Abnahmekriterien |
| [06-BETRIEB-SICHERHEIT.md](06-BETRIEB-SICHERHEIT.md) | Server, Backups, Sicherheit, Monitoring, Updates, SaaS-Betrieb |
| [07-SERVER-INSTALLATION.md](07-SERVER-INSTALLATION.md) | Schritt-für-Schritt: Server einrichten, Umzug lokal → Server, tägliche Sicherung |

## Grundentscheidungen (Zusammenfassung)

| Thema | Entscheidung |
|---|---|
| Anwendungsart | Web-App + Tauri-Desktop + PWA |
| Sprache | TypeScript durchgehend (Backend + Frontend + gemeinsame Typen) |
| Backend | NestJS (Node.js) |
| Frontend | React + Vite + TanStack Router/Query + shadcn/ui |
| Datenbank | PostgreSQL 17 (inkl. JSONB, Volltextsuche, Row-Level-Security) |
| Dateien | MinIO (S3-kompatibel), auf dem Server optional Hetzner/S3 |
| Suche | PostgreSQL-Volltext zu Beginn, später Meilisearch |
| Hintergrundjobs | BullMQ + Redis (E-Mail-Abruf, OCR, Bankabruf, Exporte) |
| Betrieb | Docker Compose + Caddy (HTTPS automatisch) |
| Hosting | Deutscher Anbieter (z. B. Hetzner, IONOS) – DSGVO |
| Versionsverwaltung | Git + GitHub/GitLab, CI mit automatischen Tests |

## Offene Entscheidungen (vom Inhaber zu klären)

- [ ] Nur eigene Firma oder später als Produkt (SaaS) verkaufen? → beeinflusst Lizenzierung, nicht die Architektur (Mandanten sind ohnehin eingeplant)
- [ ] Pilot-Unternehmen / Pilot-Branche für die ersten Phasen
- [ ] Produktname
- [ ] Steuerberater für Abnahme von DATEV-Export und Verfahrensdokumentation
- [ ] Registrierung ELSTER-Hersteller-ID und DATEV-Entwicklerkonto (nur mit Firmendaten möglich)
