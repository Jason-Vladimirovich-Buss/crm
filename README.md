# Nexus – modulare ERP/CRM-Plattform

Eine Plattform für alle Unternehmensbereiche, konform mit deutschen Pflichten (GoBD, E-Rechnung, DSGVO, DATEV, ELSTER).
Die komplette Planung liegt in [`docs/`](docs/00-UEBERSICHT.md).

## Starten (lokal)

Voraussetzung: **Node.js 22 oder neuer**. Docker ist für den lokalen Betrieb **nicht** nötig –
die Datenbank (PostgreSQL) läuft eingebettet und speichert in `data/pglite`.

```powershell
npm install
npm run dev
```

Dann im Browser öffnen: **http://localhost:5173**
Beim ersten Start erscheint die Einrichtung: Firma und Administrator anlegen.

| Befehl | Zweck |
|---|---|
| `npm run dev` | Entwicklung: API (Port 3000) + Web-Oberfläche (Port 5173) mit automatischem Neuladen |
| `npm test` | Automatische Tests |
| `npm run typecheck` | TypeScript-Prüfung aller Teile |
| `npm run build` | Produktions-Build (Web wird danach von der API mit ausgeliefert) |
| `npm start` | Produktion starten → http://localhost:3000 |
| `npm run backup` | Sofortige Datensicherung nach `data/backups/` (Anwendung vorher stoppen; im laufenden Betrieb: *System & Sicherung → Jetzt sichern*) |
| `npm run restore -- <datei>` | Sicherung in eine leere Datenbank einspielen |
| `npm run verify-audit` | Änderungsprotokoll aller Firmen auf Manipulation prüfen |
| `npm run restore-test` | Wiederherstellungstest der neuesten Sicherung (in eine vorübergehende, leere Datenbank) |
| `npm run restore-offsite` | Aus der externen, verschlüsselten Sicherung wiederherstellen (Ziel per `OFFSITE_DIR` bzw. `OFFSITE_S3_*`, Passwort per `BACKUP_PASSWORD`) |
| `npm run seed` | Musterfirma mit Testdaten anlegen (nur leere Datenbank; Passwort wird ausgegeben oder per `SEED_PASSWORD` gesetzt) |
| `npm run demo` | Entwicklung mit eigener Demo-Datenbank (`data-demo/`) und Musterfirma – echte Daten in `data/` bleiben unberührt; `-- --reset` legt sie neu an |
| `npm run lint` | Code-Prüfung (ESLint) |
| `node scripts/smoke-test.mjs <url>` | Rauchtest gegen eine frische Instanz (mit `SMOKE_OFFSITE_DIR` zusätzlich externe Kopie) |
| `node scripts/restore-smoke-test.mjs <url> <ordner>` | Umzugstest: leere Instanz stellt sich aus der externen Kopie wieder her |
| `bash scripts/server-setup.sh --domain …` | Server einrichten und Nexus starten (Ubuntu/Debian, siehe [07](docs/07-SERVER-INSTALLATION.md)) |

**Schnittstellen-Doku (OpenAPI):** bei laufender Entwicklung unter http://localhost:3000/api/docs
(in Produktion nur mit `API_DOCS=1`).

**CI:** `.github/workflows/ci.yml` prüft bei jedem Push Lint, Typen, Tests und Build, prüft die erzeugten
XRechnungen mit dem offiziellen KoSIT-Validator (`scripts/kosit-validate.sh`) und startet das Docker-Image
mit einer echten PostgreSQL inkl. Rauchtest, Datensicherung mit externer Kopie, Wiederherstellungstest und
**Umzug** in eine zweite, leere Installation mit anderem Schlüssel.

Server-Betrieb (Einrichtungsskript, HTTPS, Umzug, Sicherung, Überwachung, Notfall): siehe [docs/07-SERVER-INSTALLATION.md](docs/07-SERVER-INSTALLATION.md).

## Konfiguration (Umgebungsvariablen)

| Variable | Standard | Bedeutung |
|---|---|---|
| `DATABASE_URL` | – | Gesetzt → echte PostgreSQL (Server). Leer → eingebettete Datenbank |
| `DATA_DIR` | `data/pglite` | Speicherort der eingebetteten Datenbank |
| `API_PORT` | `3000` | Port der API |
| `HOST` | `127.0.0.1` | Adresse der API (`0.0.0.0` für Zugriff aus dem Netzwerk) |
| `NODE_ENV` | – | `production` → sichere Cookies, Proxy-Vertrauen |
| `SESSION_HOURS` | `12` | Gültigkeit einer Anmeldung |
| `APP_SECRET` | – | Schlüssel (64 Hex-Zeichen) für verschlüsselte Werte. Leer → lokal `data/secret.key` |
| `APP_URL` | `http://localhost:5173` | Öffentliche Adresse (Links in E-Mails, Statusadresse; auf dem Server `https://…`) |
| `BACKUP_DIR` | `data/backups` | Ablage der täglichen Sicherungen (Docker: `/backups` → `docker/backups`) |
| `TZ` | Systemzeit | Zeitzone für den Sicherungs-Zeitplan (Docker: `Europe/Berlin`) |
| `EVATR_URL` | `https://api.evatr.vies.bzst.de/v1/abfrage` | Schnittstelle des BZSt für die Bestätigung von USt-IdNrn. |
| `API_DOCS` | in Produktion aus | `1` → öffentliche API-Dokumentation unter `/api/docs` (OpenAPI) |
| `WEBHOOK_ALLOW_PRIVATE` | aus | `1` → Webhooks und Webhook-Schritte dürfen Adressen im internen Netz aufrufen (nur, wenn dort z. B. n8n läuft) |

## Aufbau

```
apps/api        NestJS-Backend (Kern: Auth, Mandanten, Rollen, Audit, Nummernkreise)
apps/api/migrations   SQL-Migrationen (werden beim Start automatisch angewendet)
apps/web        React-Oberfläche (Vite, Tailwind)
packages/shared Gemeinsame Typen, Prüfregeln (Zod) und Rechte
docs/           Planung
```

## Stand: Phase 0 abgeschlossen

Noch nicht praktisch erprobt: Docker-Image und Server-Setup – wird automatisch in der CI geprüft,
sobald das Projekt auf GitHub liegt.

**Sicherheit & Konten**
- Ersteinrichtung, Anmeldung, Sitzungen (Token nur als Hash), Sperre nach 5 Fehlversuchen, CSRF-Schutz
- Passwörter mit Argon2id; Passwort ändern; Admin setzt Start-Passwort → Pflicht zur Änderung
- **Zwei-Faktor-Anmeldung** (Authenticator-App, QR-Code) mit 10 Einmal-Wiederherstellungscodes
- Angemeldete Geräte ansehen und abmelden
- Geheimnisse mit AES-256-GCM verschlüsselt (Schlüssel außerhalb der Datenbank)

**Plattform-Kern**
- Mandanten (mehrere Firmen pro Benutzer) – Datentrennung zusätzlich per **Row-Level-Security** in der Datenbank
- Rollen & Rechte auf Modul-, Objekt-, **Datensatz-** („nur eigene“) und **Feldebene** („sensible Felder“)
- **GoBD-Änderungsprotokoll**: unveränderbar, Hash-Kette, Integritätsprüfung
- Lückenlose Nummernkreise, Firmeneinstellungen mit Steuerdaten
- Modul-Verwaltung pro Firma, Ereignis-Bus (Grundlage für Workflows/Webhooks)
- **Globale Suche** (Strg+K / ⌘K) über Seiten, Objekte und Datensätze – beachtet alle Rechte
- OpenAPI-Dokumentation der kompletten Schnittstelle

**Objekt-Designer**
- Eigene Datentypen ohne Programmierung, 16 Feldtypen (Text, Zahl, Betrag, Datum, Auswahl, IBAN mit Prüfung, Benutzer, Verknüpfung …)
- Automatische Listen (Suche, Sortierung, Seiten), Formulare, Verlauf pro Datensatz, CSV-Export für Excel
- Löschen = Markieren (Aufbewahrungspflicht), Schutz vor Löschen bei Verweisen

**Betrieb**
- Docker Compose (PostgreSQL + Nexus + Caddy/HTTPS), Datensicherung/Wiederherstellung/Umzug per Kommandozeile

## Stand: Phase 1 (Akten & Dokumente) abgeschlossen

- **Aktenfähige Objekte** (Schalter im Objekt-Designer): jede Akte hat Übersicht, Zeitleiste, Dokumente, Aufgaben & Fristen, Beteiligte & Verknüpfungen
- **Dokumente:** Drag & Drop, Ordner, Dokumentart, Versionen, Vorschau (PDF/Bilder), vertrauliche Dokumente mit Zugriffsprotokoll
- **Revisionssicher:** Dateien nach SHA-256 benannt, schreibgeschützt, Hash-Prüfung bei jedem Abruf und auf Knopfdruck; Versionen in der Datenbank unveränderbar
- **Texterkennung offline:** PDFs, gescannte PDFs und Fotos (OCR Deutsch), Word – danach im Volltext durchsuchbar (findet auch Wortformen: „Rechnungen“ ↔ „rechnung“), auch über Strg+K
- **Aufgaben, Fristen, Wiedervorlagen** mit automatischer Vorfrist, Erinnerungen und Benachrichtigungsglocke; Seite „Meine Aufgaben“
- **Aktenplan**, **Abschließen** mit Aufbewahrungsfrist (GoBD: ab Jahresende), **Sperren** (eingeschränkte Verarbeitung, Art. 18 DSGVO)
- **Dokumentvorlagen** mit Platzhaltern → PDF mit Briefkopf und Firmenlogo direkt in die Akte
- Datensicherung enthält die Dokumentdateien (inkrementell, im Ordner `files/` neben der Sicherung)

## Stand: Phase 2 (CRM & Kommunikation) abgeschlossen

Unter **Verwaltung → Module** „CRM“ und „E-Mail & Kalender“ einschalten.

- **CRM auf dem Baukasten:** Firmen, Personen, Leads und Verkaufschancen sind geschützte Systemobjekte – eigene Felder lassen sich ergänzen, Systemfelder und Pflicht-Phasen („Gewonnen“, „Verloren“) bleiben erhalten
- **Pipeline als Kanban** (Karten ziehen), Wahrscheinlichkeit folgt automatisch der Phase; **Lead umwandeln** in Firma + Person + Verkaufschance in einem Schritt
- **Dublettenprüfung** beim Anlegen und Import (erkennt Rechtsformen, Umlaute, ähnliche Schreibweisen, gleiche E-Mail)
- **Import aus CSV und Excel** für jedes Objekt: Spalten werden automatisch zugeordnet, deutsche Zahlen- und Datumsformate, Probelauf, Dubletten überspringen, Fehler je Zeile
- **Termine, Anrufe, Besuche** an der Akte, Team-Kalender, **Kalender-Abo** (iCal) für Outlook, Google und iPhone
- **E-Mail:** Postfächer per IMAP/SMTP (Vorlagen für IONOS, STRATO, Gmail, WEB.DE, GMX, Telekom …), eingehende Mails werden automatisch Personen und Firmen zugeordnet (auch über die Domain, nicht bei Freemail), Senden direkt aus der Akte mit Dokumenten als Anhang, Original (.eml) revisionssicher, persönliche Postfächer sieht nur der Inhaber
- **@Erwähnungen** in Notizen benachrichtigen Kollegen
- **Datenschutz:** Einwilligungen mit Double-Opt-In und Nachweis (Zeitpunkt, IP, Wortlaut), Auskunft nach Art. 15 als ZIP, Löschanfrage prüft Aufbewahrungspflichten und sperrt statt zu löschen, wo nötig
- **Dashboard:** offene und gewichtete Pipeline, Abschlüsse des Monats, neue Leads, heutige Termine

Grenzen: Microsoft 365 und Gmail verlangen zunehmend OAuth statt Passwort – diese Anbindung folgt; bis dahin App-Passwörter verwenden.

## Stand: Phase 3 (Verkauf & Rechnungen) abgeschlossen

Unter **Verwaltung → Module** „Verkauf & Rechnungen“ einschalten (benötigt das CRM). Danach unter
**Verkauf → Verkaufs-Einstellungen** Nummernkreise, Zahlungsbedingungen, Briefpapier und DATEV-Daten eintragen;
Anschrift, Steuernummer/USt-IdNr., Registerangaben und Bankverbindung kommen aus den **Firmeneinstellungen**.

- **Artikel** mit Preis, Einheit, Steuersatz und Erlöskonto; Kunden erhalten Zahlungsziel, Debitorennummer, Rechnungs-E-Mail, Rechnungsformat und Leitweg-ID
- **Belegkette** Angebot → Auftrag → Lieferschein → Rechnung, **Abschlags- und Schlussrechnung** (Abschläge werden je Steuersatz verrechnet), **Storno** und **Rechnungskorrektur**; alle Belege auch in der Kundenakte (Reiter „Verkauf“)
- **Prüfung vor dem Festschreiben:** Pflichtangaben nach § 14 UStG, Sonderfälle § 13b (Steuerschuldnerschaft des Leistungsempfängers), innergemeinschaftliche Lieferung, Ausfuhr und Kleinunternehmer (§ 19) sowie die Rechenregeln der EN 16931 – centgenau, in Oberfläche und Server identisch
- **GoBD:** Nummern werden erst beim Festschreiben lückenlos vergeben; festgeschriebene Belege sind per Datenbank-Trigger unveränderbar; PDF/A-3 und E-Rechnung liegen mit SHA-256-Prüfsumme in der Akte
- **E-Rechnung erzeugen:** ZUGFeRD 2.3 (PDF/A-3 mit eingebetteter XML, Profil EN 16931) und XRechnung 3.0 (CII, mit Leitweg-ID für Behörden); die Tests prüfen jede erzeugte Datei gegen das offizielle XML-Schema, die CI zusätzlich mit dem KoSIT-Validator
- **E-Rechnung empfangen:** per Upload oder automatisch aus den Postfächern; XRechnung (UBL und CII) und ZUGFeRD/Factur-X werden gelesen, geprüft und in einer Lesansicht gezeigt; beim Zuordnen landet das Original in der Akte des Lieferanten; doppelte Dateien werden erkannt
- **Serienrechnungen** (monatlich bis jährlich) mit Platzhaltern wie `{Monat}` und `{Zeitraum}` – als Entwurf zur Prüfung oder automatisch festgeschrieben; verpasste Läufe werden nachgeholt
- **USt-IdNr. bestätigen** beim BZSt (qualifiziert mit Name und Anschrift), das Ergebnis bleibt als Nachweis an der Akte
- **DATEV-Export:** EXTF-Buchungsstapel (SKR03/SKR04) mit Debitoren-Stammdaten, Belegliste mit Prüfsummen und den Belegen als ZIP
- **Briefpapier:** Akzentfarbe, Schriftgröße, Logo-Position, Falz- und Lochmarken, Fußzeile mit Pflichtangaben – mit Vorschau
- **Übersicht:** offene und überfällige Rechnungen, Umsatz des Monats und Jahres, offene Angebote

Grenzen: Der KoSIT-Validator (Java) läuft nur in der CI, nicht beim lokalen `npm test`. XRechnung wird in der
CII-Syntax erzeugt (zulässig); UBL wird nur gelesen. Den ersten DATEV-Import bitte gemeinsam mit der
Steuerberatung prüfen (Erlöskonten und Debitorennummern abstimmen).

## Stand: Phase 4 (Server & Mobil) abgeschlossen

Für Betreiber der Installation (der erste Administrator ist es automatisch) unter **Verwaltung → System & Sicherung**:

- **Datensicherung automatisch:** täglich zur eingestellten Uhrzeit (verpasste Sicherungen werden nachgeholt), Datenbank und alle Dokumente, Aufbewahrung je Tag und je Monat, Verlauf mit Dauer und Ergebnis, „Jetzt sichern“
- **Externe Kopie, verschlüsselt** (AES-256-GCM, Schlüssel aus dem Sicherungspasswort): auf S3-Speicher in Deutschland (Hetzner, IONOS, MinIO …) oder in einen Ordner (NAS, USB); Dokumente werden nur einmal übertragen, der Speicheranbieter sieht weder Inhalte noch Dateinamen
- **Wiederherstellungstest automatisch** (alle 30 Tage): die neueste Sicherung wird in eine leere Datenbank eingespielt und vollständig geprüft – Datensätze, Hash-Kette des Änderungsprotokolls, jede Dokumentdatei
- **Umzug lokal → Server** und **Notfall-Wiederherstellung** direkt auf der Einrichtungsseite („Aus Sicherung wiederherstellen“) – inklusive 2FA- und Postfach-Passwörtern, auch mit neuem Server-Schlüssel
- **Überwachung:** Systemstatus mit Ampel (auch als Hinweis auf der Übersicht), Fehlerprotokoll, Alarme an Betreiber (App, Push, E-Mail), Statusadresse für Uptime-Dienste, Lebenszeichen nach jeder Sicherung
- **Server-Einrichtung per Skript** (`scripts/server-setup.sh`): Firewall, fail2ban, SSH nur mit Schlüssel, automatische Sicherheitsupdates, Docker, HTTPS über Caddy, sichere Zufallsschlüssel

Für alle:

- **Nexus als App** auf Handy, Tablet und Rechner (installierbar, eigenes Symbol, Offline-Hinweis)
- **Push-Benachrichtigungen** (*Mein Konto → Dieses Gerät*): Aufgaben, Erwähnungen, Alarme – Ende-zu-Ende verschlüsselt (Web Push nach RFC 8291), ohne Zusatzdienst
- **Scannen** in jeder Akte: Seiten mit der Kamera fotografieren, drehen, kontrastreich in Schwarzweiß, als ein PDF ablegen – danach per Texterkennung durchsuchbar
- **Verfahrensdokumentation** (GoBD, *Verwaltung → Verfahrensdokumentation*): Kapitel mit Vorschlagstexten zum Anpassen, alle Systemangaben automatisch, Vorschau, Freigabe als PDF/A in unveränderbaren Versionen mit Änderungshistorie

Grenzen: Push auf dem iPhone erst ab iOS 16.4 und nur in der installierten App; ohne HTTPS (lokal im LAN) keine
Push-Benachrichtigungen. Die Verfahrensdokumentation ist ein Gerüst – Zuständigkeiten und Abläufe bitte ergänzen
und mit der Steuerberatung abstimmen. Server mieten und DNS eintragen bleibt ein Schritt des Betreibers.

## Stand: Phase 5 (Finanzen & ELSTER) abgeschlossen

Unter **Verwaltung → Module** „Finanzen & ELSTER“ einschalten (benötigt „Verkauf & Rechnungen“). Danach unter
**Finanzen → Finanz-Einstellungen** Voranmeldungszeitraum, Soll-/Ist-Versteuerung, Finanzamt, Gläubiger-ID und
Freigabegrenzen eintragen.

- **Bank:** Kontoauszüge aus dem Online-Banking importieren (CAMT.052/053/054, MT940) – doppelte Umsätze werden erkannt, Zahlungen automatisch den Rechnungen zugeordnet (auch mit Skonto und Teilzahlungen), wiederkehrende Umsätze per Regel erledigt
- **Offene Posten** für Kunden und Lieferanten mit Fälligkeitsstruktur
- **Eingangsrechnungen:** aus dem E-Rechnungs-Eingang übernehmen oder PDF/Foto hochladen (Werte werden aus dem Beleg gelesen), kontieren, § 13b und innergemeinschaftlicher Erwerb, Freigabe im Vier-Augen-Prinzip, Beleg in der Lieferantenakte
- **Zahlungsverkehr:** SEPA-Überweisungen mit Skonto-Optimierung und Lastschriften mit Mandatsverwaltung als Datei für das Online-Banking; die Abbuchung wird beim nächsten Kontoauszug automatisch zugeordnet
- **Mahnwesen:** Mahnvorschlag mit Stufen, Gebühren, Verzugszinsen ab Verzugsbeginn (Basiszinssatz + 9 bzw. + 5 Prozentpunkte) und 40-€-Pauschale gegenüber Unternehmen; PDF in der Kundenakte, Versand per E-Mail, Mahnsperren
- **Kassenbuch** nach GoBD: fortlaufend, nie negativ, Korrektur nur per Storno, Kassensturz mit Zählprotokoll
- **Reisekosten:** Verpflegungspauschalen mit Kürzung für Mahlzeiten, Kilometer, Belege mit Foto, Freigabe durch eine zweite Person, Erstattung per Zahlungslauf
- **Umsatzsteuer:** Voranmeldung und Zusammenfassende Meldung aus allen Belegen berechnet, mit Nachweis je Kennzahl; Fristen inklusive Feiertagen und Dauerfristverlängerung; Übermittlung über Mein ELSTER (Kennzahlen zum Kopieren, „Prüfen“ als Testlauf), Transferticket und Protokoll werden abgelegt – das Protokoll unveränderbar in der Akte des Finanzamts
- **Exporte:** DATEV-Buchungsstapel mit Ausgangs- und Eingangsrechnungen, Zahlungen, Kasse, Reisekosten, Debitoren, Kreditoren und Belegen; GoBD-Datenträgerüberlassung (Z3, Beschreibungsstandard) für die Betriebsprüfung

Grenzen: Die Direktübermittlung an ELSTER (ERiC) setzt eine Registrierung als ELSTER-Softwarehersteller und das
Organisationszertifikat des Unternehmens voraus – bis dahin wird über Mein ELSTER übermittelt. Kontoauszüge kommen
als Datei aus dem Online-Banking; der automatische Abruf per FinTS/EBICS braucht eine Registrierung bei der
Deutschen Kreditwirtschaft bzw. einen EBICS-Vertrag. Konten und Buchungslogik bitte vor dem ersten DATEV-Import mit
der Steuerberatung abstimmen.

## Stand: Phase 6 (Workflows, Berichte & Portale) abgeschlossen

Unter **Verwaltung → Module** „Workflows & Berichte“ und „Kundenportal & Tickets“ einschalten.

- **Workflows** (*Automatisierung → Workflows*): Auslöser (Datensatz angelegt/geändert/gelöscht, Datum erreicht – z. B. 30 Tage vor Vertragsende –, Zeitplan, Beleg festgeschrieben, manuell aus der Akte, eingehender Webhook) → Bedingungen → Ablauf aus Schritten im **visuellen Editor**: Verzweigung, Genehmigung, Feld setzen, Aufgabe, Benachrichtigung, E-Mail, Datensatz anlegen, Webhook, Warten, Beenden; Platzhalter wie `{titel}` oder `{link}`; Vorlagen zum Start
- **Testlauf** mit einem echten Datensatz: Bedingungen werden geprüft, Aktionen nur beschrieben; jede Ausführung mit Protokoll, Fehler werden gemeldet; Workflows lösen sich nicht endlos gegenseitig aus
- **Genehmigungen** (*Automatisierung → Genehmigungen*, mit Zähler im Menü): eine oder alle Zustimmungen, Frist mit Erinnerung, Ablehnung nur mit Begründung, Hinweis in der Akte – jede Entscheidung im Änderungsprotokoll
- **Berichte** (*Automatisierung → Berichte*): Datenquelle wählen (jedes Objekt, Verkaufsbelege und -positionen, Eingangsrechnungen, Bank, Tickets), Spalten mit Summe/Anzahl/Durchschnitt, Filter (auch „in diesem Monat“, „im Vorjahr“ …), Gruppierung nach Feld oder Zeitraum; als Tabelle, Balken, Linie oder Kennzahl; Export als PDF, Excel und CSV
- **Übersicht mit Kacheln** aus Berichten (für sich oder für alle) und **geplanter Versand** per E-Mail (täglich, wöchentlich, monatlich als PDF, Excel oder CSV) – jeder sieht nur die Daten, die er sehen darf
- **Kundenportal** unter `/portal` (eigene Anmeldung, barrierearm): Belege ansehen und herunterladen, **Angebote online annehmen** (mit Name, Bestätigung und optionaler Unterschrift – Prüfsumme des Angebots-PDF und Bestätigungs-PDF in der Kundenakte) oder ablehnen, freigegebene Dokumente aus der Akte, **Anfragen (Tickets)** mit Anhängen, Anschrift selbst pflegen; Einladung aus der Firmenakte oder unter *Kundenservice → Kundenportal*
- **Tickets** (*Kundenservice → Tickets*): Anfragen aus dem Portal, per Telefon oder E-Mail, Zuständigkeit (automatisch der Betreuer), Status, interne Notizen, Antwort per E-Mail-Hinweis an den Kunden; Nachrichten sind unveränderbar
- **API & Webhooks** (*Verwaltung → API & Webhooks*): API-Schlüssel mit genau den nötigen Rechten (Ablaufdatum, Sperren, Protokoll, 300 Anfragen pro Minute); Webhooks für Ereignisse wie „Angebot angenommen“ oder „Ticket eröffnet“ – signiert (HMAC-SHA256), mit Wiederholung bei Fehlern und Schutz des internen Netzes; öffentliche API-Dokumentation (OpenAPI)

Grenzen: E-Mail-Schritte, Einladungen und der geplante Versand brauchen ein Standard-Postfach (sonst gibt Nexus den
Einladungslink zum Weitergeben aus). Die Online-Annahme eines Angebots ist eine Textform-Erklärung mit Nachweis
(keine qualifizierte elektronische Signatur) – für Verträge mit Schriftformerfordernis nicht geeignet. Die
API-Dokumentation ist in Produktion aus und wird mit `API_DOCS=1` eingeschaltet.

Nächste Phase (7): Personal & Zeit – siehe [docs/05-ROADMAP.md](docs/05-ROADMAP.md).
