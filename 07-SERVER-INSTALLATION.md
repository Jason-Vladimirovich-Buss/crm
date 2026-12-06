# 07 – Server-Installation, Umzug & Notfall

Anleitung für den Betrieb auf einem eigenen Server in Deutschland – damit alle Mitarbeiter per Browser oder Handy
von überall mit Nexus arbeiten. Zeitaufwand: etwa 30 Minuten.

## 1. Was Sie brauchen

| Was | Empfehlung | ca. Kosten |
|---|---|---|
| Server | Cloud-Server mit **4 vCPU und 8 GB RAM** (z. B. Hetzner, IONOS, netcup), Standort Deutschland, **Ubuntu 24.04** | ~8–15 €/Monat |
| Adresse | Subdomain der Firmen-Domain, z. B. `crm.meinefirma.de` | meist vorhanden |
| Externe Sicherung | S3-Speicher in Deutschland: Hetzner Object Storage, IONOS S3, … (Bucket anlegen, Zugangsschlüssel erzeugen) | ab ~5 €/Monat |
| SSH-Schlüssel | auf Ihrem PC: `ssh-keygen -t ed25519` (PowerShell), öffentlichen Schlüssel beim Anbieter hinterlegen | – |

Beim Serveranbieter einen **Auftragsverarbeitungsvertrag (AVV)** abschließen (bei Hetzner im Kundenkonto, Art. 28 DSGVO).

## 2. Server einrichten (automatisch)

1. Server mit Ubuntu 24.04 anlegen, dabei Ihren **SSH-Schlüssel** auswählen.
2. Beim Domain-Anbieter einen **A-Eintrag** anlegen: `crm.meinefirma.de` → IP-Adresse des Servers.
3. Anmelden und Nexus installieren:

```bash
ssh root@<server-ip>
git clone <repository-url> /opt/nexus
bash /opt/nexus/scripts/server-setup.sh --domain crm.meinefirma.de
```

Das Skript `scripts/server-setup.sh`:

- aktualisiert das System, aktiviert automatische Sicherheitsupdates und stellt die Zeitzone ein
- richtet die **Firewall** ein (nur SSH, HTTP, HTTPS) und **fail2ban** gegen Angriffe auf SSH
- erlaubt SSH nur noch mit Schlüssel. Das passiert nur, wenn bereits ein Schlüssel hinterlegt ist, damit man sich nicht aussperrt.
- installiert Docker und legt `docker/.env` mit zufälligem Datenbank-Passwort und Schlüssel (`APP_SECRET`) an
- baut und startet Nexus. **Caddy** holt das HTTPS-Zertifikat automatisch (Let's Encrypt).

Das Skript kann gefahrlos erneut ausgeführt werden; vorhandene Einstellungen bleiben erhalten.
`docker/.env` zusätzlich im Passwort-Manager ablegen.

Danach `https://crm.meinefirma.de` öffnen:

- **Neu beginnen:** Firma und Administrator anlegen.
- **Umzug vom eigenen Rechner:** „Aus Sicherung wiederherstellen“ (siehe Abschnitt 3).

<details><summary>Ohne Skript (von Hand)</summary>

```bash
apt update && apt upgrade -y && apt install -y git ufw fail2ban unattended-upgrades
curl -fsSL https://get.docker.com | sh
ufw allow OpenSSH && ufw allow 80/tcp && ufw allow 443/tcp && ufw allow 443/udp && ufw enable
git clone <repository-url> /opt/nexus && cd /opt/nexus/docker
cp .env.example .env && nano .env      # DOMAIN, POSTGRES_PASSWORD, APP_SECRET
mkdir -p backups restore && chown 1000:1000 backups
docker compose up -d --build
```
</details>

## 3. Umzug: vom eigenen Rechner auf den Server

Der Weg führt über die **externe, verschlüsselte Sicherung**. Sie enthält Datenbank, alle Dokumente und den
Schlüssel der Installation. 2FA- und Postfach-Passwörter funktionieren deshalb auch auf dem Server mit neuem `APP_SECRET`.

1. **Lokal** (Nexus auf Ihrem Rechner): *Verwaltung → System & Sicherung → Datensicherung*
   - Ziel **S3-Speicher** wählen: Adresse, Region, Bucket, Zugangsschlüssel
   - **Sicherungspasswort** festlegen (mind. 12 Zeichen) und sicher notieren
   - „Verbindung testen“ → „Speichern“ → **„Jetzt sichern“**
2. **Server** einrichten (Abschnitt 2), dann `https://crm.meinefirma.de` öffnen.
3. Auf der Einrichtungsseite **„Aus Sicherung wiederherstellen“** wählen:
   - dieselben S3-Angaben und das Sicherungspasswort eingeben
   - „Sicherungen anzeigen“ → den neuesten Stand wählen → „Wiederherstellung starten“
4. Nexus lädt Dokumente und Datenbank, übernimmt die verschlüsselten Werte und vermerkt die
   Wiederherstellung im Änderungsprotokoll jeder Firma. Danach **mit dem bisherigen Zugang anmelden**.
5. Lokal Nexus beenden. Ab jetzt arbeiten alle auf dem Server weiter; die externe Kopie läuft automatisch
   an dasselbe S3-Ziel weiter.

**Ohne S3** (z. B. über einen USB-Stick): lokal als Ziel einen **Ordner** wählen und sichern. Den Ordner dann auf den
Server kopieren (`scp -r <ordner>/* root@<server-ip>:/opt/nexus/docker/restore/`). Bei der Einrichtung „Ordner“ mit
dem Pfad `/restore` wählen. Danach unter *System → Datensicherung* ein dauerhaftes Ziel für die externe Kopie einrichten.

Per Kommandozeile geht es ebenfalls (Nexus muss dabei leer sein):

```bash
cd /opt/nexus/docker
docker compose exec -e BACKUP_PASSWORD='…' -e OFFSITE_S3_ENDPOINT=https://… -e OFFSITE_S3_BUCKET=… \
  -e OFFSITE_S3_ACCESS_KEY=… -e OFFSITE_S3_SECRET_KEY=… app node apps/api/dist/cli.js restore-offsite
```

## 4. Datensicherung (läuft automatisch)

Einstellungen unter *Verwaltung → System & Sicherung → Datensicherung*:

- **Täglich** zur eingestellten Uhrzeit (Standard 02:15): Datenbank + alle Dokumente nach `docker/backups/`.
  Eine verpasste Sicherung (Server war aus) wird nachgeholt.
- **Aufbewahrung:** je Tag die letzten 30 Tage, je Monat die letzten 12 Monate (einstellbar). Dokumente werden nie aus der Sicherung gelöscht.
- **Externe Kopie** nach jeder Sicherung, verschlüsselt mit AES-256-GCM. Das Passwort wird per scrypt zum Schlüssel;
  der Speicheranbieter sieht weder Inhalte noch Dateinamen. Die Kopie wird **inkrementell** angelegt: Jedes Dokument wird nur einmal hochgeladen.
- **Wiederherstellungstest** alle 30 Tage automatisch: Die neueste Sicherung wird in eine leere Datenbank eingespielt
  und geprüft – Zeilen je Tabelle, Hash-Kette des Änderungsprotokolls, jede Dokumentdatei. Ergebnis im Verlauf, bei Fehlern Alarm.
- Sofort sichern bzw. testen: Knöpfe „Jetzt sichern“ / „Wiederherstellung testen“, oder per Skript `scripts/server-backup.sh`.

3-2-1-Regel erfüllt: Originaldaten + lokale Sicherung auf dem Server + verschlüsselte Kopie bei einem zweiten Anbieter.
Zusätzlich empfohlen: monatlich eine Kopie des Ordners `docker/backups` auf eine externe Festplatte im Büro.

## 5. Überwachung

- **System & Sicherung → Status**: Datenbank, Sicherung, externe Kopie, Wiederherstellungstest, Hintergrundaufgaben, Fehler, Speicherplatz, HTTPS.
  Betreiber sehen Hinweise auch auf der Übersichtsseite.
- **Alarme** gehen an alle Betreiber, in der App und als Push aufs Handy. Auf Wunsch zusätzlich per E-Mail an eine
  Adresse; der Versand läuft über das Standard-Postfach der Firma.
- **Externe Überwachung** (fällt auch auf, wenn der Server komplett ausfällt): unter *Überwachung* die
  **Statusadresse** kopieren und in Uptime Kuma, Better Stack, UptimeRobot o. ä. als HTTP-Prüfung eintragen.
  `200` = in Ordnung, `503` = kritisch. Optional ein **Lebenszeichen** (z. B. healthchecks.io), das nach jeder
  erfolgreichen Sicherung aufgerufen wird.
- **Fehlerprotokoll:** Serverfehler und fehlgeschlagene Hintergrundaufgaben werden gesammelt. Gleiche Fehler werden
  zusammengefasst, beim ersten Auftreten kommt ein Alarm.

Wer „Betreiber“ ist, legt *System → Betreiber* fest. Der erste Administrator ist es automatisch.

## 6. Handy & Tablet

- Nexus im Browser öffnen und als App installieren: auf **Android** über das Menü „App installieren“, auf dem
  **iPhone/iPad** in Safari über „Teilen“ → „Zum Home-Bildschirm“.
- *Mein Konto → Dieses Gerät*: **Push-Benachrichtigungen** einschalten (Aufgaben, Erwähnungen, Alarme).
  Auf dem iPhone geht das ab iOS 16.4 und nur in der installierten App.
- In jeder Akte unter *Dokumente → Scannen*: Seiten mit der Kamera fotografieren. Sie werden zu einem PDF
  zusammengefasst, auf Wunsch kontrastreich in Schwarzweiß, und automatisch durchsuchbar gemacht.

## 7. Updates

```bash
cd /opt/nexus
scripts/server-backup.sh        # vorher sichern
git pull
cd docker && docker compose up -d --build
```

Datenbank-Änderungen laufen beim Start automatisch. Laufende Sicherungen werden beim Herunterfahren abgewartet.

## 8. Notfall: Server defekt oder gelöscht

1. Neuen Server anlegen, DNS auf die neue IP umstellen, `server-setup.sh` ausführen (Abschnitt 2).
2. Auf der Einrichtungsseite „Aus Sicherung wiederherstellen“ mit S3-Zugang und Sicherungspasswort (Abschnitt 3).
3. Prüfen: *System → Status* und *Änderungsprotokoll → Integrität prüfen*.

Dafür müssen getrennt vom Server aufbewahrt sein: **S3-Zugangsdaten** und **Sicherungspasswort**, z. B. versiegelt
im Tresor und im Passwort-Manager. Ohne das Sicherungspasswort kann niemand die externe Sicherung lesen, auch Sie nicht.

## 9. Wichtige Hinweise

- Die Datenbank hat keinen öffentlichen Port. Der Datenbank-Benutzer im Docker-Setup ist Superuser, damit die
  Sicherung alle Firmen erfasst; die Anwendung selbst arbeitet für Firmendaten mit der eingeschränkten Rolle
  `nexus_app` und Row-Level-Security.
- **Ordner-Ziele im Docker-Betrieb** liegen im Container: Für ein NAS oder eine Hetzner Storage Box diese auf dem
  Server einbinden (z. B. `/mnt/storagebox`) und in `docker/compose.yml` beim Dienst `app` als Volume ergänzen.
- Logs: `docker compose logs app` / `docker compose logs caddy` (je Dienst auf 5 × 10 MB begrenzt).
- Die Oberfläche wird mit Content-Security-Policy, HSTS und `noindex` ausgeliefert (keine Suchmaschinen).
- **Kundenportal:** Kunden melden sich unter `https://<Ihre Domain>/portal` an. Links in Einladungen und E-Mails
  verwenden `APP_URL` – auf dem Server also die öffentliche `https://`-Adresse eintragen.
- **API-Dokumentation** (OpenAPI unter `/api/docs`) ist in Produktion aus; bei Bedarf in `docker/.env` `API_DOCS=1`
  setzen. Webhooks an Dienste im eigenen Netz (z. B. n8n auf demselben Server) erst nach `WEBHOOK_ALLOW_PRIVATE=1`.
