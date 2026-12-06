# 03 – Module & Branchenpakete

Legende: **[K]** = Kern, immer aktiv · **[M]** = Modul, pro Mandant zuschaltbar · **[B]** = Branchenpaket · ⚠️ = nur anbinden (Zertifizierung/Zulassung nötig)

---

## A. Stammdaten [K]

- **Kontakte:** Firmen und Personen (eine Person kann zu mehreren Firmen gehören), Rollen (Kunde, Lieferant, Interessent, Partner, Bewerber, Mitarbeiter …), mehrere Adressen (Rechnung, Lieferung), Kommunikationswege, Bankverbindungen + SEPA-Mandate, Steuerdaten (USt-IdNr., Steuernummer, Leitweg-ID), Zahlungsbedingungen, Preislisten, Sprache, Dublettenprüfung, Firmen-Hierarchien (Konzern)
- **Artikel & Leistungen:** Produkte, Dienstleistungen, Stundensätze, Varianten, Einheiten, Preise (Staffel, Kundengruppen, Zeiträume), Steuersatz, Erlöskonto, Bilder, EAN/GTIN
- **Einstellungen:** Steuersätze, Zahlungsbedingungen, Lieferbedingungen (Incoterms), Währungen + Kurse (EZB), Länder, Feiertage je Bundesland

## B. CRM & Vertrieb [M]

- **Leads:** Erfassung (Webformular, E-Mail, Import, Visitenkarten-Scan), Qualifizierung, Lead-Scoring, Umwandlung in Kontakt + Verkaufschance
- **Verkaufschancen/Pipeline:** mehrere Pipelines, Phasen mit Wahrscheinlichkeit, Kanban, Prognose, Verlustgründe
- **Aktivitäten:** Anrufe, Termine, Besuche, Aufgaben, Besuchsberichte
- **Vertriebsgebiete**, Provisionen, Ziele/Quoten
- **Telefonie (CTI):** Anrufererkennung, Klick-zum-Wählen, Anrufprotokoll (Sipgate, Placetel, 3CX, Teams)

## C. Marketing [M]

- Zielgruppen/Segmente aus beliebigen Filtern
- **Newsletter** mit Double-Opt-In, Abmeldelink, Einwilligungsnachweis
- Kampagnen + Erfolgsmessung, Webformulare, Landingpages
- Veranstaltungen/Events mit Anmeldung
- Serienbriefe/Serien-E-Mails

## D. Verkauf & Auftragsabwicklung [M]

- **Belegkette:** Angebot → Auftragsbestätigung → Lieferschein → Rechnung → (Gutschrift/Storno) – jeder Beleg aus dem vorherigen per Klick
- Positionen: Artikel, Freitext, Zwischensummen, Gruppen, optionale Positionen, Rabatte, Alternativpositionen
- **Abschlags-, Teil- und Schlussrechnungen**, Anzahlungen
- **Wiederkehrende Rechnungen/Abos** (monatlich, jährlich), Vertragsabrechnung
- **E-Rechnung** (XRechnung/ZUGFeRD), PDF/A, Versand per E-Mail/Peppol/Post (Druckdienst)
- Angebote online annehmen (Kundenportal, mit Unterschrift)
- Mehrsprachige Belege, Fremdwährung
- Retouren/Reklamationen

## E. Finanzen [M]

- **Offene Posten** Debitoren/Kreditoren
- **Bank:** Kontoabruf, automatischer Zahlungsabgleich, Regeln, Splitbuchungen
- **Zahlungsverkehr:** SEPA-Überweisungen, Sammellastschriften, Zahlungsvorschläge (Skonto-Optimierung)
- **Mahnwesen:** Mahnstufen, Gebühren, Verzugszinsen, Mahnsperre, Übergabe Inkasso/Mahngericht
- **Eingangsrechnungen:** Erfassung (OCR/E-Rechnung), Prüf- und Freigabeworkflow, Zuordnung zu Bestellung/Kostenstelle/Projekt
- **Kassenbuch** (bar), Belege fotografieren
- **Reisekosten & Spesen:** Belege per Handy, Verpflegungspauschalen, Kilometergeld, Freigabe
- **Buchungsvorbereitung:** Kontierung nach SKR03/04 → **DATEV-Export** (siehe 04)
- **Umsatzsteuer:** UStVA, ZM über ELSTER
- **Optional später:** vollständige Finanzbuchhaltung (doppelte Buchführung, BWA, SuSa, Jahresabschluss-Vorbereitung) – erst nach Abstimmung mit Steuerberater; Anlagenbuchhaltung mit AfA

## F. Controlling [M]

- Kostenstellen, Kostenträger, Budgets (Plan/Ist)
- **Liquiditätsplanung** aus offenen Posten, Aufträgen, wiederkehrenden Kosten
- Deckungsbeitragsrechnung pro Kunde/Projekt/Artikel
- Kennzahlen-Dashboard (Umsatz, Marge, DSO, Auftragsbestand)

## G. Einkauf [M]

- Bedarfsmeldungen/Bestellanforderungen mit Freigabe
- Anfragen an mehrere Lieferanten, Preisvergleich
- Bestellungen, Auftragsbestätigungen, Liefertermin-Überwachung
- Wareneingang, Rechnungsprüfung (Bestellung ↔ Lieferung ↔ Rechnung)
- Lieferantenbewertung, Rahmenverträge

## H. Lager & Logistik [M]

- Mehrere Lager, Lagerplätze, Umlagerungen
- Bestandsführung, Mindestbestand, automatische Bestellvorschläge
- Chargen, Seriennummern, MHD
- Kommissionierung, Packen, **Versandlabels** (DHL, DPD, UPS, GLS, Sendcloud), Sendungsverfolgung
- Inventur (Stichtag/permanent), Barcode/QR-Scanner per Handy
- Bewertung (Durchschnitt, FIFO)

## I. Produktion [M]

- Stücklisten (mehrstufig), Arbeitspläne, Arbeitsplätze/Maschinen
- Fertigungsaufträge, Materialbedarfsplanung (MRP)
- Rückmeldung (Zeit, Menge, Ausschuss), Nachkalkulation
- Kapazitätsplanung

## J. Projekte [M]

- Projekte mit Phasen, Aufgaben, Meilensteinen, **Gantt**, Kanban
- Ressourcenplanung (wer ist wann verfügbar)
- **Zeiterfassung** (Stoppuhr, manuell, mobil) auf Projekt/Aufgabe
- Budget (Stunden/Geld), Fortschritt, Nachkalkulation
- Abrechnung: Festpreis, nach Aufwand, Meilensteine
- Projektakte, Kundenfreigaben im Portal

## K. Service & Support [M]

- **Ticketsystem:** E-Mail/Portal/Telefon → Ticket, Kategorien, Prioritäten, **SLA** mit Eskalation
- Wissensdatenbank (intern + öffentlich)
- Wartungsverträge, Servicepläne
- Kundenzufriedenheit (Umfragen)

## L. Außendienst [M]

- Einsatzplanung (Disposition, Karte, Routen)
- Mobile Auftragsbearbeitung: Checklisten, Fotos, Materialverbrauch, Zeiten
- **Unterschrift des Kunden** auf dem Tablet → Rapport/Arbeitsnachweis als PDF
- **Offline-fähig**, Synchronisation bei Empfang

## M. Personal (HR) [M]

- **Personalakte** (digital, besonders geschützt): Verträge, Zeugnisse, Bescheinigungen, Abmahnungen, Fristen (Probezeit, Befristung)
- **Arbeitszeiterfassung** (Pflicht): Kommen/Gehen/Pausen, mobil/Terminal, Arbeitszeitmodelle, Überstunden, ArbZG-Prüfung (Höchstarbeitszeit, Ruhezeiten)
- **Urlaub & Abwesenheiten:** Anträge, Genehmigung, Resturlaub, Krankheit, Teamkalender
- Schichtplanung
- **Recruiting:** Stellen, Bewerbungen, Bewerberportal, Ablauf, DSGVO-Löschfristen (6 Monate nach Absage)
- On-/Offboarding-Checklisten (Hardware, Zugänge)
- Schulungen, Qualifikationen, Unterweisungen (Arbeitsschutz) mit Fristen
- Mitarbeitergespräche, Ziele
- ⚠️ **Lohnabrechnung, SV-Meldungen, eAU:** Übergabe an DATEV Lohn / Lexware / externes Lohnbüro

## N. Verträge [M]

- Alle Vertragsarten (Kunden, Lieferanten, Miete, Leasing, Versicherung, Software, Arbeitsverträge)
- Laufzeit, Kündigungsfrist, **automatische Erinnerung**, Verlängerungen
- Wiederkehrende Kosten/Erlöse → Liquiditätsplanung

## O. Anlagen, Inventar & IT [M]

- Inventar mit Standort, Verantwortlichem, QR-Etikett
- Wartungs- und Prüfpläne (UVV, DGUV V3, TÜV) mit Fristen
- IT-Assets, Lizenzen, Zugänge (Ausgabe an Mitarbeiter)
- Anlagenbuchhaltung/AfA (mit Finanzen)

## P. Fuhrpark [M]

- Fahrzeuge, Fahrer, Führerscheinkontrolle (mit Frist)
- Fahrtenbuch (finanzamtskonform: lückenlos, unveränderbar)
- TÜV/HU, Inspektionen, Reifen, Schäden, Tankkarten, Leasing
- Fahrzeugreservierung

## Q. Qualitätsmanagement [M]

- QM-Handbuch, Prozessbeschreibungen, Dokumentenlenkung (Freigabe, Version, Lesebestätigung)
- Reklamationen (8D), Korrektur- und Vorbeugemaßnahmen
- Interne Audits, Maßnahmenverfolgung (ISO 9001/14001/27001)
- Risiken & Chancen

## R. Portale [M]

- **Kundenportal:** Belege, Rechnungen, Tickets, Projekte, Dokumente, Angebote annehmen, Daten ändern
- **Lieferantenportal:** Bestellungen bestätigen, Rechnungen hochladen
- **Mitarbeiterportal/App:** Zeiterfassung, Urlaub, Gehaltsabrechnungen (aus Lohnsystem), Dokumente, Spesen
- **Bewerberportal**

## S. Zusammenarbeit [M]

- Interner Chat (Kanäle, Direktnachrichten, an Datensätze gebunden)
- Wiki/Wissen, Ankündigungen
- Raum- und Ressourcenbuchung

## T. Integrationen [M]

| Bereich | Anbindungen |
|---|---|
| Steuer/Buchhaltung | DATEV, ELSTER, lexoffice, sevDesk |
| Bank | FinTS/HBCI, EBICS, finAPI/PSD2, PayPal, Stripe |
| E-Mail/Kalender | IMAP/SMTP, Microsoft 365, Google Workspace, CalDAV/CardDAV |
| Shops/Marktplätze | Shopify, WooCommerce, Shopware, Amazon, eBay |
| Versand | DHL, DPD, UPS, GLS, Hermes, Sendcloud |
| Telefonie | Sipgate, Placetel, 3CX, Microsoft Teams |
| Signatur | Skribble, DocuSign, D-Trust |
| E-Rechnung | Peppol (Access Point), ZRE/OZG-RE (Behörden) |
| Sonstiges | Zapier/n8n (Webhooks), Kartendienste (OpenStreetMap) |

---

## Branchenpakete [B]

Jedes Paket liefert: Objekte, Felder, Ansichten, Workflows, Vorlagen, Berichte, ggf. Sonderlogik.

| Paket | Inhalt |
|---|---|
| **Handwerk & Bau** | Aufmaß, Leistungsverzeichnisse **GAEB**, Artikeldaten **DATANORM/UGL**, Großhändleranbindung **IDS-Connect**, Baustellenakte, Bautagebuch, Regieberichte, Abschlags-/Schlussrechnung nach VOB, §13b, §48b-Freistellungsbescheinigung, Bauabzugsteuer, Wartungsverträge |
| **Handel & E-Commerce** | Shop-Sync (Artikel, Bestand, Bestellungen), Marktplätze, Retouren, Versand, Verpackungsgesetz (LUCID-Mengenmeldung), Dropshipping |
| **Dienstleistung & Agentur** | Retainer, Stundenkontingente, Projektabrechnung, Kreativ-Freigaben im Portal |
| **Produktion & Industrie** | Produktion (I), Maschinenwartung, Prüfmittel, Chargenrückverfolgung |
| **Immobilien & Hausverwaltung** | Objekt-, Einheiten-, Mieterakten, Mietverträge, Sollstellung, Mieteingänge, **Nebenkostenabrechnung**, WEG-Verwaltung, Eigentümerversammlung, Handwerkeraufträge |
| **Kanzlei (Recht/Steuer)** | Mandatsakten, Kollisionsprüfung, **Fristenkalender** mit Vorfristen, RVG/StBVV-Abrechnung, Zeiterfassung, Fremdgeld; ⚠️ **beA** über zugelassene Software/Schnittstelle |
| **Gastronomie & Einzelhandel** | Kasse, Tische, Reservierungen; ⚠️ **TSE** (zertifiziert) anbinden, **DSFinV-K**-Export, Kassenmeldung |
| **Gesundheit & Pflege** | Nur Verwaltung (Termine, Personal, Dienstpläne, Dokumente); ⚠️ Abrechnung KV/Kassen und **Telematik-Infrastruktur** über zugelassene Software |
| **Bildung & Training** | Kurse, Teilnehmer, Anmeldungen, Zertifikate, Dozenten |
| **Vereine & Verbände** | Mitglieder, Beiträge, SEPA-Lastschrift, **Zuwendungsbestätigungen**, Ehrenamt, Versammlungen |
| **Logistik & Transport** | Touren, Fahrzeuge, Frachtbriefe, Lenkzeiten-Dokumentation |
| **Event & Veranstaltung** | Events, Tickets, Teilnehmer, Ressourcen, Lieferanten |
| **Öffentlich/Behördenkunden** | XRechnung-Pflicht, Leitweg-IDs, Vergabeunterlagen |

## Abhängigkeiten der Module

```
Kern ──► Stammdaten ──► CRM ──► Marketing
                    ├─► Verkauf ──► Finanzen ──► Controlling
                    │            └─► Lager ──► Produktion
                    ├─► Einkauf ──┘
                    ├─► Projekte ──► Außendienst
                    ├─► Service
                    ├─► Personal
                    └─► Verträge / Anlagen / Fuhrpark / QM
Portale nutzen alle aktivierten Module.
```
