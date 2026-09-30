# DS-Panel

A free, open-source, self-hosted Linux server control panel (aaPanel/cPanel-style) — no license fees, no locked features, no per-site limits. Built and released by DearSoft.

## What's in the box

**Core**
- One-command installer (`install.sh`) for a fresh Ubuntu/Debian box.
- Secure login: bcrypt hashing, CSRF protection, brute-force lockout, random per-install security-entrance URL, self-signed TLS.
- Multi-user accounts with four roles: `super_admin`, `admin` (optionally site-restricted), `viewer`, `custom`.
- Dashboard + Monitor: live load/memory/disk, uptime, per-service status.

**Website / Sites**
- **PHP** sites — versions 7.2 / 8.1 / 8.2 / 8.5, selectable per site.
- **Node.js** sites — pm2-managed, auto-restart, survives panel restarts.
- **Python sites (new)** — git-based deploy, no File Manager upload needed:
  - Add a site with a git repo URL (`https://...` or `git@...`); DS-Panel clones it straight into the site's document root.
  - Python 3.11 or 3.12 per site (deadsnakes PPA).
  - Each site gets its own virtualenv (`.venv`), with `requirements.txt` auto-installed if present.
  - Kept alive by a dedicated `systemd` service per site (auto-restart on crash), reverse-proxied through nginx.
  - One-click **Redeploy**: pulls the latest commit, rebuilds the venv, restarts the service.
  - Start command defaults to `gunicorn --bind 127.0.0.1:$PORT app:app`; override per site for Django or a custom entrypoint.
- Let's Encrypt SSL via certbot, with retry on failure.
- Domain aliases, per-site Auto Backup with retention.

**Files**
- Path-traversal-safe file manager: upload, edit (CodeMirror), view, download, rename, chmod, zip/unzip, copy/cut/paste.

**Databases**
- Create/edit/delete MySQL/MariaDB databases and users, with SSO phpMyAdmin.

**Backups**
- On-demand + scheduled Auto Backup with retention, full action log.

**Operations**
- App Store (WordPress, OpenCart one-click installs), Firewall (ufw), Cron UI, Logs, SSH key management, web Terminal (off by default).

**Security architecture**
- Every privileged OS operation goes through `app/system_ops.py` only.
- `subprocess` calls always use an argument list, never `shell=True` with interpolated strings.
- Every filename/domain is validated against a strict allow-list regex as defense in depth.
- Every File Manager / site-creation write hands file ownership back to `www-data` immediately.

## Install

```bash
sudo bash install.sh
```

Re-running `install.sh` on an already-installed server is safe and idempotent — it's how every update in this project gets deployed.

## License

MIT — free to use, fork, and run on as many servers as you want.
