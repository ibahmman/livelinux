# LiveLinux

### Your Linux Server. Your Desktop. Your Control.

**LiveLinux Standalone** is an open-source, self-hosted Linux server management platform that transforms your Linux server into an interactive web-based desktop environment.

Install LiveLinux on your Linux server, open your browser, and access a complete graphical desktop for managing your server — all through a single web interface running on **port `10101`**.

No hosted account required. No complicated infrastructure. Just your own Linux server, accessible through your browser.

<p align="center">
  <a href="https://github.com/ibahmman/livelinux/releases/latest">
    <img src="https://img.shields.io/github/v/release/ibahmman/livelinux?style=for-the-badge&color=blue" alt="Latest Release">
  </a>
  <a href="https://github.com/ibahmman/livelinux/releases">
    <img src="https://img.shields.io/github/downloads/ibahmman/livelinux/total?style=for-the-badge&color=success" alt="Downloads">
  </a>
  <a href="https://github.com/ibahmman/livelinux">
    <img src="https://img.shields.io/github/stars/ibahmman/livelinux?style=for-the-badge" alt="GitHub Stars">
  </a>
  <a href="https://github.com/ibahmman/livelinux/issues">
    <img src="https://img.shields.io/github/issues/ibahmman/livelinux?style=for-the-badge" alt="Issues">
  </a>
</p>

<p align="center">
  <a href="https://github.com/ibahmman/livelinux/releases/download/v0.4.0/livelinux-standalone-0.4.0.tar.gz">
    <img src="https://img.shields.io/badge/Download-LiveLinux%20v0.4.0-2ea44f?style=for-the-badge&logo=linux" alt="Download LiveLinux">
  </a>
</p>

---

## Download

<details>
<summary><strong>LiveLinux Standalone v0.4.0 (Latest Published Release)</strong></summary>

**Version:** `0.4.0`

**Release Tag:** `v0.4.0`

**Package:** `livelinux-standalone-0.4.0.tar.gz`

**Download:**

[Download LiveLinux Standalone v0.4.0](https://github.com/ibahmman/livelinux/releases/download/v0.4.0/livelinux-standalone-0.4.0.tar.gz)

**Alternative:** [View all releases](https://github.com/ibahmman/livelinux/releases)

</details>

### Quick Download

Download the latest release directly from your Linux server:

```bash
wget https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz
```

> Note: The direct version-specific download above is for v0.4.0. For future releases, the package filename must match the asset uploaded to GitHub. The README download command should be updated if the asset filename changes.

---

## Overview

LiveLinux brings a modern desktop experience to Linux server administration.

Instead of managing everything through SSH and command-line tools, LiveLinux provides a graphical environment where you can manage files, execute commands, monitor system resources, manage services, configure web servers, and work with Docker containers.

It is designed to make Linux server management more accessible, efficient, and intuitive while keeping full control in the hands of the server owner.

**Key highlights:**

- Self-hosted and open source.
- Runs directly on your Linux server.
- Accessible through a web browser.
- Provides a graphical desktop interface.
- Uses the same core application as the hosted LiveLinux service.
- Works independently without requiring a hosted-service account.
- Automatically installs and enrolls its local Linux Agent.
- Lightweight standalone architecture powered by SQLite.

## Features

LiveLinux provides a collection of desktop applications for managing your Linux server.

| Application | Description |
|---|---|
| **File Manager** | Browse, manage, upload, and edit server files. |
| **Terminal** | Execute Linux commands directly from the browser. |
| **Code Editor** | Edit configuration files and source code. |
| **System Monitor** | Monitor CPU, memory, disk, and system resources. |
| **Process Manager** | Inspect and manage running processes. |
| **Service Manager** | Manage Linux system services. |
| **Docker Manager** | Interact with Docker containers and environments. |
| **Nginx Manager** | Manage Nginx configurations and related operations. |
| **App Center** | Access application management tools. |
| **Wallpapers** | Customize the desktop environment. |
| **Transfers** | Manage file transfers. |
| **Settings** | Configure the LiveLinux environment. |
| **Cloud Account** | Optionally connect to the main hosted LiveLinux service. |

## Architecture

LiveLinux Standalone is not a fork of the main LiveLinux application.

Both editions share the same core source code and application components.

```text
LiveLinux
│
├── backend/
│   └── Django / DRF / Channels
│
├── pwa-client/
│   └── React Desktop Interface
│
├── backend/agent/dist/
│   └── Go Linux Agent
│
└── standalone/
    ├── Installer
    ├── Build & Release
    ├── Runtime Configuration
    └── Systemd Services
```

### Standalone Runtime

The standalone edition uses a simplified architecture optimized for single-server deployment.

- **Backend:** Django, Django REST Framework and Django Channels.
- **Frontend:** React-based Progressive Web App (PWA).
- **Agent:** Go-based Linux Agent.
- **Database:** SQLite.
- **Channel Layer:** In-memory.
- **Web Server:** Daphne ASGI.
- **Process Management:** Systemd.
- **Default Port:** `10101`.

Unlike the hosted edition, the standalone version does not require PostgreSQL, Redis, or Celery.

## Installation

### Requirements

Before installing LiveLinux, make sure your server has:

- A supported Linux distribution.
- Root or sudo access.
- Python 3.
- Python virtual environment support (`python3-venv`).
- Systemd.
- An available TCP port `10101`.

### 1. Download LiveLinux

Download the latest published package:

```bash
wget https://github.com/ibahmman/livelinux/releases/download/v0.4.0/livelinux-standalone-0.4.0.tar.gz
```

### 2. Extract the Release

```bash
tar -xzf livelinux-standalone-0.4.0.tar.gz
cd livelinux-standalone-0.4.0
```

### 3. Run the Installer

```bash
sudo bash install.sh
```

The installer automatically:

1. Installs the LiveLinux backend, frontend, and Agent.
2. Creates the Python virtual environment.
3. Installs the required Python dependencies.
4. Creates a dedicated system user.
5. Initializes the local SQLite database.
6. Creates the initial administrator account.
7. Enrolls the local Linux server.
8. Installs the required Systemd services.
9. Starts the LiveLinux web interface and Agent.

### Optional Installation Parameters

You can customize the installation using additional arguments:

```bash
sudo bash install.sh \
  --admin-user admin \
  --admin-password 'YOUR_SECURE_PASSWORD' \
  --admin-email admin@example.com \
  --public-url http://SERVER_IP:10101 \
  --port 10101 \
  --prefix /opt/livelinux-standalone \
  --data-dir /var/lib/livelinux-standalone
```

Optional hosted-service configuration:

```bash
--main-api-url https://api.livelinux.chelseru.ir
--main-app-url https://client.livelinux.chelseru.ir
```

### 4. Access LiveLinux

Once installation is complete, open your browser:

```text
http://SERVER_IP:10101
```

Log in using the administrator credentials generated or specified during installation.

### Firewall Configuration

If UFW is enabled, allow the LiveLinux port:

```bash
sudo ufw allow 10101/tcp
```

## Optional Cloud Account Integration

LiveLinux Standalone can optionally connect to the main hosted LiveLinux service through its built-in **Cloud Account** application.

This feature allows users to sign in or register on the hosted platform without making a hosted account mandatory for local server management.

The local desktop remains fully functional without cloud connectivity.

Configuration:

```bash
--main-api-url https://api.livelinux.chelseru.ir
--main-app-url https://client.livelinux.chelseru.ir
```

Cloud Account requests are proxied through the standalone backend, avoiding the need for additional CORS configuration on the hosted API.

## Data & Configuration

LiveLinux stores its application data and configuration in dedicated system directories.

| Path | Description |
|---|---|
| `/opt/livelinux-standalone` | Application installation directory |
| `/var/lib/livelinux-standalone` | Persistent application data |
| `/etc/livelinux-standalone/standalone.env` | Environment configuration |
| `/etc/livelinux-standalone/agent.toml` | Agent configuration |
| `/etc/livelinux-standalone/agent-credentials.toml` | Agent credentials |

### Logs

Follow the main application logs:

```bash
journalctl -u livelinux-standalone -f
```

Follow the Agent logs:

```bash
journalctl -u livelinux-standalone-agent -f
```

### Health Check

Check whether the local service is responding:

```bash
curl http://127.0.0.1:10101/healthz
```

## Upgrade

To upgrade LiveLinux:

1. Download and extract the newer release.
2. Navigate to the extracted release directory.
3. Run the installer again:

```bash
sudo bash install.sh
```

The upgrade process updates the application code and Systemd services while preserving existing users and application data.

The Agent is also re-enrolled during the upgrade.

## Uninstallation

To uninstall LiveLinux while preserving its data:

```bash
sudo bash install.sh --uninstall
```

To completely remove LiveLinux and its stored data:

```bash
sudo bash install.sh --uninstall --purge-data
```

**Warning:** The `--purge-data` option permanently deletes the standalone data directory, including the local database and uploaded files.

## Security

Security is an important consideration when managing a Linux server remotely.

LiveLinux Standalone includes the following security characteristics:

- The web application runs under a dedicated non-root system user.
- The Linux Agent runs with root privileges to perform privileged system operations.
- Agent credentials are stored with restricted file permissions.
- The Agent does not expose a separate listening port.
- Payment endpoints are disabled in the standalone edition.
- Local accounts and authentication are independent of the hosted service.

### HTTPS Recommendation

By default, LiveLinux uses HTTP on port `10101`.

For servers exposed to untrusted networks, we strongly recommend placing LiveLinux behind a reverse proxy with HTTPS using Nginx, Caddy, or Traefik.

When HTTPS is configured, enable secure authentication cookies and SSL redirection in the environment configuration:

```env
AUTH_COOKIE_SECURE=1
SECURE_SSL_REDIRECT=1
```

Never expose an administrative server interface directly to the public internet without appropriate access controls and transport encryption.

## Project Status

LiveLinux Standalone has undergone local development and functional testing.

Verified components include:

- Standalone frontend production build.
- Type checking and automated tests.
- SQLite-backed standalone server.
- Local administrator authentication.
- Agent enrollment and WebSocket connectivity.
- File write operations through the Agent.
- Cloud Account proxy authentication and registration flows.
- Payment endpoint restrictions.
- Origin validation.

Some deployment scenarios still require additional real-world verification, including a complete Systemd installation on a production Linux host and browser-based testing of the standalone release.

## Development & Maintenance

LiveLinux is developed and maintained by:

| Role | Name |
|---|---|
| Original Developer | **Chelseru** |
| Development & Maintenance | **Sobhan Bahman Rashnu** |

**Developer:** Chelseru

**Maintainer:** Sobhan Bahman Rashnu

## Open Source

LiveLinux Standalone is an open-source, self-hosted project.

You can inspect the source code, build your own releases, deploy it on your infrastructure, and contribute to its development.

Contributions, bug reports, feature requests, and community feedback are welcome.

## Contributing

Contributions are welcome!

If you would like to improve LiveLinux:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Test your implementation.
5. Submit a Pull Request.

For bug reports and feature requests, please use the GitHub Issues section.

## License

LiveLinux Standalone is intended to be distributed as an open-source project.

See the repository's `LICENSE` file for the applicable license and distribution terms.

---

<p align="center">
  <strong>LiveLinux</strong><br>
  Your Linux Server. Your Desktop. Your Control.
  <br><br>
  Developed by <strong>Chelseru</strong><br>
  Maintained by <strong>Sobhan Bahman Rashnu</strong>
  <br><br>
  <a href="https://github.com/ibahmman/livelinux">GitHub Repository</a> ·
  <a href="https://github.com/ibahmman/livelinux/releases">Releases</a> ·
  <a href="https://github.com/ibahmman/livelinux/issues">Report an Issue</a>
</p>
