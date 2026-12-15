# Apache Web Server Installation and Configuration on Rocky Linux 9

This guide provides step-by-step instructions for hosting a custom website using Apache.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Test Environment](#test-environment)
- [Step 1 - Update Rocky Linux Packages](#step-1---update-rocky-linux-packages)
- [Step 2 - Install Apache Web Server](#step-2---install-apache-web-server)
- [Step 3 - Start and Enable Apache](#step-3---start-and-enable-apache)
- [Step 4 - Configure Firewall](#step-4---configure-firewall)
- [Step 5 - Create a Custom Website](#step-5---create-a-custom-website)
- [Step 6 - Configure Permissions and SELinux](#step-6---configure-permissions-and-selinux)
- [Step 7 - Restart Apache and Test Locally](#step-7---restart-apache-and-test-locally)
- [Step 8 - Access the Website](#step-8---access-the-website)
- [Installation Complete](#installation-complete)

---

## Prerequisites

- Rocky Linux 9 virtual machine
- User account with sudo privileges
- Internet connectivity for package installation
- Web browser and network access to the VM

## Test Environment

| Component | Configuration |
| --- | --- |
| Operating system | Rocky Linux 9 |
| Virtualization | Oracle VirtualBox |
| Web server | Apache HTTP Server (httpd) |
| Protocol | HTTP |
| Port | TCP 80 |
| Document root | `/var/www/html/` |

---

## Step 1 - Update Rocky Linux Packages

```bash
sudo dnf update -y
cat /etc/os-release
ip addr
```

Confirm Rocky Linux 9 and an appropriate network address.

<!-- ![System information](screenshots/01-system-info.png) -->

## Step 2 - Install Apache Web Server

```bash
sudo dnf install httpd -y
httpd -v
```

Confirm the Apache version is displayed.

<!-- ![Apache installation](screenshots/02-apache-install.png) -->

## Step 3 - Start and Enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
systemctl status httpd --no-pager
systemctl is-enabled httpd
```

Expected: `active (running)` and `enabled`.

<!-- ![Apache service](screenshots/03-apache-service.png) -->

## Step 4 - Configure Firewall

```bash
sudo systemctl status firewalld --no-pager
sudo firewall-cmd --get-active-zones
```

If firewalld is installed but inactive on this dedicated lab VM, enable it with `sudo systemctl enable --now firewalld`. Check that the default zone is the zone serving your client network; if not, specify the correct `--zone=<zone>` in the commands below.

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

Verify `http` appears in the allowed services for the relevant zone.

<!-- ![Firewall](screenshots/04-firewall.png) -->

## Step 5 - Create a Custom Website

On a fresh lab VM, create the index file (back up any existing page first).

```bash
sudo vi /var/www/html/index.html
```

Press `i`, enter the following HTML, then press Esc and type `:wq` followed by Enter.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My Linux Web Server</title>
</head>
<body>
  <h1>Welcome to My Apache Web Server!</h1>
  <p>Successfully hosted on Rocky Linux 9.</p>
  <p>Project: Apache Web Server Installation and Configuration</p>
</body>
</html>
```

<!-- ![HTML page](screenshots/05-website-content.png) -->

## Step 6 - Configure Permissions and SELinux

```bash
sudo chown root:root /var/www/html/index.html
sudo chmod 755 /var/www/html
sudo chmod 644 /var/www/html/index.html
sudo restorecon -Rv /var/www/html/
ls -ldZ /var/www/html
ls -lZ /var/www/html/index.html
getenforce
```

Directories need traversal permission; static HTML files need read permission, not executable permission. Keep SELinux enabled. The default web content context is normally `httpd_sys_content_t`. The architecture diagram's 755 label applies to the directory.

<!-- ![Permissions and SELinux](screenshots/06-permissions-selinux.png) -->

## Step 7 - Restart Apache and Test Locally

```bash
sudo apachectl configtest
sudo systemctl restart httpd
systemctl status httpd --no-pager
curl http://localhost
curl -I http://localhost
```

Expected: `Syntax OK`, running service, custom HTML and HTTP 200 OK. Restarting is not necessary for ordinary static HTML edits, but is retained from the training workflow.

<!-- ![Local HTTP test](screenshots/07-local-test.png) -->

## Step 8 - Access the Website

```bash
hostname -I
```

Open `http://<server-ip>` in a browser with access to the VM. Expected heading: **Welcome to My Apache Web Server!**

VirtualBox default NAT may not permit direct host-to-guest connections (including to an example guest address such as `10.0.2.15`). Use the browser inside the VM, or configure appropriate NAT port forwarding, host-only or bridged networking if external client access is needed. For example, a NAT forwarding rule from host TCP 8080 to guest TCP 80 permits access via `http://localhost:8080` on the host when configured accordingly.

<!-- ![Website in browser](screenshots/08-website.png) -->

## Installation Complete

After completing the steps, verify that Apache is running and enabled, HTTP is allowed through the firewall, SELinux remains enabled, and the custom website loads in the browser.
