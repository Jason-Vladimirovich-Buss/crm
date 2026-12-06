# 04 – Deutsche Pflichten & Schnittstellen

Legende: ✅ selbst bauen · 🔌 über offizielle Schnittstelle/Anbieter anbinden · ⚠️ nicht selbst bauen (Zertifizierung/Zulassung oder hohes Haftungsrisiko)

> **Hinweis:** Diese Planung ist eine technische Umsetzungsplanung, keine Steuer- oder Rechtsberatung. DATEV-Export, Kontenzuordnung, Steuerschlüssel und Verfahrensdokumentation müssen mit dem **Steuerberater** abgestimmt werden. Rechtsstände regelmäßig prüfen (Stand der Planung: Dezember 2026).

---

## 1. GoBD (Grundsätze ordnungsmäßiger Buchführung) – im Kern

| Anforderung | Umsetzung |
|---|---|
| **Unveränderbarkeit** | ✅ Belege werden „festgeschrieben“; danach keine Änderung/Löschung, nur Storno/Gutschrift. Datenbank-Trigger verhindern Updates auf festgeschriebenen Datensätzen. |
| **Nachvollziehbarkeit** | ✅ Audit-Log mit verketteten Hashes (siehe 02, Abschnitt 8) |
| **Vollständigkeit & Zeitgerechtheit** | ✅ Lückenlose Nummernkreise, Zeitstempel, Warnung bei verspäteter Erfassung |
| **Ordnung** | ✅ Belegverknüpfung (Angebot → Auftrag → Lieferschein → Rechnung → Zahlung → Buchung) |
| **Revisionssichere Archivierung** | ✅ Original + SHA-256-Hash, S3 Object-Lock (WORM), E-Rechnung: **XML ist das Original** und wird aufbewahrt |
| **Aufbewahrungsfristen** | ✅ automatisch: **Buchungsbelege 8 Jahre**, Bücher/Inventare/Jahresabschlüsse/Arbeitsanweisungen **10 Jahre**, Handels- und Geschäftsbriefe **6 Jahre** (ab Ende des Kalenderjahres) |
| **Datenzugriff der Finanzverwaltung** | ✅ Z1 (Lesezugriff über Prüfer-Rolle), Z2 (Auswertungen), **Z3: Datenträgerüberlassung** im **Beschreibungsstandard** (`index.xml` + CSV, GDPdU-Format) |
| **Verfahrensdokumentation** | ✅ umgesetzt (*Verwaltung → Verfahrensdokumentation*): Kapitel mit Vorschlagstexten, Systemangaben automatisch (Firma, Nummernkreise, Rollen, Aktenplan, Sicherung, Protokollprüfung), Freigabe als PDF/A in unveränderbaren Versionen; fachlich mit Steuerberater fertigstellen |
| **Internes Kontrollsystem (IKS)** | ✅ Vier-Augen-Freigaben, Rechte-Trennung, Protokolle |
| **Ersetzendes Scannen** | ✅ Scan-Prozess nach TR-RESISCAN-Grundsätzen dokumentierbar (Scan, Prüfung, Hash, Protokoll) |

## 2. Rechnungen & Umsatzsteuer

### Pflichtangaben (§14 Abs. 4 UStG) – ✅ Prüfung vor Festschreibung
- Vollständiger Name und Anschrift von Leistendem und Empfänger
- Steuernummer **oder** USt-IdNr. des Leistenden
- Ausstellungsdatum, **fortlaufende Rechnungsnummer**
- Menge und Art der Lieferung / Umfang und Art der Leistung
- Zeitpunkt der Lieferung/Leistung (bzw. Leistungszeitraum)
- Entgelt nach Steuersätzen aufgeschlüsselt, Entgeltminderungen (Skonto, Rabatte)
- Steuersatz und Steuerbetrag bzw. Hinweis auf Steuerbefreiung
- **Kleinbetragsrechnungen bis 250 €** (§33 UStDV) mit reduzierten Angaben

### Sonderfälle – ✅ automatische Hinweistexte und Steuerlogik
| Fall | Hinweis/Logik |
|---|---|
| Reverse Charge (§13b UStG) | „Steuerschuldnerschaft des Leistungsempfängers“, USt-IdNr. beider Parteien |
| Innergemeinschaftliche Lieferung (§4 Nr. 1b, §6a) | Steuerfrei, USt-IdNr. Empfänger, Gelangensbestätigung, ZM-Meldung |
| Ausfuhr Drittland | Steuerfrei, Ausfuhrnachweis |
| Kleinunternehmer (§19 UStG) | Kein USt-Ausweis, Hinweis; Umsatzgrenzen überwachen |
| Differenzbesteuerung (§25a) | Hinweis, kein Steuerausweis |
| Bauleistungen | §13b, §48b-Freistellung |
| Gutschriftverfahren | Bezeichnung „Gutschrift“ |
| Anzahlungen/Abschläge | Steuer bei Vereinnahmung, korrekte Schlussrechnung mit Abzug |
| Ist-/Soll-Versteuerung | Steuer nach Zahlung bzw. Leistung in UStVA |

### E-Rechnung (Wachstumschancengesetz)
| Zeitpunkt | Pflicht (B2B, inländisch) |
|---|---|
| seit 01.01.2025 | Alle Unternehmen müssen E-Rechnungen **empfangen** können |
| ab 01.01.2027 | **Versandpflicht** für Unternehmen mit Vorjahresumsatz > 800.000 € |
| ab 01.01.2028 | **Versandpflicht für alle** Unternehmen |

Umsetzung:
- ✅ **Erzeugen:** XRechnung (UBL **und** CII) und **ZUGFeRD/Factur-X** (Profil EN 16931/Extended), PDF/A-3 mit eingebettetem XML
- ✅ **Empfangen:** Import per E-Mail-Postfach, Upload, Portal; Auslesen von XRechnung/ZUGFeRD; **menschenlesbare Ansicht**
- ✅ **Validieren** mit offiziellem **KoSIT-Validator** + XRechnung-Schematron (Container, regelmäßig aktualisieren)
- ✅ **Archivieren:** strukturierter Teil (XML) ist das Original
- 🔌 **Peppol** (über zertifizierten Access Point) und **ZRE/OZG-RE** für Behörden (Leitweg-ID Pflicht)

### Weitere USt-Themen
- 🔌 **USt-IdNr.-Prüfung** über BZSt **eVatR** (qualifizierte Bestätigungsabfrage, Ergebnis wird protokolliert) + EU-**VIES**
- ✅ **OSS** (One-Stop-Shop) für B2C-Fernverkäufe in der EU: Länder-Steuersätze, Meldedaten-Export
- 🔌 **Intrastat** (Destatis IDEV) ab Meldeschwelle

## 3. ELSTER (über ERiC)

**Voraussetzung:** Registrierung als Softwarehersteller im ELSTER-Entwicklerbereich → **Hersteller-ID** und ERiC-Bibliothek (kostenlos). ERiC ist für Windows, Linux und macOS verfügbar und läuft in einem eigenen Container auf dem Server. Authentifizierung je Mandant mit dessen **ELSTER-Zertifikat** (Organisationszertifikat), verschlüsselt gespeichert.

| Meldung | Status | Datenquelle |
|---|---|---|
| **Umsatzsteuer-Voranmeldung (UStVA)** | 🔌 | Rechnungen, Eingangsrechnungen, Kennzahlenzuordnung; Fälligkeit 10. des Folgemonats (+1 Monat bei Dauerfristverlängerung) |
| Antrag Dauerfristverlängerung / Sondervorauszahlung | 🔌 | Vorjahreswerte |
| **Zusammenfassende Meldung (ZM)** | 🔌 (an BZSt über ELSTER) | Innergemeinschaftliche Lieferungen/Leistungen |
| **Lohnsteuer-Anmeldung** | 🔌 (nur falls eigene Lohnabrechnung – nicht empfohlen) | Lohnsystem |
| **Mitteilung elektronischer Aufzeichnungssysteme (§146a AO)** | 🔌 | Kassen + TSE-Daten |
| Umsatzsteuer-Jahreserklärung | 🔌 später | Jahreswerte |
| E-Bilanz, Gewerbe-/Körperschaftsteuer | ⚠️ beim Steuerberater belassen | – |

Ablauf UStVA im System: Zeitraum wählen → automatische Berechnung → Kontrolle/Abweichungsliste → Freigabe (Vier-Augen) → Testübermittlung → Echtübermittlung → **Übertragungsprotokoll (PDF) in Akte „Steuern“** → Zahlung als offener Posten Finanzamt.

**Umgesetzt (Phase 5), solange ERiC nicht angebunden ist:** Nexus berechnet UStVA und ZM aus allen Belegen
(Ausgangs- und Eingangsrechnungen, Skonto, § 13b, innergemeinschaftlicher Erwerb, Kasse, Bankumsätze mit Steuersatz,
Reisekosten; Soll- und Ist-Versteuerung) mit Nachweis je Kennzahl, Fälligkeit nach § 108 AO inklusive Feiertagen
des Bundeslands und Dauerfristverlängerung (Sondervorauszahlung als Kz 39 im Dezember). Nach der Freigabe überträgt
man die Kennzahlen in **Mein ELSTER**, nutzt dort „Prüfen“ als Testlauf und sendet ab; Transferticket und
Übertragungsprotokoll (PDF) werden in Nexus erfasst – das Protokoll liegt unveränderbar im Ordner „Umsatzsteuer JJJJ“
der **Akte des Finanzamts**. Übermittelte Meldungen sind gesperrt; Korrekturen entstehen als berichtigte Meldung
(neue Version). Für die Direktübermittlung aus Nexus fehlen nur Hersteller-ID und Organisationszertifikat (siehe 10).

## 4. DATEV

| Schnittstelle | Status | Beschreibung |
|---|---|---|
| **DATEV-Format (EXTF) CSV** | ✅ | Buchungsstapel, Debitoren/Kreditoren-Stammdaten, Kontenbeschriftungen; Import beim Steuerberater in DATEV Kanzlei-Rechnungswesen |
| Kontenrahmen | ✅ | **SKR03 und SKR04**, Automatikkonten, Steuerschlüssel (BU-Schlüssel), Kostenstellen (KOST1/KOST2) |
| Belegverknüpfung | ✅ | Beleglink/Belegnummer in Buchungen, Belegbilder als ZIP-Export |
| **DATEV Rechnungsdatenservice / Belegbilderservice** | 🔌 | Direkte Übertragung zu **DATEV Unternehmen online**; benötigt DATEV-Entwickler-/Marketplace-Zugang und Freigabe durch Mandant/Steuerberater |
| DATEV Lohn (LODAS / Lohn und Gehalt) | 🔌 | Export von Stammdaten, Bewegungsdaten (Stunden, Zuschläge, Abwesenheiten) |
| Festschreibung | ✅ | Exportierte Zeiträume werden im System gesperrt |

Abnahme: Testexport mit Steuerberater, Abgleich Summen (SuSa) vor Produktivbetrieb.

## 5. Bank & Zahlungsverkehr

| Thema | Status | Details |
|---|---|---|
| Kontoabruf | 🔌 | **FinTS/HBCI 3.0** (PIN/TAN, PSD2-konform), **EBICS** (Firmenkunden), alternativ Aggregator **finAPI**/Tink |
| Kontoauszüge importieren | ✅ | **CAMT.053**, CAMT.052, MT940 (Altformat) |
| Zahlungsabgleich | ✅ | Automatisch über Rechnungsnummer, Betrag, IBAN, Regeln; Teilzahlung, Skonto, Sammelzahlung |
| Überweisungen | ✅ | **SEPA pain.001** (Datei oder Übergabe per FinTS/EBICS, TAN-Freigabe durch Benutzer) |
| Lastschriften | ✅ | **SEPA pain.008** (CORE/B2B), **Mandatsverwaltung** (Mandatsreferenz, Datum, Sequenz FRST/RCUR), **Gläubiger-ID**, Pre-Notification |
| IBAN/BIC | ✅ | Prüfziffernvalidierung |
| Online-Zahlung | 🔌 | Stripe, PayPal, GiroCode (QR auf Rechnung) |
| **Mahnwesen** | ✅ | Verzug nach 30 Tagen bzw. Mahnung (§286 BGB), **Verzugszinsen §288 BGB**: Basiszins **+ 9 Prozentpunkte (B2B)**, **+ 5 Prozentpunkte (B2C)**, **40 € Pauschale** (B2B); Basiszinssatz halbjährlich aktualisieren |
| Gerichtliches Mahnverfahren | 🔌 | Export/Übergabe Online-Mahnantrag bzw. Inkassodienstleister |

## 6. Personal & Arbeitsrecht

| Thema | Status | Details |
|---|---|---|
| **Arbeitszeiterfassung** | ✅ | Pflicht (BAG 13.09.2022): Beginn, Ende, Dauer; **ArbZG-Prüfung** (max. 10 h/Tag, 11 h Ruhezeit, Pausen 30/45 min); Aufbewahrung mind. 2 Jahre |
| Mindestlohn-Dokumentation | ✅ | Aufzeichnungen für Minijobber und Branchen nach §2a SchwarzArbG |
| Urlaub (BUrlG) | ✅ | Anspruch, Teilurlaub, Übertrag, Verfall nur nach **Hinweis des Arbeitgebers** (Hinweis-Workflow mit Nachweis) |
| Nachweisgesetz | ✅ | Vertragsbedingungen-Dokument aus Vorlage, Ablage in Personalakte |
| Arbeitsschutz | ✅ | Unterweisungen, Gefährdungsbeurteilung, G-Untersuchungen mit Fristen |
| Personalakte | ✅ | Besonders geschützt, Einsichtsrecht Mitarbeiter (§83 BetrVG), Zugriffsprotokoll |
| **Lohnabrechnung** | ⚠️ | Anbinden: DATEV Lohn, Lexware lohn+gehalt, Lohnbüro |
| **SV-Meldungen (DEÜV), Beitragsnachweise, eAU-Abruf, Lohnsteuerbescheinigung** | ⚠️ | Erfordern **ITSG-zertifizierte** Software → nur über Lohnsystem |
| Betriebsrat | ✅ | Rechte-/Protokollfunktionen so gestalten, dass Mitbestimmung (§87 Abs. 1 Nr. 6 BetrVG – technische Überwachung) beachtet wird; Konfiguration „keine Leistungsauswertung“ |

## 7. DSGVO & BDSG

| Anforderung | Umsetzung |
|---|---|
| Verzeichnis der Verarbeitungstätigkeiten (Art. 30) | ✅ Modul mit Vorlagen, verknüpft mit Objekten/Feldern |
| Rechtsgrundlage & Zweck | ✅ pro Datenkategorie hinterlegbar |
| **Auskunft (Art. 15)** | ✅ Ein Klick: alle Daten einer Person (Datensätze, Dokumente, Protokolle) als Export |
| **Berichtigung, Löschung (Art. 16/17)** | ✅ Löschanfrage-Workflow; Kollision mit Aufbewahrungspflicht → **Sperrung (Art. 18)** statt Löschung, automatische Löschung nach Fristablauf, **Löschprotokoll** |
| Datenübertragbarkeit (Art. 20) | ✅ maschinenlesbarer Export (JSON/CSV) |
| Widerspruch / Einwilligungen | ✅ Einwilligungsverwaltung mit Nachweis (Zeit, Text-Version, IP), **Double-Opt-In**, Werbewiderspruch (§7 UWG) |
| Privacy by Design/Default (Art. 25) | ✅ Minimal sichtbare Felder per Standard, Pseudonymisierung in Auswertungen |
| TOMs (Art. 32) | ✅ Verschlüsselung, Rechte, 2FA, Backups, Protokolle; TOM-Dokument wird generiert |
| Auftragsverarbeitung (Art. 28) | ✅ AV-Verträge verwalten (für Dienstleister); bei SaaS-Betrieb: eigener AV-Vertrag mit Kunden |
| Datenpannen (Art. 33) | ✅ Meldeworkflow mit 72-h-Frist |
| Bewerberdaten | ✅ automatische Löschung nach Frist (i. d. R. 6 Monate) |
| Hosting | ✅ Server in Deutschland/EU, keine US-Dienste ohne Rechtsgrundlage |

## 8. Kassen (nur falls Bargeschäft mit Kassensystem)

| Thema | Status |
|---|---|
| **TSE** (Technische Sicherheitseinrichtung, BSI-zertifiziert) | ⚠️ Cloud-TSE (z. B. fiskaly, Deutsche Fiskal) **anbinden** |
| **DSFinV-K**-Export | ✅ |
| Belegausgabepflicht | ✅ (Papier oder elektronisch, QR-Code) |
| Kassenmeldung an Finanzamt (§146a Abs. 4 AO) | 🔌 über ELSTER |
| Offene Ladenkasse | ✅ Zählprotokoll, Kassenbericht |

## 9. Weitere Pflichten & Themen

| Thema | Status |
|---|---|
| **Fahrtenbuch** (1-%-Regel-Alternative) | ✅ zeitnah, lückenlos, unveränderbar (gleiche Mechanik wie GoBD) |
| **Verpackungsgesetz** (LUCID-Mengenmeldung) | ✅ Mengenauswertung, Meldung manuell/🔌 |
| **ElektroG / BattG** (WEEE-Nummer) | ✅ Stammdaten + Pflichtangaben auf Belegen |
| **Barrierefreiheitsstärkungsgesetz (BFSG)** | ✅ Kundenportale und Shop-Schnittstellen barrierefrei (WCAG 2.1 AA) |
| **Geldwäschegesetz** (Güterhändler, Immobilien, Kanzleien) | ✅ Identifizierungs- und Dokumentationsworkflow, Bargeld-Schwellen |
| **Hinweisgeberschutzgesetz** (ab 50 Mitarbeitern) | ✅ anonymer Meldekanal als Modul, oder 🔌 externer Anbieter |
| **Lieferkettengesetz (LkSG)** | ✅ Lieferanten-Risikobewertung (für betroffene Unternehmen) |
| **Zuwendungsbestätigungen** (Vereine) | ✅ nach amtlichem Muster |
| **Elektronische Signatur (eIDAS)** | 🔌 qualifizierte Signatur über Vertrauensdiensteanbieter |
| **beA / beSt** (Kanzleien) | ⚠️ über zugelassene Schnittstelle |
| **Telematik-Infrastruktur** (Gesundheit) | ⚠️ nur zugelassene Systeme |
| **NIS2** (für betroffene Unternehmen) | ✅ Sicherheitsmaßnahmen + Meldeworkflow (siehe 06) |

## 10. Registrierungen & Vorbereitungen (vom Inhaber durchzuführen)

- [ ] **ELSTER:** Organisationszertifikat für die Firma + Entwickler-Registrierung für Hersteller-ID
- [ ] **DATEV:** Entwicklerkonto (DATEV Developer Portal), später Marketplace-Partnerschaft (für Verkauf als Produkt)
- [ ] **BZSt:** Zugang für eVatR (USt-IdNr.-Prüfung) – Abfrage mit eigener USt-IdNr.
- [ ] **Bank:** FinTS-Zugangsdaten bzw. EBICS-Vertrag; Gläubiger-ID bei der Bundesbank (für Lastschriften)
- [ ] **Peppol:** Vertrag mit Access-Point-Anbieter (falls Peppol-Versand)
- [ ] **Steuerberater:** Termin für Abstimmung Kontenrahmen, DATEV-Export, Verfahrensdokumentation
- [ ] **Datenschutzbeauftragter** (Pflicht ab 20 Personen, die regelmäßig mit personenbezogenen Daten arbeiten)
