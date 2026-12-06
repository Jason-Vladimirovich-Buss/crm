# 05 – Roadmap

**Annahme:** 1 Entwickler mit KI-Unterstützung (Claude), Vollzeit. Zeiten sind Richtwerte; mit mehr Entwicklern entsprechend schneller. Jede Phase endet mit einem **nutzbaren Stand**.

## Übersicht

| Phase | Name | Dauer (ca.) | Ergebnis |
|---|---|---|---|
| 0 | Fundament & Plattform-Kern | 6–8 Wochen | Login, Mandanten, Rechte, Audit, Objekt-Designer laufen lokal |
| 1 | Akten & Dokumente | 4–6 Wochen | Digitale Akten für alles, DMS mit OCR und Suche |
| 2 | CRM & Kommunikation | 4–6 Wochen | **Erster Produktiveinsatz** im Vertrieb |
| 3 | Verkauf & Rechnungen | 6–8 Wochen | Angebote, Rechnungen, **E-Rechnung**, DATEV-Export |
| 4 | Server & Mobil | 2–3 Wochen | Online für alle Mitarbeiter, PWA, Backups |
| 5 | Finanzen & ELSTER | 6–8 Wochen | Bank, SEPA, Mahnwesen, Eingangsrechnungen, **UStVA** |
| 6 | Workflows, Berichte, Portale | 6–8 Wochen | Automatisierung, Dashboards, Kundenportal |
| 7 | Personal & Zeit | 5–6 Wochen | Zeiterfassung, Urlaub, Personalakte, DATEV-Lohn-Übergabe |
| 8 | Projekte, Service, Außendienst | 6–8 Wochen | Projekte, Tickets, mobile Einsätze |
| 9 | Einkauf & Lager | 6–8 Wochen | Warenwirtschaft |
| 10 | Weitere Module | laufend | Verträge, Anlagen, Fuhrpark, QM, Produktion, Marketing |
| 11 | Branchenpakete & Desktop | laufend | Tauri-App, Branchenpakete, KI |
| 12 | SaaS (optional) | 6–10 Wochen | Selbstregistrierung, Abos, Mandanten-Verwaltung |

**Grobe Gesamtdauer bis „Kern-ERP“ (Phase 0–7): ca. 10–14 Monate.** Vollausbau: fortlaufend.

---

## Phase 0 – Fundament & Plattform-Kern

**Aufgaben**
- [x] Git-Repository, Monorepo (npm-Workspaces), Tests, Linting (ESLint), CI (GitHub Actions inkl. Docker-Rauchtest)
- [x] Docker Compose: PostgreSQL, Caddy, Nexus (API + Web) — Redis, MinIO, Gotenberg, Worker folgen mit Phase 1
- [x] Skripte: `backup`, `restore`, `verify-audit`, `seed`, Rauchtest, Server-Sicherung
- [x] NestJS-Grundgerüst, Konfiguration, Fehlerbehandlung, OpenAPI-Doku (`/api/docs`)
- [x] React-Grundgerüst: Layout, Navigation, Theme (hell/dunkel), globale Suche (Strg+K)
- [x] **Auth:** Login, Passwort ändern/zurücksetzen (durch Admin), 2FA (TOTP + Wiederherstellungscodes), Sitzungen/Geräte
- [x] **Mandanten** + Row-Level-Security
- [x] **Rollen & Rechte** (Modul/Objekt/Feld/Datensatz)
- [x] **Audit-Log** mit Hash-Kette
- [x] **Objekt-Designer** + 16 Feldtypen + generische Listen-/Formularansichten + CSV-Export
- [x] **Nummernkreise**
- [x] Modul-Registrierung, Ereignis-Bus
- [x] Einstellungen (Mandant: Firmendaten, Steuerdaten) — [ ] Logo (mit Dateiablage in Phase 1)

**Abnahme:** Neuer Objekttyp „Fahrzeug“ mit 10 Feldern wird ohne Code angelegt, Datensätze erfasst, gefiltert, exportiert; jede Änderung im Verlauf sichtbar; ein Benutzer ohne Recht sieht ihn nicht.

## Phase 1 – Akten & Dokumente

- [x] Akten an jedem aktenfähigen Objekt, Aktenzeichen (Nummernkreis), Aktenplan
- [x] Zeitleiste (Notizen, Dokumente, Ereignisse)
- [x] DMS: Upload (Drag & Drop), Ordner, Versionen, Vorschau, SHA-256-Hash, schreibgeschützte Ablage — Object-Lock (S3) folgt mit Server-Speicher
- [x] OCR offline (Tesseract.js, Deutsch; auch gescannte PDFs) + deutsche Volltextsuche
- [x] Aufgaben, Wiedervorlagen, Fristen mit (automatischer) Vorfrist und Erinnerung in der App
- [x] Beteiligte, verknüpfte Akten
- [x] Aufbewahrungsfristen (ab Jahresende, aus Objekt oder Aktenplan) + Sperrung (Art. 18 DSGVO)
- [x] Dokumentvorlagen mit Platzhaltern → PDF mit Briefkopf und Logo
- [ ] Offen: Erinnerungen zusätzlich per E-Mail (mit Phase 2), automatische Löschung nach Fristablauf, Virenscan (ClamAV)

**Abnahme:** Gescanntes PDF hochladen → nach 1 Minute über Inhalt auffindbar; Frist löst Erinnerung aus; Personalakte für Vertrieb unsichtbar.

## Phase 2 – CRM & Kommunikation

- [x] Kontakte (Firmen/Personen) als geschützte Systemobjekte, Adressen, Dublettenprüfung, Import aus Excel/CSV (für alle Objekte)
- [x] Leads mit Umwandlung, Verkaufschancen-Pipeline (Kanban per Drag & Drop), Aktivitäten (Anruf, Termin, Besuch)
- [x] **E-Mail-Integration** (IMAP/SMTP): Postfächer, automatische Zuordnung zu Personen/Firmen/Akten, Senden aus der Akte mit Dokumenten als Anhang, Original revisionssicher
- [x] Kalender (persönlich/Team), Termine mit Einladungen, iCal-Abo für Outlook/Google/Apple
- [x] Benachrichtigungen, @Erwähnungen in Notizen
- [x] Dashboard mit Vertriebskennzahlen und Pipeline
- [x] DSGVO: Auskunft (ZIP), Einwilligungen mit Double-Opt-In, Löschanfrage (Sperren bei Aufbewahrungspflicht)
- [ ] Offen: Microsoft 365/Google per OAuth (statt Passwort), Telefonie-Anbindung, Kampagnen/Newsletter-Versand, Erinnerungen per E-Mail, physisches Löschen von Dateien nach Fristablauf

**Abnahme:** Vertriebsteam arbeitet 2 Wochen produktiv nur im System.

## Phase 3 – Verkauf & Rechnungen

- [x] Artikel & Preise, Steuersätze, Zahlungsbedingungen
- [x] Belegkette Angebot → Auftrag → Lieferschein → Rechnung → Gutschrift/Storno (Rechnungskorrektur)
- [x] §14-UStG-Prüfung, Sonderfälle (§13b, igL, Ausfuhr, §19)
- [x] Festschreibung (GoBD), lückenlose Nummern, Unveränderbarkeit per Datenbank-Trigger
- [x] PDF/A-3-Briefpapier mit Vorschau (Farbe, Schrift, Logo, Falzmarken, Fußzeile)
- [x] **XRechnung (CII) + ZUGFeRD** erzeugen; XML-Schema-Prüfung in den Tests, KoSIT-Validator in der CI
- [x] **E-Rechnung empfangen** (Postfach, Upload) + Lesansicht – XRechnung UBL/CII und ZUGFeRD/Factur-X
- [x] Wiederkehrende Rechnungen, Abschlags-/Schlussrechnungen
- [x] USt-IdNr.-Prüfung (eVatR des BZSt; deutsche Nummern per Prüfziffer)
- [x] **DATEV-EXTF-Export** (SKR03/04) mit Debitoren und Belegen
- [ ] Offen: XRechnung zusätzlich in UBL erzeugen, freier Layout-Designer (Drag & Drop), Fremdwährungen, Peppol-Versand, Mahnwesen und Zahlungsabgleich (→ Phase 5)

**Abnahme:** Alle Rechnungen kommen aus dem System; KoSIT-Validator meldet 0 Fehler; Steuerberater importiert DATEV-Export erfolgreich.
*Stand:* KoSIT-Prüfung läuft als CI-Job (`einvoice`), sobald das Repository auf GitHub liegt; der DATEV-Import durch die Steuerberatung steht noch aus.

## Phase 4 – Server & Mobil

- [x] Server-Härtung per Skript (`scripts/server-setup.sh`: Firewall, fail2ban, SSH nur mit Schlüssel, automatische Updates) – Server mieten und DNS eintragen macht der Betreiber ([07](07-SERVER-INSTALLATION.md))
- [x] Domain, Caddy-HTTPS, Produktions-Stack `docker/compose.yml` (Zeitzone, Protokollbegrenzung, Content-Security-Policy)
- [x] Umzug lokal → Server über die verschlüsselte externe Sicherung („Aus Sicherung wiederherstellen“, Schlüssel werden übernommen), Probewiederherstellung automatisch
- [x] Automatische verschlüsselte Backups (täglich, extern auf S3 oder Ordner, Aufbewahrung täglich/monatlich, verpasste werden nachgeholt)
- [x] Monitoring: Systemstatus, Fehlerprotokoll, Alarme (App, Push, E-Mail), Statusadresse für Uptime-Dienste, Lebenszeichen nach Sicherung
- [x] **PWA**: installierbar, Push-Benachrichtigungen, Scannen mit der Kamera (mehrseitiges PDF mit Texterkennung)
- [x] Verfahrensdokumentation v1 (GoBD): Kapitel mit Vorschlagstexten, Systemangaben automatisch, Freigabe als PDF/A in unveränderbaren Versionen
- [ ] Offen: Test-/Staging-Umgebung, WAL-Archivierung (Zeitpunkt-Wiederherstellung), Virenscan für Uploads, Offline-Bearbeitung in der App, Desktop-App (Tauri)

**Abnahme:** Mitarbeiter arbeiten per Browser/Handy von überall; Wiederherstellungstest erfolgreich.
*Stand:* Umzug und Wiederherstellungstest sind automatisiert geprüft (Tests, Rauchtest mit `scripts/restore-smoke-test.mjs`, CI-Job mit zwei Docker-Installationen). Die Abnahme auf dem echten Server folgt, sobald Server und Domain bereitstehen.

## Phase 5 – Finanzen & ELSTER

- [x] Offene Posten, Bankkonten, **CAMT/MT940-Import** (camt.052/053/054 alle Versionen, MT940 mit SEPA-Feldern, Dublettenschutz)
- [x] Automatischer Zahlungsabgleich (Belegnummer, Betrag, Skonto, IBAN, Name; nur eindeutige Treffer) + Regeln für Umsätze ohne Beleg
- [x] SEPA-Überweisungen (pain.001.001.09) & -Lastschriften (pain.008.001.08, Erst-/Folgelastschrift), Mandatsverwaltung, TARGET2-Termine
- [x] Mahnwesen mit Stufen, Gebühren, Verzugszinsen ab Verzugsbeginn (§§ 286, 288 BGB) und 40-€-Pauschale (B2B), Mahnsperren, PDF in der Kundenakte, Versand per E-Mail
- [x] Eingangsrechnungen: aus dem E-Rechnungs-Eingang oder als PDF/Foto mit Texterkennung, Kontierung, § 13b/igE, Vier-Augen-Freigabe, Dublettenprüfung
- [x] Kassenbuch (fortlaufend, nie negativ, unveränderbar, Storno, Kassensturz mit Differenzbuchung), Reisekosten (Pauschalen, Kilometer, Belege, Freigabe)
- [x] **UStVA und ZM** aus allen Belegen (Soll/Ist, Skonto, § 13b, igE, Kasse, Bank, Reisekosten), Fristen mit Feiertagen, Dauerfristverlängerung und Sondervorauszahlung; Übermittlung über **Mein ELSTER** mit Transferticket, Protokoll in der Akte des Finanzamts, berichtigte Meldungen als neue Version
- [x] DATEV-Export erweitert (Eingangsrechnungen, Zahlungen, Skonto, Kasse, Reisekosten, Kreditoren, Belegbilder)
- [x] GoBD Z3-Export (Beschreibungsstandard: index.xml + CSV)
- [ ] Offen: Direktübermittlung per **ERiC** (braucht die ELSTER-Entwicklerregistrierung mit Hersteller-ID und das Organisationszertifikat des Unternehmens), **FinTS/EBICS**-Abruf (braucht die Produktregistrierung bei der Deutschen Kreditwirtschaft bzw. einen EBICS-Vertrag der Bank), Fremdwährungen, Anlagenbuchhaltung

**Abnahme:** UStVA eines Monats wird testweise und dann echt übermittelt, Protokoll liegt in der Akte; Summen stimmen mit Steuerberater überein.
*Stand:* Der Ablauf Berechnen → Freigeben → „Prüfen“ in Mein ELSTER (Testlauf) → Absenden → Transferticket und Protokoll ablegen ist umgesetzt und getestet; das Protokoll liegt unveränderbar in der Akte des Finanzamts. Die echte Übermittlung und der Abgleich der Summen mit der Steuerberatung (DATEV-Export, Nachweis je Kennzahl) macht das Unternehmen.

## Phase 6 – Workflows, Berichte, Portale

- [x] Workflow-Engine mit visuellem Editor (Verzweigungen, Genehmigungen, Warten, Aufgaben, E-Mail, Webhook), Auslöser für Datensätze, Datumsfelder, Zeitpläne, Belege, manuell und per eingehendem Webhook; Testlauf und Ausführungsprotokoll; Schutz vor Endlosschleifen
- [x] Genehmigungen: eine/alle Zustimmungen, Fristen mit Erinnerung, Begründungspflicht bei Ablehnung, Hinweis in der Akte, Änderungsprotokoll
- [x] Berichts-Designer (alle Objekte und Fachdaten, Rechte des Betrachters), Diagramme, Kennzahlen, Export PDF/Excel/CSV, Dashboard-Kacheln, geplanter Versand per E-Mail
- [x] Kundenportal (eigene Anmeldung, Belege, freigegebene Dokumente, Angebote mit Unterschrift annehmen/ablehnen, Tickets mit Anhängen, Stammdaten), barrierearm nach BFSG
- [x] API-Schlüssel (eingeschränkte Rechte, Ratenbegrenzung, Protokoll), signierte Webhooks mit Wiederholung, öffentliche API-Doku (OpenAPI)
- [ ] Offen: Mehrstufige Freigabeketten mit Vertretungsregeln, eigene Berichte mit Formeln/Pivot, Kundenportal mit Online-Zahlung, SLA für Tickets (Phase 8)

**Abnahme:** Ein Angebot über 10.000 € wird per Workflow genehmigt, der Kunde nimmt es im Portal an, die Bestätigung liegt in der Akte, das Dashboard zeigt den Umsatz.
*Stand:* Der Ablauf ist automatisiert geprüft (Integrationstests, Rauchtest mit Genehmigung, eingehendem Webhook, API-Schlüssel und Portal-Anfrage) und in den Testdaten vorbereitet: offene Genehmigung für die Chance „Filialvernetzung Autohaus Becker“, Portalzugang für Müller Haustechnik mit offenem Angebot, Kacheln „Pipeline je Phase“ und „Umsatz je Monat“.

## Phase 7 – Personal & Zeit

- [ ] Mitarbeiter, Personalakte (verschlüsselte Felder)
- [ ] **Zeiterfassung** (Web, PWA, Terminal), ArbZG-Prüfung
- [ ] Urlaub/Abwesenheit, Teamkalender, Urlaubs-Hinweisworkflow
- [ ] Schichtplanung (Basis)
- [ ] Recruiting + Bewerberportal
- [ ] On-/Offboarding, Unterweisungen
- [ ] **Übergabe an DATEV Lohn** (Stamm- und Bewegungsdaten)
- [ ] Mitarbeiterportal

## Phase 8 – Projekte, Service, Außendienst

- [ ] Projekte, Aufgaben, Gantt, Ressourcen, Projekt-Zeiterfassung, Abrechnung
- [ ] Ticketsystem mit SLA, Wissensdatenbank
- [ ] Einsatzplanung, mobile Aufträge offline, Kundenunterschrift, Rapport-PDF

## Phase 9 – Einkauf & Lager

- [ ] Bestellanforderungen, Bestellungen, Wareneingang, Rechnungsprüfung
- [ ] Lager, Lagerplätze, Chargen/Serien, Inventur, Barcode per Handy
- [ ] Versandlabels, Shop-Anbindung (erster Shop)

## Phase 10 – Weitere Module
Verträge · Anlagen & IT · Fuhrpark & Fahrtenbuch · QM · Produktion · Marketing/Newsletter · Controlling/Liquidität · Chat · Telefonie

## Phase 11 – Branchenpakete & Desktop
- [ ] Tauri-Desktop-App (Windows/macOS/Linux) mit Auto-Update
- [ ] Plugin-SDK veröffentlichen
- [ ] Branchenpakete nach Bedarf (Reihenfolge nach Pilotkunden)
- [ ] KI-Funktionen (Belegerkennung, Akten-Zusammenfassung, Fragen an Daten)

## Phase 12 – SaaS (optional, falls Verkauf)
- [ ] Selbstregistrierung, Testphase, Onboarding-Assistent
- [ ] Abos & Abrechnung (Stripe), Lizenzmodelle pro Benutzer/Modul
- [ ] Betreiber-Admin (Mandanten, Nutzung, Support-Zugriff mit Protokoll)
- [ ] Rechtliches: AGB, AV-Vertrag, TOMs, Impressum, Datenschutzerklärung, SLA
- [ ] DATEV-Marketplace-Listung, ggf. Zertifizierungen (ISO 27001, BSI C5) später

---

## Arbeitsweise

- **Zweiwöchige Iterationen**: planen → bauen → testen → vorführen → anpassen
- Jede Phase: Funktionen → Tests → Dokumentation → Abnahme durch echte Nutzer
- Fachliche Prüfung kritischer Teile (Rechnung, DATEV, ELSTER) **vor** Produktivnutzung mit Steuerberater
- Release-Notizen für Nutzer bei jedem Update

## Risiken

| Risiko | Gegenmaßnahme |
|---|---|
| Umfang wächst unkontrolliert | Strikte Phasen; neue Wünsche in Backlog, nicht in laufende Phase |
| Steuerliche Fehler | Abnahme durch Steuerberater, automatisierte Tests mit Beispielfällen |
| Datenverlust | 3-2-1-Backups, regelmäßige Wiederherstellungstests |
| Rechtsänderungen (E-Rechnung, Steuersätze, Formate) | Konfigurierbare Steuerlogik, jährlicher Compliance-Check, ERiC/KoSIT-Updates |
| Performance bei großen Datenmengen | Indizes, Paginierung, Lasttests ab Phase 4 |
| Abhängigkeit von einem Entwickler | Saubere Doku, Tests, Code-Konventionen |
