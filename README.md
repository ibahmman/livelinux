# LiveLinux

### Your Linux Server. Your Desktop. Your Control.

**LiveLinux Standalone** is a self-hosted Linux server management platform that transforms your Linux server into an interactive, browser-based desktop environment.

Install LiveLinux on your Linux server, open your browser, and access a graphical workspace for managing your server — all through a single web interface running on **port `10101`**.

No hosted account required. No complicated infrastructure. Just your own Linux server, accessible through your browser.

LiveLinux brings together Linux server administration tools, file management, terminal access, system monitoring, service management, Docker management, and web server configuration in one web-based Linux desktop.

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
  <a href="https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz">
    <img src="https://img.shields.io/badge/Download-LiveLinux%20v0.4.0-2ea44f?style=for-the-badge&logo=linux" alt="Download LiveLinux Standalone">
  </a>
</p>

---

## Download

<details>
<summary><strong>LiveLinux Standalone v0.4.0 — Latest Published Release</strong></summary>

**Version:** `0.4.0`

**Release Tag:** `v0.4.0`

**Package:** `livelinux-standalone-0.4.0.tar.gz`

**Download:**

[Download LiveLinux Standalone v0.4.0](https://github.com/ibahmman/livelinux/releases/download/v0.4.0/livelinux-standalone-0.4.0.tar.gz)

**Alternative:** [View all releases](https://github.com/ibahmman/livelinux/releases)

</details>

### Quick Download

Download the latest published release directly from your Linux server:

```bash
wget https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz
```

Extract the package:

```bash
tar -xzf livelinux-standalone-0.4.0.tar.gz
cd livelinux-standalone-0.4.0
```

> **Release maintenance:** The README download links and package filename should be updated whenever a new release changes the published asset name.

---

## Overview

LiveLinux provides a modern, browser-based desktop environment for Linux server administration.

Traditionally, Linux servers are managed primarily through SSH sessions and command-line tools. LiveLinux adds a graphical web interface that brings essential server management capabilities together in one place.

With LiveLinux, you can:

- Browse and manage files on your server.
- Execute Linux commands through a browser-based terminal.
- Edit configuration files and source code.
- Monitor CPU, memory, disk, and system resources.
- Inspect and manage running processes.
- Manage Linux system services.
- Interact with Docker containers.
- Manage Nginx configurations and related operations.
- Access server administration tools through a graphical desktop interface.

LiveLinux is designed for users who want a more accessible and centralized way to manage Linux servers without giving up control of their own infrastructure.

### Key Highlights

- **Self-hosted:** Runs on your own Linux server.
- **Browser-based:** Access your server desktop through a web browser.
- **Standalone:** Does not require a hosted-service account.
- **Graphical interface:** Provides a desktop-like workspace for server administration.
- **Integrated Agent:** Installs and enrolls its local Linux Agent.
- **Lightweight runtime:** Uses SQLite for standalone deployments.
- **Optional cloud integration:** Can connect to the main LiveLinux hosted service.
- **Single-server deployment:** Designed to run without a complex infrastructure stack.

---

## Features

LiveLinux includes a collection of web-based applications for Linux server management.

| Application | Description |
|---|---|
| **File Manager** | Browse, manage, upload, and edit server files. |
| **Terminal** | Execute Linux commands directly from your browser. |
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

---

## Architecture

LiveLinux provides a shared application experience across its hosted and standalone editions.

The standalone edition packages the required components into a deployment designed for a single Linux server.

Its main components include:

- **Backend:** Django, Django REST Framework, and Django Channels.
- **Frontend:** React-based Progressive Web App (PWA).
- **Linux Agent:** Go-based Agent responsible for privileged system operations.
- **Standalone Installer:** Handles installation, configuration, and service setup.
- **Runtime Configuration:** Provides standalone-specific settings and services.
- **Systemd Integration:** Manages application and Agent processes.

### Standalone Runtime

The standalone edition uses a simplified architecture optimized for single-server deployment.

| Component | Technology |
|---|---|
| Backend | Django / Django REST Framework / Django Channels |
| Frontend | React PWA |
| Agent | Go |
| Database | SQLite |
| Channel Layer | In-memory |
| ASGI Server | Daphne |
| Process Management | Systemd |
| Default Port | `10101` |

Unlike the hosted edition, LiveLinux Standalone does not require PostgreSQL, Redis, or Celery.

---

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

```bash
wget https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz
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

These options are only needed if you want to enable the optional hosted-service integration.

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

---

## Optional Cloud Account Integration

LiveLinux Standalone can optionally connect to the main hosted LiveLinux service through its built-in **Cloud Account** application.

This integration allows users to sign in or register on the hosted platform without making a hosted account mandatory for local server management.

The local desktop and its server management capabilities remain independent of cloud connectivity.

Optional configuration:

```bash
--main-api-url https://api.livelinux.chelseru.ir
--main-app-url https://client.livelinux.chelseru.ir
```

Cloud Account requests are proxied through the standalone backend, avoiding the need for additional CORS configuration on the hosted API.

---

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

---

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

---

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

---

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

---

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

---

## Project Information

LiveLinux is developed and maintained by the following contributors:

| Role | Name |
|---|---|
| Original Developer | **Chelseru** |
| Development & Maintenance | **Sobhan Bahman Rashnu** |

**Official Website:** [https://chelseru.com](https://chelseru.com)

**GitHub Repository:** [https://github.com/ibahmman/livelinux](https://github.com/ibahmman/livelinux)

This repository provides information about LiveLinux Standalone, published releases, installation instructions, and project updates. It is not the source-code repository for the LiveLinux application.

For release downloads, visit the [GitHub Releases](https://github.com/ibahmman/livelinux/releases) page.

For bug reports and feature requests related to this repository or its published releases, use [GitHub Issues](https://github.com/ibahmman/livelinux/issues).

---

## Frequently Asked Questions

### What is LiveLinux?

LiveLinux is a self-hosted Linux server management platform that provides a graphical desktop environment through a web browser.

### Is LiveLinux a Linux distribution?

No. LiveLinux is not an operating system or a Linux distribution. It is a web-based management platform that runs on an existing Linux server.

### Does LiveLinux require a cloud account?

No. LiveLinux Standalone works independently on your own server. Cloud Account integration is optional.

### Can I manage Ubuntu Server using LiveLinux?

LiveLinux is designed for Linux server administration and can provide a browser-based graphical management experience on supported Linux distributions, including supported Ubuntu Server environments.

### Do I need PostgreSQL or Redis?

No. The standalone edition uses SQLite and an in-memory channel layer and does not require PostgreSQL, Redis, or Celery.

### How do I download LiveLinux?

You can download the latest published package from the [GitHub Releases page](https://github.com/ibahmman/livelinux/releases).

---

## SEO Keywords

LiveLinux, LiveLinux Standalone, Linux Server Management, Ubuntu Server Management, Web-Based Linux Server Management, Linux Desktop in Browser, Browser-Based Linux Desktop, Web-Based Linux Desktop, Self-Hosted Linux Management, Linux Server Administration, Ubuntu Server Administration, Linux GUI, Linux Web GUI, Remote Linux Management, Linux Server Dashboard, Linux File Manager, Web-Based Terminal, Docker Management, Nginx Management, Self-Hosted Server Management, Chelseru.

---

<p align="center">
  <strong>LiveLinux</strong><br>
  Your Linux Server. Your Desktop. Your Control.
  <br><br>
  Developed by <strong>Chelseru</strong><br>
  Maintained by <strong>Sobhan Bahman Rashnu</strong>
  <br><br>
  <a href="https://chelseru.com">Official Website</a> ·
  <a href="https://github.com/ibahmman/livelinux">GitHub Repository</a> ·
  <a href="https://github.com/ibahmman/livelinux/releases">Releases</a> ·
  <a href="https://github.com/ibahmman/livelinux/issues">Report an Issue</a>
</p>

---

# معرفی فارسی LiveLinux

### سرور لینوکس شما، دسکتاپ شما، اختیار کامل در دست شما

**LiveLinux Standalone** یک سکوی خودمیزبان برای مدیریت سرورهای لینوکس است که سرور شما را به یک محیط دسکتاپ گرافیکی و تعاملی تبدیل می‌کند که از راه مرورگر در دسترس است.

LiveLinux را روی سرور لینوکس خود نصب کنید، مرورگر را باز کنید و از راه یک رابط گرافیکی، سرورتان را مدیریت کنید. رابط وب LiveLinux به‌صورت پیش‌فرض روی درگاه `10101` اجرا می‌شود.

برای استفاده از نسخه مستقل LiveLinux نیازی به ساخت حساب در سرویس ابری نیست. برنامه روی سرور خودتان اجرا می‌شود و مدیریت سرور در اختیار شما باقی می‌ماند.

## LiveLinux چه کاری انجام می‌دهد؟

مدیریت سرور لینوکس معمولاً از راه SSH و ابزارهای خط فرمان انجام می‌شود. LiveLinux یک محیط گرافیکی تحت وب در اختیار شما می‌گذارد تا ابزارهای پرکاربرد مدیریت سرور را در یک جا داشته باشید.

با LiveLinux می‌توانید:

- فایل‌ها و پوشه‌های سرور را ببینید، بارگذاری کنید و ویرایش کنید.
- از راه مرورگر دستورهای لینوکس را اجرا کنید.
- فایل‌های پیکربندی و کدها را ویرایش کنید.
- وضعیت پردازنده، حافظه و فضای دیسک را زیر نظر بگیرید.
- پردازه‌های در حال اجرا را بررسی و مدیریت کنید.
- سرویس‌های لینوکس را مدیریت کنید.
- با کانتینرها و محیط‌های Docker کار کنید.
- پیکربندی‌ها و کارهای مرتبط با Nginx را انجام دهید.
- از ابزارهای گوناگون مدیریت سرور در یک محیط گرافیکی استفاده کنید.

## ویژگی‌های اصلی

| ابزار | کاربرد |
|---|---|
| **مدیریت فایل** | دیدن، بارگذاری، ویرایش و مدیریت فایل‌های سرور |
| **ترمینال** | اجرای دستورهای لینوکس در مرورگر |
| **ویرایشگر کد** | ویرایش فایل‌های کد و پیکربندی |
| **پایش سیستم** | بررسی CPU، حافظه، دیسک و منابع سیستم |
| **مدیریت پردازه‌ها** | بررسی و مدیریت پردازه‌های در حال اجرا |
| **مدیریت سرویس‌ها** | کنترل سرویس‌های لینوکس |
| **مدیریت Docker** | کار با کانتینرها و محیط‌های Docker |
| **مدیریت Nginx** | مدیریت پیکربندی‌ها و کارهای مرتبط با Nginx |
| **مرکز برنامه‌ها** | دسترسی به ابزارهای مدیریت برنامه |
| **تنظیمات** | پیکربندی محیط LiveLinux |
| **حساب ابری** | اتصال اختیاری به سرویس اصلی LiveLinux |

## نسخه مستقل و خودمیزبان

LiveLinux Standalone برای نصب مستقیم روی یک سرور لینوکس طراحی شده است.

این نسخه از SQLite استفاده می‌کند و برای اجرا به PostgreSQL، Redis یا Celery نیاز ندارد. همچنین یک Agent محلی نصب می‌کند تا عملیات موردنیاز روی سیستم‌عامل انجام شوند.

مشخصات اصلی:

- رابط کاربری مبتنی بر React و PWA
- بک‌اند مبتنی بر Django و Django Channels
- Agent مبتنی بر Go
- پایگاه داده SQLite
- اجرای سرویس‌ها با Systemd
- دسترسی از راه مرورگر روی درگاه `10101`

## دریافت و نصب

آخرین نسخه منتشرشده در این راهنما:

- نسخه: `0.4.0`
- برچسب انتشار: `v0.4.0`
- نام بسته: `livelinux-standalone-0.4.0.tar.gz`

[دریافت LiveLinux Standalone](https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz)

برای نصب:

```bash
wget https://github.com/ibahmman/livelinux/releases/latest/download/livelinux-standalone-0.4.0.tar.gz

tar -xzf livelinux-standalone-0.4.0.tar.gz

cd livelinux-standalone-0.4.0

sudo bash install.sh
```

پس از پایان نصب، از راه نشانی زیر وارد محیط LiveLinux شوید:

```text
http://SERVER_IP:10101
```

به‌جای `SERVER_IP` نشانی IP سرور خود را قرار دهید.

## اتصال اختیاری به حساب ابری

نسخه مستقل LiveLinux بدون حساب ابری هم کار می‌کند. اگر بخواهید، می‌توانید از راه برنامه Cloud Account آن را به سرویس اصلی LiveLinux متصل کنید.

این اتصال برای مدیریت محلی سرور ضروری نیست و قطع بودن ارتباط با سرویس ابری، نیازهای اصلی مدیریت محلی را از کار نمی‌اندازد.

## توسعه و نگهداری

**توسعه‌دهنده اصلی:** Chelseru

**توسعه و نگهداری:** Sobhan Bahman Rashnu (سبحان بهمن رشنو)

**وب‌سایت رسمی:** [https://chelseru.com](https://chelseru.com)

**مخزن معرفی و انتشار:** [GitHub – LiveLinux](https://github.com/ibahmman/livelinux)

این مخزن برای معرفی محصول، انتشار نسخه‌ها و ارائه راهنمای نصب و استفاده است و سورس‌کد برنامه LiveLinux در آن قرار ندارد.

<p align="center">
  <strong>LiveLinux</strong><br>
  سرور لینوکس شما، دسکتاپ شما، اختیار کامل در دست شما
  <br><br>
  توسعه‌دهنده اصلی: <strong>Chelseru</strong><br>
  توسعه و نگهداری: <strong>Sobhan Bahman Rashnu</strong>
  <br><br>
  <a href="https://chelseru.com">وب‌سایت رسمی</a> ·
  <a href="https://github.com/ibahmman/livelinux/releases">دریافت نسخه‌ها</a> ·
  <a href="https://github.com/ibahmman/livelinux/issues">گزارش مشکل</a>
</p>
