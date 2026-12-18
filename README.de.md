# MailRetain

[English](https://github.com/MailRetain/docs/blob/main/README.md) · [Türkçe](https://github.com/MailRetain/docs/blob/main/README.tr.md) · **Deutsch** · [العربية](https://github.com/MailRetain/docs/blob/main/README.ar.md)

**100 % Self-Hosted**, verschlüsselte, blitzschnell durchsuchbare und kryptografisch prüfbare E-Mail-Archivierung für Unternehmen.

[Website](https://mailretain.com) · [Lizenzportal](https://license.mailretain.com)

---

## Hauptfunktionen

- **Schreibgeschützte Mail-Quellen:** Microsoft 365 (Exchange-Online-Delta-Sync über Microsoft Graph), Google Workspace (Gmail API über Domain-Wide Delegation), IMAP (verifiziertes TLS), Echtzeit-**SMTP-Journal** sowie Import bestehender **EML / MBOX**-Archive.
- **Schnelle Suche & Deduplizierung:** Volltextsuche mit OpenSearch, direkte TXT/CSV-Anhangsindizierung, optionaler isolierter **Apache Tika**-Dienst für die Suche in PDF- und DOCX-Anhängen, automatische `SHA-256`-Inhaltsdeduplizierung sowie durch CSP + Sandbox isolierte HTML-Vorschau.
- **Mehrstufige Verschlüsselung:** Jede E-Mail samt Anhang wird komprimiert und mit einem eigenen zufälligen 256-Bit-DEK (`sio` / DARE v2) verschlüsselt; jeder DEK wird per `AES-256-GCM` mit Ihrem 256-Bit-`ARCHIVE_KEK` umhüllt. Datenbank-Geheimnisse sind über zweckgebundene `HKDF-SHA256`-Schlüssel mit Zeilenkontext (AAD) versiegelt.
- **Multi-Ziel-Cron-Backups (verschlüsselt):** Die Primärdaten bleiben schnell auf der lokalen Festplatte, während verschlüsselte, integritätsgeprüfte Backups nach unabhängigen Cron-Plänen auf **lokale Datenträger**, **S3 (WORM-kompatibel)**, **SMB/NAS** und **FTP/FTPS** gesichert werden.
- **Compliance & Nachweis:** Aufbewahrungsrichtlinien, Aufbewahrungssperren (Legal Hold), strikte Rollentrennung, Passwort- + TOTP-2FA-Schutz für destruktive Aktionen, unveränderliches Audit-Protokoll sowie **Ed25519**-signierte Beweispakete (`manifest.json`, `signature.ed25519`, `message.eml`).
- **Mehrsprachige Oberfläche:** Deutsch, Englisch, Türkisch und Arabisch im hellen und dunklen Design.

---

## Systemanforderungen

- **Betriebssystem:** Linux-Server (`x86_64` oder `arm64`)
- **Software:** Docker Engine, Docker Compose v2 (`docker compose`), Bash, `curl`, `openssl`
- **Hardware:** Mindestens 2 vCPU, empfohlen **4 GB+ RAM** (zusätzlich 1 GB RAM bei aktiviertem Apache Tika) sowie mindestens **5 GiB** freier Speicherplatz für Docker-Daten

---

## Installation

MailRetain wird als vorgefertigtes Container-Paket (`ghcr.io/mailretain/mailretain`) über das offizielle Installationsskript bereitgestellt.

### 1. Ein-Befehl-Installation

Das Skript lädt alle benötigten Deployment-Dateien herunter, prüft sie gegen `SHA256SUMS`, zieht die offiziellen Docker-Images und startet alle Dienste:

```sh
curl -fsSL https://mailreta.in/install.sh | bash
```

- Die Installation erfolgt für `root` unter `/opt/mailretain`, für normale Benutzer unter `~/mailretain`. Ein eigenes Zielverzeichnis kann über `MAILRETAIN_DIR=/srv/mailretain` festgelegt werden.
- Um eine bestimmte Version festzupinnen, setzen Sie `ARCHIVE_VERSION=v1.0.6` in der Datei `.env` im Installationsverzeichnis.
- Das Skript prüft freien Speicherplatz, Linux `vm.max_map_count`, TLS-Verbindung sowie die Systemzeit (max. 120 Sekunden Abweichung). Beim ersten Start erzeugt es zufällige Werte für `POSTGRES_PASSWORD`, `ARCHIVE_KEK`, `INSTALLATION_SEED` und `EVIDENCE_SEED` in `.env`. Alle Variablen sind in `.env.example` dokumentiert.

> **WICHTIG — `ARCHIVE_KEK` außerhalb des Servers sichern:**
> Der 256-Bit-Schlüssel `ARCHIVE_KEK` in `.env` verschlüsselt alle Archivobjekte, Datenbank-Geheimnisse und Backup-Sets. Er ist **niemals Bestandteil der Backups** — ohne diesen Schlüssel lassen sich Backups nicht entschlüsseln. Bewahren Sie eine Kopie im Passwort-Manager oder Offline-Tresor auf.

### 2. Erster Administrator & Web-Oberfläche

Öffnen Sie nach Abschluss der Installation die im Terminal angezeigte HTTPS-Adresse (`https://<server-ip>:8443` bzw. lokal `https://localhost:8443`), geben Sie den einmaligen Setup-Code (1 Stunde gültig) ein, erstellen Sie das erste Administratorkonto und aktivieren Sie TOTP-2FA.

Falls ein neuer Setup-Code benötigt wird, führen Sie im Installationsverzeichnis folgenden Befehl aus (macht frühere Codes ungültig; nach Abschluss der Einrichtung deaktiviert):

```sh
docker compose exec archive /archive bootstrap-code
```

### 3. Netzwerk, HTTPS & Reverse Proxy

- Standardmäßig lauscht unverschlüsseltes HTTP (`8080`) nur auf `127.0.0.1`, während HTTPS (`8443`) auf allen Schnittstellen (`ARCHIVE_BIND=0.0.0.0`) mit einem lokal erzeugten TLS-Zertifikat erreichbar ist.
- Da Sitzungs-Cookies `Secure` sind, funktionieren Archiv-Ansicht und Admin-Panel ausschließlich über HTTPS.
- Für eine eigene Domain oder IP setzen Sie `PUBLIC_HOST=archiv.beispiel.de` (oder `PUBLIC_URL` + `TLS_HOSTS`) in `.env`.
- Hinter Nginx, Caddy, Traefik oder Cloudflare Tunnel setzen Sie `ARCHIVE_BIND=127.0.0.1` in `.env` und führen `docker compose up -d` aus, um den direkten Zugriff auf Port `8443` zu schließen.
- Die OpenSearch-Authentifizierung ist nur für das interne Compose-Netzwerk deaktiviert; verbinden Sie keine nicht vertrauenswürdigen Dienste mit demselben Compose-Netzwerk.

---

## Optionale Service-Profile

Die Standardinstallation startet schlank mit `archive`, `postgres` und `opensearch`. Zusätzliche Funktionen lassen sich im Installationsverzeichnis (`/opt/mailretain` oder `~/mailretain`) per Compose-Overlay aktivieren:

### PDF- & DOCX-Anhangssuche — Isoliertes Apache Tika (`tika.yaml`)

TXT- und CSV-Anhänge werden standardmäßig direkt indiziert. Für die Volltextsuche in **PDF- und DOCX**-Anhängen aktivieren Sie das isolierte Apache-Tika-Profil:

```sh
docker compose -f compose.yaml -f tika.yaml up -d
```

- Tika läuft in einem eigenen JVM-Container (`1 GB RAM / 1 vCPU`) in einem rein internen `parsing`-Netzwerk mit schreibgeschütztem Dateisystem und `cap_drop: ALL`, sodass nicht vertrauenswürdige Dokumente strikt isoliert bleiben.
- Standardmäßig deaktiviert, um Ressourcen und Angriffsfläche gering zu halten. Nach späterer Aktivierung kann der Suchindex im Admin-Panel neu aufgebaut werden, um bestehende PDF/DOCX-Anhänge nachträglich zu erfassen.

### Echtzeit-SMTP-Journal (`journal.yaml`)

Veröffentlicht den SMTP-Journal-Listener zur sofortigen Archivierung eingehender/ausgehender Nachrichten, noch bevor Benutzer sie löschen können (`JOURNAL_BIND` und `JOURNAL_PORT` über `.env` anpassbar):

```sh
docker compose -f compose.yaml -f journal.yaml up -d
```

### Eigenes TLS-Zertifikat (`tls.yaml`)

Um statt des selbstsignierten Zertifikats Ihr Unternehmenszertifikat zu verwenden, legen Sie `cert.pem` (vollständige Kette) und `key.pem` lesbar für `uid 10001` in einem Verzeichnis ab und setzen `TLS_DIR`:

```sh
TLS_DIR=/etc/mailretain/tls docker compose -f compose.yaml -f tls.yaml up -d
```

### Ein-Klick-Updates über das Admin-Panel (`updater.yaml`)

Aktiviert den optionalen Updater-Sidecar für kryptografisch signierte Updates direkt aus der Verwaltungsoberfläche:

```sh
docker compose -f compose.yaml -f updater.yaml up -d
```

> Mehrere Profile lassen sich mit weiteren `-f`-Parametern kombinieren (z. B. `docker compose -f compose.yaml -f tika.yaml -f journal.yaml up -d`).

---

## Lizenzierung & Aktivierung

MailRetain startet sofort **ohne Lizenzeinrichtung**. Die Lizenzprüfung ist vollständig von der Archivverschlüsselung getrennt und hat niemals Zugriff auf Ihre E-Mail-Daten.

### Kostenlose Edition (dauerhaft)

Jede Neuinstallation beginnt in der kostenlosen Edition:

- Dauerhaft kostenlos für bis zu **3 aktive E-Mail-Konten** und **2 Portalbenutzer**.
- **Null ausgehende Netzwerkverbindungen** (sofort einsatzbereit in isolierten Air-Gapped-Netzen).
- Enthält Microsoft 365, Google Workspace, IMAP, EML/MBOX-Import, OpenSearch + Tika-Suche, Multi-Ziel-Cron-Backups, Aufbewahrungsregeln, Legal Hold, signierte Beweispakete und 2FA.

### Business- & Enterprise-Lizenz

Bei höherem Bedarf richtet sich die Lizenz exakt nach Ihren **aktiven E-Mail-Konten** und **Portalbenutzern** (optional mit unbegrenzten Portalbenutzern) und schaltet das Echtzeit-**SMTP-Journal** frei. Es gibt keine künstlich beschnittenen Funktionsstufen.

### Aktivierungsoptionen

1. **Online-Aktivierung (empfohlen):**
   - Direkt über den Bereich **Lizenz** im Admin-Panel oder durch Setzen von `LICENSE_ID` in `.env`.
   - Nach außen werden ausschließlich Lizenz-ID, öffentlicher Installationsschlüssel und signierte Lease-Metadaten mit `license.mailretain.com` ausgetauscht — keine E-Mails, Anhänge oder Benutzerdaten verlassen Ihren Server.
2. **100 % Offline-Aktivierung (Air-Gapped):**
   - Für vollständig vom Internet getrennte Netze kann eine Ed25519-signierte Offline-Lizenzdatei über das Admin-Panel oder per CLI im Installationsverzeichnis geladen werden:
     ```sh
     # Öffentlichen Installationsschlüssel exportieren
     docker compose exec archive /archive license public

     # Signierte Offline-Lizenzdatei prüfen und installieren
     docker compose exec -T archive /archive license verify < license.json
     docker compose exec -T archive /archive license install < license.json

     # Aktuellen Lizenzstatus abfragen
     docker compose exec archive /archive license status
     ```

### Was passiert nach Ablauf einer Lizenz?

- Lediglich die **Aufnahme neuer Nachrichten** pausiert.
- Berechtigte Benutzer behalten dauerhaft Zugriff auf **Lesen, Volltextsuche, Original-EML-Download, signierte Beweispakete, Neuindizierung und Backups**.
- Für Angebote, Kontingentanpassungen oder Support besuchen Sie [mailretain.com](https://mailretain.com), [license.mailretain.com](https://license.mailretain.com) oder schreiben Sie an `info@mailretain.com`.

---

## Anmeldung, Unternehmens-SSO (OIDC) & Wiederherstellung

- **Unternehmens-SSO (OIDC):** Tragen Sie `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` und `OIDC_REDIRECT_URL` in `.env` ein (kompatibel u. a. mit Microsoft Entra ID, Google Workspace, Keycloak und Okta) und starten Sie `docker compose up -d`. Administratorrollen erfordern einen MFA-Nachweis des Identitätsanbieters (`OIDC_MFA_ACR` strikt an einen MFA-erzwingenden Kontext binden). Neue OIDC-Konten erhalten standardmäßig keinen Postfachzugriff.
- **Lokaler Wiederherstellungscode:** Falls der Identitätsanbieter nicht erreichbar ist, melden Sie sich als erster Administrator über folgenden Befehl im Installationsverzeichnis an:
  ```sh
  docker compose exec archive /archive recovery-code
  ```
  Geben Sie Benutzername, Passwort und den Einmalcode (15 Minuten gültig) im Browser ein. Browser-Sitzungen laufen 8 Stunden. HTTP Basic wird nicht unterstützt.

---

## Updates, Stoppen & Rollback

Führen Sie alle folgenden Befehle im Installationsverzeichnis (`/opt/mailretain` oder `~/mailretain`) aus.

### Signiertes Online-Update

`upgrade.sh` prüft die Ed25519-Signatur sowie das vertrauenswürdige Image-Repository, kontrolliert die Datenbankschema-Kompatibilität, erstellt vorab automatisch ein Backup und führt bei Fehlschlag automatisch ein Rollback durch:

```sh
./upgrade.sh --online
```

### Signiertes Offline-Update

Übertragen Sie das signierte Paket `mailretain-<version>-offline.tar.gz` auf den Offline-Server, entpacken Sie es in ein leeres Verzeichnis und starten Sie das Update:

```sh
./upgrade.sh /voller/pfad/zum/paket "$PWD/release-public.pem"
```

### Stoppen & Manuelles Rollback

- `docker compose down` beendet Container und Netzwerk, behält jedoch alle persistenten Volumes (`archive`, `backup`, `database`, `search`) sowie `.env` bei. Verwenden Sie im Produktivbetrieb niemals `-v`.
- Zum Neustart mit demselben Image: `docker compose up -d --no-build`.
- Aktuelles Image vor einem Upgrade sichern und (bei kompatiblem Schema) zurückkehren:
  ```sh
  docker tag "$(docker compose images -q archive)" mailretain:previous
  # Rollback:
  docker tag mailretain:previous "$(docker compose config --images archive)"
  docker compose up -d --no-build --force-recreate archive
  ```
