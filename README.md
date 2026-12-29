<h1 align="center">proxy-forge</h1>

<p align="center">A self-hosted subscription panel for VLESS, VMess, Trojan and Shadowsocks over WebSocket + TLS, with Telegram proxies and a Telegram bot.</p>

<p align="center">
  <a href="https://github.com/bri20202/proxy-forge"><img src="https://img.shields.io/github/stars/bri20202/proxy-forge?style=social" alt="GitHub stars"></a>
  <img src="https://img.shields.io/github/last-commit/bri20202/proxy-forge" alt="Last commit">
  <img src="https://img.shields.io/github/issues/bri20202/proxy-forge" alt="Open issues">
  <img src="https://img.shields.io/badge/language-Python-blue" alt="Python">
</p>

---

## Table of Contents

- [Introduction](#introduction)
- [What it does](#what-it-does)
- [Features](#features)
- [Quick start / Installation](#quick-start--installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Project structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and credits](#provenance-and-credits)

---

## Introduction

proxy-forge is a lightweight, self-hosted subscription management panel. It is built as a single Python application with an embedded web panel and a SQLite database. You deploy it on a single-port host, log in to the panel, create an inbound, and share the subscription link. Clients then connect over standard WebSocket + TLS on port 443.

The project is based on the SulgX Panel v2.0.0 codebase. See [Provenance and credits](#provenance-and-credits) below.

## What it does

- Manages inbounds for VLESS, VMess, Trojan and Shadowsocks (AEAD 2022) over WebSocket / XHTTP + TLS.
- Serves per-inbound and group subscription links.
- Provides MTProto and WEB proxies for Telegram on the panel's own domain.
- Runs a bilingual (EN/FA) Telegram bot for managing inbounds and sending alerts.
- Shows live traffic analytics and enforces per-user and per-inbound volume limits.

## Features

### Security and access

- JWT-based sessions with HTTP-only, secure cookies.
- Per-IP login lockout and rate limiting on logins and API calls.
- CSRF protection across the panel.
- Proxy passwords stored encrypted, with secrets masked in the UI.
- Audit logging of login attempts (IP, user agent, result).

### Protocols and inbounds

- VLESS, VMess, Trojan and Shadowsocks (AEAD 2022) over WebSocket / XHTTP + TLS.
- Create, edit, toggle and safely delete inbounds.
- Per-inbound traffic limits, expiration, maximum connections and IP limits.
- Custom path, SNI, host, TLS fingerprint, Fragment and ECH per inbound.
- Built-in DNS-over-HTTPS relay, including ECH record lookup with resolver pinning.

### Telegram proxies and bot

- MTProto and WEB proxies on the panel's domain, with per-user secrets. The WEB proxy runs over WebSocket on port 443 with telemt.
- Bilingual bot that creates and revokes inbounds, sends traffic, expiry and quota alerts, and tests proxies.
- DC reachability probe for Telegram data centers.

### Analytics

- Live upload and download speed per session.
- Per-inbound and per-user used, limit and remaining traffic.
- Live online users, devices and sessions.
- 24-hour traffic bars and usage distribution by protocol.

### Subscriptions and sharing

- Per-inbound and group subscription links, JSON configs, and links for popular clients.
- Clean-IP lists, a safe port-443 scanner, and proxy lines with testing.
- Dark, blue-dark and light themes, with RTL/LTR layout in English and Persian.
- Dual-mode keep-alive pings for free hosts that sleep.

Screenshots of the panel are in [docs/screenshots/](docs/screenshots/).

## Quick start / Installation

### Option 1: Deploy to a PaaS with the Dockerfile

The repository includes a [Dockerfile](Dockerfile), so most platforms can build it directly.

1. Fork this repository to your GitHub account.
2. Optionally pin your deployment to the `v2.0.0` release tag.
3. In your platform, connect the forked repository. The platform detects the Dockerfile and builds it.
4. Set the environment variables listed in [Configuration](#configuration).
5. Attach a persistent volume at `/data` if the platform supports one.
6. Open your app's public URL and go to `/panel`.

Platforms named in the project's documentation include Railway, Render, Dockfly, Back4app, Scalingo and Cloady. Railway requires a paid plan because its free tier blocks proxies and VPNs. Check the platform notes before you deploy, since persistent storage and sleep behavior differ.

### Option 2: Install on a VPS

The repository includes an [install.sh](install.sh) script and a [docker-compose.yml](docker-compose.yml) file.

```bash
git clone https://github.com/bri20202/proxy-forge.git
cd proxy-forge
chmod +x install.sh
./install.sh
```

### Option 3: Docker Compose

```bash
git clone https://github.com/bri20202/proxy-forge.git
cd proxy-forge
docker compose up -d --build
```

Review [docker-compose.yml](docker-compose.yml) and set the environment values it expects before you start the stack.

## Usage

Once the panel is running:

1. Open `https://<your-domain>/panel`.
2. Log in with the password set in `ADMIN_PASSWORD`.
3. Create an inbound from the Inbounds page.
4. Copy the subscription link and import it into a compatible client.
5. Optionally configure the Telegram bot from the Telegram page.

Video guides are included in the repository:

- [Install on a VPS](img/SulgX-Panel-install-VPS.mp4)
- [Install on a PaaS](img/SulgX-Panel-install-PaaS.mp4)

### Running locally

The Python dependencies are listed in [requirements.txt](requirements.txt). The project targets Python 3.11 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

The start command used by hosting platforms is defined in [Procfile](Procfile). Check it if your setup needs a different command.

## Configuration

Configuration is done through environment variables.

| Variable | Example | Description |
|----------|---------|-------------|
| `ADMIN_PASSWORD` | `StrongPass!123` | Panel login password. Minimum 8 characters, with uppercase, lowercase and digits. |
| `SECRET_KEY` | `random_long_string` | Secret key used to sign JWT cookies. |
| `DOMAIN` | `panel.example.com` | Public domain. Recommended for correct link generation. |
| `DB_PATH` | `/data/panel.db` | Path to the SQLite database. Mount a volume at `/data` to keep data across restarts. |
| `DATABASE_URL` | `postgresql://...` | Optional external PostgreSQL database, for platforms without persistent volumes. |
| `PORT` | `8000` | Optional. The port the app listens on. Many platforms ignore this and use their own. |

A [SulgX-config.toml](SulgX-config.toml) file is also tracked in the repository. Review it before deploying.

<details>
<summary>Platform-specific notes</summary>

| Platform | Persistent storage | Keep-alive mode | Notes |
|----------|--------------------|-----------------|-------|
| Railway | Yes, mount at `/data` | `Simple` | Paid plan required. The free tier blocks proxies and VPNs. |
| Render | Yes, disk at `/data` | `Simple` | Sleeps after 15 minutes. Keep-alive wakes it. |
| Dockfly | Yes, configure in service settings | `Advanced` recommended | Mount path `/data`. |
| Back4app | No | `Simple` | Set `DB_PATH=/tmp/panel.db` and use `DATABASE_URL` for production data. |
| Scalingo | No on the free trial | `Simple` | Use `DATABASE_URL` for permanent storage. |
| Cloady | N/A | N/A | Panel and WEB proxy use port 443. MTProto, SOCKS5 and HTTP proxies need published raw TCP ports. |

</details>

## Project structure

```text
proxy-forge/
├── main.py              # Application entry point (panel, API, subscriptions)
├── telegram.py          # Telegram bot and proxy logic
├── entrypoint.sh        # Container entrypoint
├── install.sh           # VPS installer
├── Dockerfile           # Container build
├── docker-compose.yml   # Compose stack
├── Procfile             # Process definition for PaaS hosts
├── render.yaml          # Render blueprint
├── requirements.txt     # Python dependencies
├── SulgX-config.toml    # Project configuration file
├── static/fonts/        # Inter and Vazirmatn fonts, with OFL licenses
├── docs/screenshots/    # Panel screenshots
└── img/                 # Logo, sample images and install videos
```

## Development

Set up a local environment and run the app:

```bash
git clone https://github.com/bri20202/proxy-forge.git
cd proxy-forge
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Set the environment variables from [Configuration](#configuration), then start the app with `python main.py` or the command in [Procfile](Procfile).

To build the container image locally:

```bash
docker build -t proxy-forge .
docker run --rm -p 8000:8000 \
  -e ADMIN_PASSWORD='StrongPass!123' \
  -e SECRET_KEY='change-me-to-a-long-random-string' \
  -e DB_PATH=/data/panel.db \
  -v "$(pwd)/data:/data" \
  proxy-forge
```

## Contributing

Contributions are welcome. To propose a change:

```bash
git clone https://github.com/bri20202/proxy-forge.git
cd proxy-forge
git checkout -b my-change
# make your edits
git add -A
git commit -m "Describe your change"
git push origin my-change
```

Then open a pull request on GitHub against the `main` branch. Describe what changed and how you tested it. Keep changes focused, and do not commit secrets or database files.

## License

The license is in the [LICENSE](LICENSE) file. The upstream project labels its license as "SulgX Attribution", so read the file for the full terms before you reuse the code.

## Provenance and credits

This repository is derived from [SulgX/SulgX-Panel](https://github.com/SulgX/SulgX-Panel) (SulgX Panel v2.0.0), a Python project by SulgX. The original project and its authors deserve credit for the panel, protocol support, Telegram integration and documentation.

The commit history in this repository has been re-authored to the owner of this repository, bri20202. It does not reproduce the upstream commit authorship. Refer to the upstream project for its original development history.
