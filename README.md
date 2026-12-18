# MailRetain

**English** · [Türkçe](https://github.com/MailRetain/docs/blob/main/README.tr.md) · [Deutsch](https://github.com/MailRetain/docs/blob/main/README.de.md) · [العربية](https://github.com/MailRetain/docs/blob/main/README.ar.md)

**100% self-hosted**, encrypted, fast-searchable, and cryptographically verifiable email archiving for organizations.

[Website](https://mailretain.com) · [License Portal](https://license.mailretain.com)

---

## Key Features

- **Read-Only Mail Sources:** Microsoft 365 (Exchange Online delta sync via Microsoft Graph), Google Workspace (Gmail API via Domain-Wide Delegation), IMAP (verified TLS), real-time **SMTP Journal**, and historical **EML / MBOX** import.
- **Fast Search & Deduplication:** Full-text search powered by OpenSearch, direct TXT/CSV attachment indexing, optional isolated **Apache Tika** service for PDF/DOCX attachment search, automatic `SHA-256` content deduplication, and CSP + sandbox isolated HTML previews.
- **Multi-Layer Encryption:** Every email and attachment is compressed and encrypted with a unique random 256-bit DEK (`sio` / DARE v2), wrapped using `AES-256-GCM` with your 256-bit `ARCHIVE_KEK`. Database secrets are sealed with purpose-derived `HKDF-SHA256` keys bound to row context (AAD).
- **Multi-Target Encrypted Cron Backups:** Primary storage stays fast on local disk while encrypted, integrity-verified backups run on independent Cron schedules to **Local Disk**, **S3 (WORM compatible)**, **SMB/NAS**, and **FTP/FTPS**.
- **Compliance & Proof:** Retention policies, Legal Hold, strict role separation, password + TOTP 2FA protection for destructive actions, immutable audit trail, and **Ed25519**-signed evidence bundles (`manifest.json`, `signature.ed25519`, `message.eml`).
- **Multilingual UI:** English, Turkish, German, and Arabic interfaces with light and dark themes.

---

## Requirements

- **Operating System:** Linux server (`x86_64` or `arm64`)
- **Software:** Docker Engine, Docker Compose v2 (`docker compose`), Bash, `curl`, `openssl`
- **Hardware:** Minimum 2 vCPU, recommended **4 GB+ RAM** (add 1 GB RAM if enabling Apache Tika), and at least **5 GiB** free disk space for Docker data

---

## Installation

MailRetain is distributed as a pre-built container package (`ghcr.io/mailretain/mailretain`) installed via the official installer script.

### 1. One-Command Install

The installer downloads all required deployment files, verifies them against `SHA256SUMS`, pulls the official Docker images, and starts all services:

```sh
curl -fsSL https://mailreta.in/install.sh | bash
```

- Installs to `/opt/mailretain` when run as `root`, or `~/mailretain` for regular users. Set `MAILRETAIN_DIR=/srv/mailretain` to use a custom directory.
- To pin a specific version, set `ARCHIVE_VERSION=v1.0.6` in `.env` inside the installation directory.
- The installer verifies disk space, Linux `vm.max_map_count`, TLS connectivity, and clock skew (within 120 seconds). On first run, it generates random `POSTGRES_PASSWORD`, `ARCHIVE_KEK`, `INSTALLATION_SEED`, and `EVIDENCE_SEED` keys in `.env`. All environment variables are documented in `.env.example` inside the installation directory.

> **CRITICAL — Store `ARCHIVE_KEK` Outside the Server:**
> The 256-bit `ARCHIVE_KEK` in `.env` encrypts all archived objects, database secrets, and backup sets. It is **never included** inside backups — backups cannot be decrypted without it. Store a copy in your password manager or offline vault.

### 2. First Administrator & Web UI

Once installation finishes, open the HTTPS URL printed in your terminal (`https://<server-ip>:8443` or `https://localhost:8443` locally), enter the one-time setup code (valid for 1 hour) to create the first administrator account, and enable TOTP two-factor authentication.

If you need a fresh setup code, run the following in your installation directory (invalidates any previous code; disabled once the first administrator is registered):

```sh
docker compose exec archive /archive bootstrap-code
```

### 3. Networking, HTTPS & Reverse Proxy

- By default, plain HTTP (`8080`) listens only on `127.0.0.1`, while HTTPS (`8443`) listens on all interfaces (`ARCHIVE_BIND=0.0.0.0`) with a locally generated TLS certificate.
- Session cookies are `Secure`, so both the archive reader and admin console work over HTTPS only.
- To configure a custom domain or IP, set `PUBLIC_HOST=archive.example.com` (or `PUBLIC_URL` + `TLS_HOSTS`) in `.env`.
- When running behind Nginx, Caddy, Traefik, or Cloudflare Tunnel, set `ARCHIVE_BIND=127.0.0.1` in `.env` and run `docker compose up -d` to close direct external access to port `8443`.
- OpenSearch authentication is disabled for the internal Compose network only; do not attach untrusted services to the same Compose network.

---

## Optional Service Profiles

The default installation starts lightweight with `archive`, `postgres`, and `opensearch`. You can enable additional capabilities from your installation directory (`/opt/mailretain` or `~/mailretain`) using the included Compose overlay files:

### PDF & DOCX Attachment Search — Isolated Apache Tika (`tika.yaml`)

TXT and CSV attachments are indexed directly by default. To enable full-text search inside **PDF and DOCX** attachments, enable the isolated Apache Tika profile:

```sh
docker compose -f compose.yaml -f tika.yaml up -d
```

- Tika runs in a dedicated JVM container (`1 GB RAM / 1 vCPU`) isolated on an internal-only `parsing` network with a read-only filesystem and `cap_drop: ALL` so untrusted documents never touch the main container or outbound network.
- It is disabled by default to keep resource usage low and the attack surface minimal. If enabled later, trigger a search index rebuild from the admin console to index existing PDF/DOCX attachments.

### Real-Time SMTP Journal (`journal.yaml`)

Publish the SMTP Journal listener to archive messages in real time before users can delete them (`JOURNAL_BIND` and `JOURNAL_PORT` can be customized in `.env`):

```sh
docker compose -f compose.yaml -f journal.yaml up -d
```

### Custom TLS Certificate (`tls.yaml`)

To use your organization's TLS certificate instead of the self-signed one, place `cert.pem` (full chain) and `key.pem` in a directory readable by `uid 10001` and set `TLS_DIR`:

```sh
TLS_DIR=/etc/mailretain/tls docker compose -f compose.yaml -f tls.yaml up -d
```

### One-Click Admin Panel Updates (`updater.yaml`)

Enable the optional updater sidecar to apply cryptographically signed updates directly from the Admin Console:

```sh
docker compose -f compose.yaml -f updater.yaml up -d
```

> Multiple overlays can be combined with repeated `-f` flags (for example: `docker compose -f compose.yaml -f tika.yaml -f journal.yaml up -d`).

---

## Licensing & Activation

MailRetain works immediately **without any license setup**. Licensing is completely separate from archive encryption and never accesses your email data.

### Free Edition (Forever)

Every fresh installation starts in Free Edition:

- Free forever for up to **3 active mail accounts** and **2 portal users**.
- Makes **zero outbound network requests** (works out of the box in air-gapped networks).
- Includes Microsoft 365, Google Workspace, IMAP, EML/MBOX import, OpenSearch + Tika search, multi-target Cron backups, retention policies, Legal Hold, signed evidence bundles, and 2FA.

### Business & Enterprise License

When you need more capacity, paid licenses are sized strictly by your **active mail accounts** and **portal users** (with an optional unlimited-user option) and unlock real-time **SMTP Journal**. There are no artificial feature tiers.

### Activation Options

1. **Online Activation (Recommended):**
   - Activate directly from the **License** screen in the Admin Console or by setting `LICENSE_ID` in `.env`.
   - Outbound communication exchanges only the License ID, installation public key, and signed lease metadata with `license.mailretain.com` — no emails, attachments, or user data ever leave your server.
2. **100% Offline (Air-Gapped) Activation:**
   - For isolated networks without internet access, load an Ed25519-signed offline license file via the Admin Console or from your installation directory via CLI:
     ```sh
     # Export installation public key (for generating an offline license)
     docker compose exec archive /archive license public

     # Verify and install the signed offline license file
     docker compose exec -T archive /archive license verify < license.json
     docker compose exec -T archive /archive license install < license.json

     # Check current license status
     docker compose exec archive /archive license status
     ```

### What Happens When a License Expires?

- Only **new email ingestion** pauses.
- Authorized users retain permanent access to **read, full-text search, original EML download, signed evidence export, reindexing, and backups**.
- For quotes, seat adjustments, or support, visit [mailretain.com](https://mailretain.com), [license.mailretain.com](https://license.mailretain.com), or email `info@mailretain.com`.

---

## Sign-In, Corporate SSO (OIDC) & Recovery

- **Corporate SSO (OIDC):** Configure `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, and `OIDC_REDIRECT_URL` in `.env` (compatible with providers such as Microsoft Entra ID, Google Workspace, Keycloak, and Okta) and run `docker compose up -d`. Administrator roles require MFA proof from the identity provider (bind `OIDC_MFA_ACR` strictly to an MFA-enforced context). Newly signed-in OIDC accounts receive no mailbox access by default.
- **Local Recovery Code:** To sign in as the first administrator even if your identity provider is unavailable, run the following in your installation directory:
  ```sh
  docker compose exec archive /archive recovery-code
  ```
  Enter your administrator username, password, and the one-time code in the browser (valid for 15 minutes). Browser sessions last 8 hours. HTTP Basic authentication is not supported.

---

## Upgrading, Stopping & Rollback

Run all commands below from your installation directory (`/opt/mailretain` or `~/mailretain`).

### Signed Online Upgrade

`upgrade.sh` verifies the Ed25519 signature and trusted image repository of the release metadata, checks database schema compatibility, creates an automatic pre-upgrade backup, and automatically rolls back if the new version fails to become healthy:

```sh
./upgrade.sh --online
```

### Signed Offline Upgrade

Transfer the signed `mailretain-<version>-offline.tar.gz` bundle to your air-gapped server, extract it into an empty directory, and run:

```sh
./upgrade.sh /full/path/to/bundle-dir "$PWD/release-public.pem"
```

### Stopping & Manual Rollback

- `docker compose down` stops and removes containers and networks while preserving persistent volumes (`archive`, `backup`, `database`, `search`) and `.env`. Never use `-v` on production data.
- To start back up with the same image, run `docker compose up -d --no-build`.
- To tag the current image before an upgrade and roll back (when schema-compatible):
  ```sh
  docker tag "$(docker compose images -q archive)" mailretain:previous
  # Roll back:
  docker tag mailretain:previous "$(docker compose config --images archive)"
  docker compose up -d --no-build --force-recreate archive
  ```
