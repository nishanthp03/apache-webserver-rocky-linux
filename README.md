# 🚀 Apache Web Server Installation and Configuration on Rocky Linux 9

![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-9-10B981) ![Apache](https://img.shields.io/badge/Apache-HTTP%20Server-D22128) ![Linux](https://img.shields.io/badge/Linux-System%20Administration-FCC624)

## 📖 Project Overview

A hands-on Linux administration project covering Apache HTTP Server installation, service management, firewall configuration, SELinux, filesystem permissions and hosting a custom static HTML website on Rocky Linux 9 using Oracle VirtualBox.

## 📑 Table of Contents

- [Project Objectives](#-project-objectives)
- [Architecture](#-architecture)
- [Project Configuration](#-project-configuration)
- [Technologies Used](#-technologies-used)
- [Repository Structure](#-repository-structure)
- [Prerequisites](#-prerequisites)
- [Quick Start](#-quick-start)
- [Deployment Workflow](#-deployment-workflow)
- [Verification](#-verification)
- [Access the Application](#-access-the-application)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Cleanup](#-cleanup)
- [Learning Outcomes](#-learning-outcomes)
- [Future Enhancements](#-future-enhancements)

## 🎯 Project Objectives

- Install Apache using DNF and manage its lifecycle using systemd.
- Configure firewalld to permit HTTP traffic.
- Host a custom HTML website with appropriate permissions and SELinux contexts.
- Verify website accessibility locally and from a reachable client.

## 🏗️ Architecture

### Application traffic flow

```text
Users / Web Browser
        |
        v
HTTP Request (Port 80)
        |
        v
Rocky Linux 9 (VirtualBox VM)
        |
        v
Firewalld (Allow HTTP Traffic)
        |
        v
Apache Web Server (httpd)
        |
        v
Document Root (/var/www/html/)
        |
        v
Custom Website (index.html)
        |
        v
HTTP Response to Web Browser
```

### Architecture Diagram

![Apache Web Server Architecture](diagrams/Architecture.png)

A browser sends an HTTP request over TCP port 80 to a reachable Rocky Linux VM. The firewall permits HTTP traffic and Apache serves `/var/www/html/index.html`. SELinux and filesystem permissions govern access to the content. Internet exposure is not required.

## ⚙️ Project Configuration

| Component | Configuration |
|---|---|
| Operating system | Rocky Linux 9 |
| Virtualization | Oracle VirtualBox |
| Web server | Apache HTTP Server (`httpd`) |
| Protocol | HTTP / TCP 80 |
| Document root | `/var/www/html/` |
| Website | `index.html` |
| Directory permissions | 755 |
| HTML file permissions | 644 |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Rocky Linux | Server operating system |
| VirtualBox | Virtual machine hosting |
| Apache HTTP Server | Static website hosting |
| DNF | Package management |
| systemd | Service management |
| firewalld | Network access control |
| SELinux | Mandatory access control |
| HTML | Website content |
| curl | HTTP verification |

## 📁 Repository Structure

```text
apache-webserver-rocky-linux/
├── README.md
├── installation.md
├── diagrams/
│   └── Architecture.png
└── screenshots/                 # Add your own lab screenshots
    ├── 01-system-info.png
    ├── 02-apache-install.png
    ├── 03-apache-service.png
    ├── 04-firewall.png
    ├── 05-website-content.png
    ├── 06-permissions-selinux.png
    ├── 07-local-test.png
    └── 08-website.png
```

## 📋 Prerequisites

- Rocky Linux 9 VM with network connectivity and access to package repositories.
- User account with sudo privileges.
- Web browser inside the VM or on a client that can reach it.
- Git (optional, for cloning the repository).

## 🚀 Quick Start

Clone the repository after publishing it under your GitHub account, or download it as a ZIP.

```bash
git clone https://github.com/nishanthp03/apache-webserver-rocky-linux.git
cd apache-webserver-rocky-linux
```

Follow the [complete installation guide](installation.md) for detailed commands and expected results.

## 🔄 Deployment Workflow

1. Update Rocky Linux packages and verify system information.
2. Install Apache HTTP Server.
3. Start and enable the httpd service.
4. Configure the firewall for HTTP.
5. Create a custom HTML website.
6. Configure file permissions and SELinux contexts.
7. Restart Apache and test locally.
8. Access the website through a browser.

## ✅ Verification

```bash
httpd -v
systemctl is-active httpd
systemctl is-enabled httpd
sudo firewall-cmd --list-all
sudo apachectl configtest
ls -lZ /var/www/html/index.html
curl -I http://localhost
hostname -I
```

Expected results: Apache is active and enabled, HTTP is allowed in the relevant firewall zone, the configuration test reports `Syntax OK`, and the local HTTP request returns `200 OK`.

## 🌐 Access the Application

Find the VM IP address using `hostname -I`. Open `http://<server-ip>` in a browser that can reach the VM. The expected page displays **Welcome to My Apache Web Server!**

With VirtualBox NAT, use a browser inside the VM or configure host port forwarding (for example, host port 8080 to guest port 80, then browse to `http://localhost:8080` on the host). Bridged or host-only networking may also provide connectivity, depending on configuration.

## 📸 Screenshots

Add your own screenshots to the `screenshots/` directory. The following showcase images are commented out until uploaded; the installation guide contains step-specific placeholders.

<!--
### Apache service status
![Apache service](screenshots/03-apache-service.png)

### Firewall configuration
![Firewall configuration](screenshots/04-firewall.png)

### Website output
![Website in browser](screenshots/08-website.png)
-->

## 🔧 Troubleshooting

| Issue | Checks |
|---|---|
| Apache fails to start | `sudo apachectl configtest` and `sudo journalctl -u httpd -n 50` |
| Browser cannot connect | Verify IP, VM networking, active firewall zone and HTTP access |
| HTTP 403 Forbidden | Check file and directory permissions and SELinux contexts with `ls -lZ` |
| Default page instead of custom page | Verify `/var/www/html/index.html` and the active document root |

Keep SELinux enabled; restore default contexts using `sudo restorecon -Rv /var/www/html/` if necessary.

## 🧹 Cleanup

Optional: on a dedicated lab VM, stop and disable Apache and remove the HTTP firewall rule if it was added solely for this project. Use the same firewall zone used during installation.

```bash
sudo systemctl disable --now httpd
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

Back up website content before optionally uninstalling Apache with `sudo dnf remove httpd`. Review the package removal transaction before confirming. Do not remove shared services or firewall rules required by other applications.

## 📚 Learning Outcomes

- Linux package management and service lifecycle administration.
- HTTP networking and firewall configuration.
- Static website deployment, file permissions and SELinux contexts.
- Local and remote connectivity verification and basic troubleshooting.

## 🔮 Future Enhancements

- Configure Apache virtual hosts and HTTPS with TLS certificates.
- Monitor Apache access and error logs.
- Automate configuration using Ansible.

---

This is an HTTP-only learning lab, not a production security baseline. Adapted from the supplied training lab. Verify commands and results in your own VM.
