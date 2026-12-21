# Product Requirements Document (PRD): Local Magento 2.4.8 Installation

**Project:** Local Magento 2.4.8 Setup & Virtual Host Configuration  
**Workspace:** `/home/tahir/magento248`  
**Status:** Completed  
**Last Updated:** 2026-12-21  
**Target Local Domain:** `https://magento248.local`  
**Documentation Directory:** `/home/tahir/magento248/docs/` (`PRD.md`, `works.txt`, `credentials.md`)

---

## 1. Project Overview
This project covers the step-by-step local installation and configuration of **Magento Open Source 2.4.8** on a Linux development machine, including setting up a dedicated local **Virtual Host**, database, search engine, and PHP environment.

## 2. Process & Governance Requirements
1. **Step-by-Step Execution:** Work is divided into discrete, single-step tasks. No step is executed without explicit user approval.
2. **Full Command Visibility:** Every terminal command is presented and explained before execution. No hidden or unapproved background terminal operations are run.
3. **Complete Audit Trail (`docs/works.txt`):** Every task, command, purpose, file change, configuration edit, and error/fix is logged in `docs/works.txt` in `/home/tahir/magento248/docs/`.
4. **Credentials Tracking (`docs/credentials.md`):** Local service, database, and admin credentials are documented in `/home/tahir/magento248/docs/credentials.md`.
5. **Living PRD:** This PRD is updated whenever requirements, domains, versions, or configurations change during the project.

---

## 3. Target System Requirements & Current Audit (Magento 2.4.8)
- **Operating System:** Ubuntu Linux (26.04)
- **Web Server:** Apache2 (active) — Virtual Host `magento248.local` -> `/home/tahir/magento248`
- **PHP:** PHP 8.3.38 (installed) — extensions to be verified in Step 2:
  `bcmath`, `ctype`, `curl`, `dom`, `fileinfo`, `gd`, `intl`, `mbstring`, `openssl`, `pdo_mysql`, `simplexml`, `soap`, `sockets`, `sodium`, `xsl`, `zip`
- **Database:** MySQL 8.4.13 (installed & active)
- **Search Engine:** OpenSearch 2.19.9 (installed, configured on `127.0.0.1:9200`, and active)
- **Package Manager:** Composer 2.11.4 (installed at `/usr/local/bin/composer`)
- **Repository Access:** Adobe Commerce / Magento Marketplace authentication keys (`public_key` & `private_key`) for `repo.magento.com`
- **Optional (Recommended):** Redis / Valkey for cache & session storage

---

## 4. Planned Installation Steps

### Step 1: Environment Audit
- Check existing directory contents in `/home/tahir/magento248`.
- Check installed versions of Apache/Nginx, PHP (CLI & FPM/module), MySQL/MariaDB, Composer, and OpenSearch/Elasticsearch.
- **Outcome:** Clear inventory of what is already installed vs. what needs installation or configuration.

### Step 2: Prerequisites Setup (If Needed)
- Install or enable any missing PHP extensions, PHP version, Composer, or OpenSearch/Elasticsearch service.
- Configure `php.ini` settings (`memory_limit`, `max_execution_time`, etc.).

### Step 3: Local Virtual Host & Hosts Configuration
- Create a virtual host configuration (e.g., `magento248.local` or user-specified domain) pointing to `/home/tahir/magento248`.
- Map the local domain in `/etc/hosts` to `127.0.0.1`.
- Enable the site and reload the web server.
- *(Optional)* Configure local HTTPS/SSL if requested.

### Step 4: Database & User Setup
- Create a dedicated MySQL/MariaDB database (e.g., `magento248`) and a dedicated database user with full privileges on that database.

### Step 5: Download Magento 2.4.8 via Composer
- Run `composer create-project --repository-url=https://repo.magento.com/ magento/project-community-edition=2.4.8 .` in `/home/tahir/magento248`.
- Supply `repo.magento.com` authentication keys when prompted (or via `auth.json`).

### Step 6: File Permissions & Magento Installation
- Set proper directory/file ownership and permissions for `var`, `generated`, `pub/static`, `pub/media`, `app/etc`.
- Run `bin/magento setup:install` with the configured domain, database, search engine, and admin credentials.

### Step 7: Post-Install Configuration & Verification
- Set Magento to `developer` mode.
- Configure cron jobs (`bin/magento cron:install`) or local dev settings (e.g., disabling 2FA for local development if desired).
- Verify storefront and admin panel load cleanly in the browser via the Virtual Host URL.

---

## 5. Expected Outcomes
1. A working local Virtual Host (e.g., `http://magento248.local`) serving `/home/tahir/magento248`.
2. A clean, functional Magento 2.4.8 installation with working storefront, admin panel, database, and search engine.
3. Complete, up-to-date `PRD.md` and `works.txt` documenting the entire setup.

---

## 6. PRD Change Log
| Date | Change | Reason |
|---|---|---|
| 2026-12-21 | Initial PRD created | Project kickoff before installation begins |
| 2026-12-21 | Added `magento248.local` domain and Step 1 audit results | Confirmed Ubuntu 26.04, PHP 8.3.38, Apache2 active, MySQL 8.4.13 active; Composer missing & Search Engine inactive |
| 2026-12-21 | Changed Virtual Host `DocumentRoot` to `/home/tahir/magento248` | User requested root directory `/home/tahir/magento248` instead of `/home/tahir/magento248/pub` |
| 2026-12-21 | Moved `PRD.md` and `works.txt` to `docs/` and added `docs/credentials.md` | User requested a `docs/` directory for PRD, work log, and credentials |
| 2026-12-21 | Installed Composer 2.11.4 and OpenSearch 2.19.9 | Prerequisites for Magento 2.4.8 |
| 2026-12-21 | Configured & started OpenSearch 2.19.9 on `127.0.0.1:9200` | Single-node local dev config with 512 MB heap |
| 2026-12-21 | Created MySQL database `magento248` and user `magento248@localhost` | Database setup for Magento 2.4.8 |
| 2026-12-21 | Downloaded Magento 2.4.8 (620 packages) into `/home/tahir/magento248` | Disabled Composer `policy.advisories.block` for `web-token/jwt-framework ^3.4` |
| 2026-12-21 | Enabled MySQL `log_bin_trust_function_creators = 1` & completed `setup:install` | Resolved MySQL 8.4 trigger error (1419) and installed Magento 2.4.8 |
| 2026-12-21 | Enabled developer mode, disabled 2FA, added Apache2 systemd `ReadWritePaths` override | Fixed `ProtectHome=read-only` write block; verified HTTP 200 on storefront & admin |
| 2026-12-21 | Enabled local HTTPS via `mkcert` and updated Magento base URLs to `https://magento248.local/` | User requested local HTTPS for Magento store & admin |
| 2026-12-21 | Deployed & imported Magento 2.4.8 Luma sample data (20 packages) and reindexed | User requested sample data for the local store |
| 2026-12-21 | Added installation of Hyvä, Breeze, and ScandiPWA themes to scope | User requested all three alternative themes installed step by step |
| 2026-12-21 | Installed Breeze (`3.2.4`), Hyvä (`1.5.7`), and ScandiPWA (`6.4.0` at `/home/tahir/scandipwa-magento248/magento248-pwa`) | All three alternative themes installed and verified |
| 2026-12-22 | Created dedicated CMS homepage `homepage_breeze` (ID 7) and set as active homepage | User requested a separate Breeze homepage with hero, ad banners, and product widgets without modifying `home` |
| 2026-12-22 | Removed abandoned ScandiPWA backend modules; installed & started Adobe PWA Studio (Venia) at `/home/tahir/pwa-studio-magento248/venia-store` (`http://localhost:10000/`) | ScandiPWA PHP modules were incompatible with Magento 2.4.8; switched to official Adobe PWA Studio |
| 2026-12-22 | Initialized Git repository `tahir4444/magento248-store` (Public) with `.gitignore` and `.github/workflows/ci-cd.yml` | User requested GitHub + GitHub Actions CI/CD setup including `docs/` |
| 2026-12-22 | Fixed CI/CD `static-content:deploy` (`app:config:dump scopes themes`); completed AWS PRD Step 1 audit & Step 2 prerequisites (4 GB swap, PHP extensions, Composer, Redis, OpenSearch 2.19.9 arm64) | GitHub Actions build passed (`✓` in 6m 10s); AWS PRD `13.233.161.213` ready for Magento deployment |
| 2026-12-22 | Configured AWS PRD (`shop.tahirmohd.com`): imported DB, created `shared/app/etc/env.php`, staged Nginx server block, enabled GitHub Actions SSH/SCP auto-deploy | Triggered first zero-downtime CI/CD deployment to `13.233.161.213` |
| 2026-12-22 | First CI/CD deploy (`50903372252`) succeeded & enabled Let's Encrypt HTTPS via Certbot | `https://shop.tahirmohd.com/` and `/admin` live (`HTTP/2 200`) |
| 2026-12-22 | Upgraded CI/CD pipeline: Composer cache, post-deploy health check with auto-rollback, and 5 retained releases | Faster builds and automatic rollback safety |
| 2026-12-22 | Optimized CI/CD timing: single-job build+deploy, `vendor/` cache, `-j 4` static content deploy, excluded `pub/media/*` from deploy tarball | Cut CI/CD time from ~12m toward ~2–4m (`pub/media/` still tracked in Git) |
