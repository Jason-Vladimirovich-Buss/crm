# 02 – Plattform-Kern (Baukasten)

Der Kern ist das Wichtigste am ganzen System. Wenn er steht, ist jeder weitere Bereich zum großen Teil **Konfiguration statt Programmierung**.

## 1. Mandanten & Organisation

- **Mandant** = eine Firma (eigene Daten, eigene Einstellungen, eigene Nummernkreise, eigenes Logo/Briefpapier).
- Ein Benutzer kann Zugriff auf **mehrere Mandanten** haben (z. B. Holding mit Tochterfirmen, Steuerberater).
- Innerhalb eines Mandanten: **Standorte, Abteilungen, Teams, Kostenstellen**.
- Datentrennung doppelt abgesichert: `tenant_id` in jeder Tabelle **plus** PostgreSQL **Row-Level-Security**.
- Mandanten-Einstellungen: Rechtsform, Steuernummer, USt-IdNr., Finanzamt, Kontenrahmen (SKR03/04), Geschäftsjahr, Kleinunternehmer ja/nein, Ist-/Soll-Versteuerung, Bankverbindungen, Gläubiger-ID, Logo, Farben.

## 2. Benutzer, Rollen & Rechte

- Benutzer mit **2FA** (TOTP/Passkey), Passwort-Richtlinien, Sitzungsverwaltung, Geräteliste.
- **Rollen** (z. B. Geschäftsführung, Vertrieb, Buchhaltung, Personal, Lager, Außendienst, Azubi, Steuerberater, Externer).
- Rechte auf vier Ebenen:
  1. **Modul** – darf Bereich „Personal“ öffnen?
  2. **Objekt + Aktion** – lesen / anlegen / ändern / löschen / exportieren / freigeben je Objekttyp
  3. **Feld** – z. B. „Gehalt“ nur für Personal sichtbar
  4. **Datensatz** – Regeln wie „nur eigene“, „eigenes Team“, „eigener Standort“, „zugewiesen an mich“, oder frei definierte Filter
- **Vertretungsregeln** (Urlaub) und **zeitlich begrenzte Zugriffe** (z. B. Prüfer, Steuerberater).
- Zugriff für **Externe** über Portale mit stark eingeschränkten Rechten.

## 3. Objekt-Designer (eigene Datentypen)

Jeder Datentyp – eingebaut oder selbst angelegt – wird gleich behandelt.

**Objektdefinition:**
- Name, Plural, Symbol, Nummernkreis (z. B. `FZ-{JJJJ}-{00000}`), Aktenfähig ja/nein, Modul-Zugehörigkeit

**Feldtypen:**
Text, Langtext, Rich-Text, Zahl, Betrag (mit Währung), Prozent, Datum, Datum+Zeit, Dauer, Ja/Nein, Auswahl, Mehrfachauswahl, Status (mit Ablauf), E-Mail, Telefon, URL, Adresse (mit Geokoordinaten), IBAN (mit Prüfung), Benutzer, Verknüpfung (1:n, n:m), Datei, Bild, Unterschrift, Formel (berechnet), Rollup (Summe aus verknüpften), Auto-Nummer, Tags, Bewertung, Farbe, JSON

**Feldoptionen:** Pflichtfeld, eindeutig, Standardwert, Validierung (Regex, Min/Max), Hilfetext, Sichtbarkeit nach Bedingung, verschlüsselt speichern, DSGVO-Kategorie (personenbezogen/besonders sensibel), Aufbewahrungsfrist.

**Technische Umsetzung:**
- Eingebaute Objekte (Kontakt, Rechnung, …) = **echte Tabellen** (Performance, Buchhaltungslogik).
- Eigene Felder auf eingebauten Objekten = Spalte `custom JSONB` mit Indizes.
- Komplett eigene Objekte = generische Tabelle `records` (`object_id`, `data JSONB`) mit generierten Indizes; bei Bedarf „Materialisierung“ in eigene Tabelle.
- Alle Definitionen sind **versioniert** und als Paket export-/importierbar (für Branchenpakete).

## 4. Ansichten & Oberfläche

- **Ansichtstypen:** Liste/Tabelle, Kanban, Kalender, Gantt, Karte, Galerie, Pivot, Formular
- **Formular-Designer:** Abschnitte, Spalten, Tabs, bedingte Felder, eingebettete Unterlisten (z. B. Rechnungspositionen)
- **Gespeicherte Filter** (persönlich / Team / alle), Spalten, Sortierung, Gruppierung
- **Massenbearbeitung**, Import (CSV/Excel mit Feldzuordnung und Dublettenprüfung), Export (CSV/Excel/PDF)
- **Globale Suche** (Strg+K) über alle Objekte, Akten und Dokumentinhalte
- **Favoriten, zuletzt angesehen, Tastenkürzel**
- Hell-/Dunkelmodus, Mandantenfarben

## 5. Akten-System

Jedes Objekt mit „aktenfähig = ja“ bekommt automatisch eine **Akte**.

### Inhalt einer Akte
| Bereich | Beschreibung |
|---|---|
| **Kopf** | Aktenzeichen, Titel, Status, Verantwortlicher, Aktenplan-Kategorie, Vertraulichkeit |
| **Zeitleiste** | Chronologisch: E-Mails, Anrufe, Notizen, Dokumente, Termine, Aufgaben, Statusänderungen, Systemereignisse |
| **Dokumente** | Ordnerstruktur, Versionen, Vorschau (PDF/Bilder/Office), OCR, Volltext, Check-in/Check-out |
| **Aufgaben & Wiedervorlagen** | Mit Fälligkeit, Zuweisung, Erinnerung |
| **Fristen** | Gesetzliche/vertragliche Fristen mit Vorfrist und Eskalation |
| **Beteiligte** | Personen/Firmen mit Rolle (z. B. Kunde, Gegner, Gutachter, Ansprechpartner) |
| **Verknüpfte Akten** | Beziehungen zwischen Akten |
| **Kommunikation** | E-Mail direkt aus der Akte senden, wird automatisch abgelegt |
| **Berechtigungen** | Erbt vom Objekt, kann pro Akte eingeschränkt werden (z. B. Personalakte, Geheimhaltung) |
| **Aufbewahrung** | Frist, Sperrung, Löschdatum, Löschprotokoll |

### Aktenplan
- Frei konfigurierbarer, hierarchischer Aktenplan je Mandant (z. B. `1 Verwaltung / 1.2 Verträge`).
- Vorlagen pro Branche (Kanzlei, Verwaltung, Immobilien, Personal).

### Dokumentenmanagement (DMS)
- Upload per Drag & Drop, E-Mail-Import, **Scan-Ordner/Scan-zu-E-Mail**, Handy-Kamera
- Automatische **Klassifizierung** (Rechnung, Vertrag, Lieferschein …) und **Zuordnung** (KI + Regeln)
- **OCR** → Volltextsuche; bei Eingangsrechnungen Datenerkennung (Betrag, Datum, Lieferant, IBAN) bzw. Auslesen der E-Rechnung
- **Revisionssicher:** Hash (SHA-256) beim Ablegen, Object-Lock im Speicher, Original bleibt immer erhalten
- Vorlagen mit Platzhaltern (Briefe, Verträge, Bescheinigungen) → PDF
- Elektronische Unterschrift: einfach (Zeichnen) im System, **qualifiziert** über Anbieter (z. B. Skribble, DocuSign, D-Trust)

## 6. Workflows & Automatisierung

**Auslöser:** Datensatz angelegt/geändert/Status gewechselt, Feld erreicht Wert, Zeitplan (täglich/monatlich), Datum erreicht (z. B. 30 Tage vor Vertragsende), E-Mail eingegangen, Webhook, manuell (Button)

**Bedingungen:** beliebige Feldvergleiche, UND/ODER, Rollen

**Aktionen:**
- Feld setzen, Datensatz anlegen/ändern, Aufgabe anlegen, Benachrichtigung, E-Mail/Brief aus Vorlage, PDF erzeugen, Akte anlegen
- **Genehmigung anfordern** (ein- oder mehrstufig, z. B. Bestellung > 5.000 € → Geschäftsführung)
- Webhook aufrufen, Plugin-Aktion, Warten (Verzögerung)

**Statusabläufe:** Pro Objekt definierbar, welche Statuswechsel erlaubt sind und wer sie ausführen darf (z. B. Angebot: Entwurf → Versendet → Angenommen/Abgelehnt).

**Visueller Editor** (Flussdiagramm), **Ausführungsprotokoll**, Testmodus.

## 7. Kommunikation (Kernfunktion)

- **Benachrichtigungen:** in der App, E-Mail, Push (PWA/Desktop), Zusammenfassung täglich
- **@Erwähnungen** und Kommentare an jedem Datensatz
- **Aktivitäten** (Anruf, Termin, Besuch, Notiz) einheitlich für alle Objekte
- **Kalender** (persönlich, Team, Ressourcen wie Räume/Fahrzeuge), CalDAV/Outlook/Google-Synchronisation

## 8. Audit-Log (GoBD)

- **Jede** Änderung an jedem Datensatz: wer, wann, was (alter Wert → neuer Wert), von wo (IP, Gerät), über welchen Weg (UI, API, Workflow, Import)
- Append-only Tabelle, verkettete Hashes (Manipulation erkennbar), nicht durch Benutzer löschbar
- Zusätzlich **Zugriffsprotokoll** für sensible Daten (wer hat Personalakte geöffnet?)
- Ansicht „Verlauf“ an jedem Datensatz

## 9. Nummernkreise

- Pro Mandant und Objekttyp, mit Muster (`RE-{JJJJ}-{00000}`), Jahreswechsel-Reset optional
- **Lückenlos** und vergabesicher (Datenbank-Sequenz in Transaktion) für Rechnungen
- Nummer wird erst beim **Festschreiben** vergeben, nicht beim Entwurf

## 10. Berichte & Dashboards

- Berichts-Designer: Objekt wählen → Felder, Filter, Gruppierung, Summen → Tabelle oder Diagramm
- Dashboards pro Benutzer/Rolle mit Kacheln (Kennzahlen, Diagramme, Listen, Aufgaben)
- Geplanter Versand (z. B. jeden Montag Umsatzbericht per E-Mail)
- Export nach Excel/PDF

## 11. API & Integration

- REST-API mit **OpenAPI-Doku**, automatisch auch für eigene Objekte
- **API-Schlüssel** pro Integration mit eingeschränkten Rechten, OAuth2 für Drittanbieter
- **Webhooks** für alle Ereignisse (mit Signatur und Wiederholung)
- Ratenbegrenzung, Protokoll aller API-Zugriffe

## 12. KI-Funktionen (optional, abschaltbar)

- Belege und E-Mails auslesen und zuordnen
- Zusammenfassung einer Akte („Was ist der Stand?“)
- Fragen in natürlicher Sprache an die Daten („Umsatz mit Kunde X dieses Jahr?“) – nur im Rahmen der Benutzerrechte
- Antwortentwürfe für E-Mails, Textvorschläge
- Datenschutz: Anbieter mit AV-Vertrag und EU-Verarbeitung, oder lokales Modell; pro Mandant abschaltbar

## 13. Kern-Datenmodell (Auszug)

```
tenants            (id, name, settings jsonb, ...)
users              (id, email, password_hash, mfa, ...)
memberships        (user_id, tenant_id, roles[])
roles / permissions(id, tenant_id, object, action, field, record_rule)
org_units          (id, tenant_id, type[standort|abteilung|team|kostenstelle], parent_id)

object_definitions (id, tenant_id, key, label, is_system, is_file_enabled, numbering, ...)
field_definitions  (id, object_id, key, type, options jsonb, ...)
records            (id, tenant_id, object_id, number, data jsonb, owner_id, ...)   -- eigene Objekte
relations          (id, tenant_id, from_object, from_id, to_object, to_id, role)

files_akten        (id, tenant_id, object, record_id, aktenzeichen, plan_id, status, retention_until)
documents          (id, tenant_id, akte_id, folder, title, current_version_id, doc_type)
document_versions  (id, document_id, storage_key, sha256, mime, size, ocr_text, created_by)
timeline_entries   (id, tenant_id, object, record_id, type, payload jsonb, created_at)
tasks / deadlines  (...)

workflows          (id, tenant_id, trigger jsonb, conditions jsonb, actions jsonb, active)
workflow_runs      (...)
audit_log          (id, tenant_id, user_id, object, record_id, action, diff jsonb, prev_hash, hash, at)
number_sequences   (tenant_id, key, year, last_value)
```

Fachmodule (Kontakte, Rechnungen, Buchungen, Artikel, …) haben **eigene, feste Tabellen** und hängen sich über dieselben Mechanismen (Akten, Zeitleiste, Audit, Rechte, eigene Felder) an den Kern.
