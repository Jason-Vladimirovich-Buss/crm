# 06 – Betrieb & Sicherheit

## 1. Lokaler Betrieb

- Voraussetzung: **Node.js 22** – keine weitere Installation, die Datenbank (PostgreSQL) läuft eingebettet
- Start: `npm install`, dann `npm run dev` → `http://localhost:5173` (Entwicklung) bzw. `npm run build` + `npm start` → `http://localhost:3000`
- Tägliche Datensicherung automatisch nach `data/backups/`, externe verschlüsselte Kopie auf Wunsch (Abschnitt 3)
- Testdaten: `npm run demo` (eigene Demo-Datenbank, echte Daten bleiben unberührt)
- Im LAN nutzbar mit `HOST=0.0.0.0` – nur übergangsweise; ohne HTTPS keine Push-Benachrichtigungen und nicht für Zugriffe von außerhalb des Büros

## 2. Server (ab Phase 4)

### Empfohlene Ausstattung
| Unternehmensgröße | Server (z. B. Hetzner Cloud) | ca. Kosten/Monat |
|---|---|---|
| bis 10 Benutzer | 4 vCPU, 8 GB RAM, 160 GB SSD | ~15 € |
| bis 50 Benutzer | 8 vCPU, 16–32 GB RAM, 240 GB SSD | ~30–60 € |
| 50+ / SaaS | Getrennt: App-Server(s), verwaltete PostgreSQL oder eigener DB-Server, Object Storage | ab ~100 € |

Zusätzlich: **Object Storage** für Dokumente/Backups (Hetzner, IONOS, o. ä., Standort DE), Domain, E-Mail-Versanddienst (SMTP, z. B. eigener Mailserver oder deutscher Anbieter).

### Einrichtung ✅ (`scripts/server-setup.sh`, Anleitung: [07](07-SERVER-INSTALLATION.md))
- Ubuntu LTS, SSH nur mit Schlüssel (Root nur per Schlüssel), Firewall (nur 22/80/443), **fail2ban**, automatische Sicherheitsupdates, Zeitzone, Auslagerungsdatei bei wenig RAM
- Docker + Compose (`docker/compose.yml`), Caddy (HTTPS automatisch, HSTS, Sicherheits-Header, `noindex`), Protokolle je Dienst begrenzt
- Datenbank **nicht** öffentlich erreichbar
- Getrennte Umgebungen: **Test/Staging** und **Produktiv** – geplant, sobald mehrere Firmen produktiv arbeiten

## 3. Backups (3-2-1-Regel) ✅

| Was | Wie oft | Wohin | Aufbewahrung |
|---|---|---|---|
| Datenbank (logische Sicherung, alle Firmen) + Dokumente | täglich zur eingestellten Uhrzeit, verpasste werden nachgeholt | lokal: `data/backups` bzw. `docker/backups` | 30 Tage täglich, 12 Monate monatlich (einstellbar) |
| Externe Kopie | nach jeder Sicherung | S3-Speicher in Deutschland oder Ordner (NAS, USB), **AES-256-GCM**, Schlüssel per scrypt aus dem Sicherungspasswort | wie lokal; Dokumente dauerhaft |
| Schlüssel der Installation (2FA, Postfach-Passwörter) | mit jeder externen Kopie, verschlüsselt | ebenda | – |
| Konfiguration (`docker/.env`) | bei Änderung | Passwort-Manager / Tresor | dauerhaft |
| Offline-Kopie | monatlich, von Hand | verschlüsselte externe Festplatte (Büro/Tresor) | 12 Monate |

- Dokumente werden **inkrementell** gesichert (gleicher Inhalt = gleicher Name) und am externen Ziel unter einem HMAC-Namen abgelegt – der Anbieter sieht weder Inhalte noch Prüfsummen oder Firmen
- **Wiederherstellungstest automatisch** (Standard: alle 30 Tage): Die neueste Sicherung wird in eine leere Datenbank eingespielt; geprüft werden Zeilen je Tabelle, die Hash-Kette des Änderungsprotokolls jeder Firma und jede Dokumentdatei. Ergebnis im Verlauf, bei Fehlern Alarm
- **Umzug und Notfall** über die Einrichtungsseite („Aus Sicherung wiederherstellen“): verschlüsselte Werte werden auf den Schlüssel der neuen Installation umgeschlüsselt, die Wiederherstellung wird im Änderungsprotokoll vermerkt
- GoBD: Archivdaten bleiben über die volle Frist lesbar → Formate unabhängig vom System (PDF/A, XML, CSV, JSON)
- Ausbau für große Installationen: zusätzlich WAL-Archivierung (pgBackRest) für Wiederherstellung auf jeden Zeitpunkt

## 4. Sicherheit

### Anwendung
- Passwörter mit **Argon2id**, **2FA Pflicht** für Admins/Buchhaltung/Personal, Passkeys
- Sitzungen: HttpOnly/Secure-Cookies, Ablauf, Abmeldung aller Geräte
- Schutz gegen OWASP Top 10: Eingabevalidierung (Zod), parametrisierte Abfragen, CSRF-Schutz, **Content-Security-Policy** ✅, Ratenbegrenzung bei der Anmeldung, Upload-Prüfung (Dateityp, Größe; Virenscan mit ClamAV geplant)
- **Verschlüsselung sensibler Felder** (Steuer-ID, SV-Nummer, IBAN, Gehalt, Gesundheitsdaten) auf Anwendungsebene, Schlüssel getrennt von der Datenbank
- Geheimnisse (API-Keys, ELSTER-Zertifikate, Bankzugänge) verschlüsselt, nie im Klartext in Logs
- Mandantentrennung: Anwendungsprüfung **und** Row-Level-Security
- Administrator-Aktionen und Support-Zugriffe **protokolliert und sichtbar** für den Mandanten
- **Schnittstellen** ✅: API-Schlüssel nur als SHA-256-Hash gespeichert, Rechte höchstens die der erstellenden Person, 300 Anfragen pro Minute, jede Anfrage protokolliert; Webhooks mit HMAC-SHA256-Signatur und Zeitstempel, Ziele im internen Netz (localhost, 10.x, 192.168.x, Cloud-Metadaten …) gesperrt – Ausnahme nur mit `WEBHOOK_ALLOW_PRIVATE=1`; eingehende Webhooks nur über geheime, erneuerbare Adressen mit Ratenbegrenzung
- **Kundenportal** ✅: getrennte Anmeldung (eigenes Cookie, eigene Sitzungen), Kunden sehen ausschließlich ihre eigene Akte, gesperrte Zugänge verlieren sofort alle Sitzungen, Angebotsannahmen und Ticket-Nachrichten sind unveränderbar

### Entwicklung
- Abhängigkeiten automatisch prüfen (Dependabot/Renovate, `pnpm audit`)
- Statische Code-Analyse und Sicherheitsreview vor Releases
- Container-Images scannen (Trivy)
- Regelmäßiger Penetrationstest vor SaaS-Start

### Organisation
- Notfallplan (Server-Ausfall, Datenpanne, Ransomware) mit Ansprechpartnern und Schritten
- Datenpannen-Meldeworkflow (72 h, Art. 33 DSGVO)
- Rechtekonzept regelmäßig überprüfen (Rezertifizierung)
- Für NIS2-pflichtige Unternehmen: Risikomanagement, Meldewege, Lieferkettensicherheit dokumentieren

## 5. Monitoring ✅

| Was | Umsetzung |
|---|---|
| Gesamtzustand | *System & Sicherung → Status*: Datenbank, Sicherung, externe Kopie, Wiederherstellungstest, Hintergrundaufgaben, Fehler, Speicherplatz, HTTPS |
| Erreichbarkeit von außen | geschützte **Statusadresse** `/api/health/status?token=…` (200 = in Ordnung, 503 = kritisch) für Uptime Kuma, Better Stack, UptimeRobot …; optional **Lebenszeichen** nach jeder Sicherung (healthchecks.io u. ä.) |
| Anwendungsfehler | eigenes **Fehlerprotokoll**: Serverfehler (5xx), fehlgeschlagene Hintergrundaufgaben und Programmfehler, gleiche Fehler zusammengefasst |
| Alarme | an alle **Betreiber**: in der App, als **Push** aufs Handy, optional per E-Mail; gleiche Alarme höchstens alle 6 Stunden |
| Backups & Restore-Tests | Verlauf mit Dauer, Größe und Ergebnis; Alarm bei Fehlschlag |
| Fristen der Plattform | geplant: Ablauf Zertifikate (ELSTER, TLS), ERiC-/KoSIT-Versionen, Basiszinssatz |

Für größere Installationen optional: Prometheus + Grafana (Metriken), Loki (zentrale Logs), GlitchTip (Sentry-kompatibel).

## 6. Updates & Wartung

- Versionierte Releases, **Changelog**, Datenbank-Migrationen automatisch beim Start
- Ablauf: Test/Staging → Prüfung → Backup → Produktiv-Update (außerhalb der Arbeitszeit) → Rollback-Plan
- Jährliche Pflege-Termine:
  - **Januar/Juli:** Basiszinssatz (Verzugszinsen)
  - **Jahreswechsel:** Steuersätze, ELSTER/ERiC-Version, UStVA-Formular, DATEV-Formatversion, Feiertage, Nummernkreise
  - **Laufend:** XRechnung-/ZUGFeRD-Versionen und KoSIT-Validator
  - **Jährlich:** Rechte-Review, Verfahrensdokumentation aktualisieren, Notfallübung

## 7. Desktop- & Mobil-Verteilung

- **Tauri-Desktop:** signierte Installer (Windows: MSI/EXE mit Code-Signing-Zertifikat; macOS: notarisiert; Linux: AppImage/DEB), Auto-Update vom eigenen Server
- **PWA ✅:** Installation über den Browser („App installieren“ / „Zum Home-Bildschirm“), Updates automatisch, Offline-Hülle, **Push-Benachrichtigungen** (Web Push, Ende-zu-Ende verschlüsselt nach RFC 8291, Absenderkennung VAPID; Nexus sendet nur an die Push-Dienste von Google, Mozilla, Microsoft und Apple), **Scannen** mit der Kamera als mehrseitiges PDF
- Geräteverwaltung: Benutzer sehen und entfernen ihre angemeldeten Geräte; Admin kann Geräte sperren

## 8. SaaS-Betrieb (optional)

- Mandanten-Isolation (Row-Level-Security), optional eigene Datenbank pro Großkunde
- Horizontale Skalierung: mehrere API-/Worker-Container hinter Caddy/Load-Balancer
- Status-Seite, SLA (z. B. 99,5 %), Support-System (eigenes Ticketmodul)
- Rechtliches: AGB, AV-Vertrag, TOMs, Liste der Unterauftragsverarbeiter, Impressum
- Datenexport für Kunden jederzeit (kein Lock-in) und bei Vertragsende
