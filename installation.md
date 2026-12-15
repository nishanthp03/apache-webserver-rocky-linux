# Installation Guide – Apache on Rocky Linux 9

## Prerequisites

- Rocky Linux 9 VM (Oracle VirtualBox in the supplied lab).
- Administrative privileges and internet access for package installation.
- A browser inside the VM or a client with network access to it.

Commands below use `sudo` instead of maintaining a root shell. Screenshot references are commented out until you upload your own images.

## Step 1 – Update and inspect the system

```bash
sudo dnf update -y
cat /etc/os-release
ip addr
```

Confirm Rocky Linux 9 and an appropriate network address.

<!-- ![System information](screenshots/01-system-info.png) -->

## Step 2 – Install Apache

```bash
sudo dnf install httpd -y
httpd -v
```

Confirm the Apache version is displayed.

<!-- ![Apache installation](screenshots/02-apache-install.png) -->

## Step 3 – Start and enable Apache

```bash
sudo systemctl start httpd
sudo systemctl enable httpd
systemctl status httpd --no-pager
systemctl is-enabled httpd
```

Expected: `active (running)` and `enabled`.

<!-- ![Apache service](screenshots/03-apache-service.png) -->

## Step 4 – Configure the firewall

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

## Step 5 – Create the website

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

## Step 6 – Configure permissions and SELinux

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

## Step 7 – Restart and test Apache locally

```bash
sudo apachectl configtest
sudo systemctl restart httpd
systemctl status httpd --no-pager
curl http://localhost
curl -I http://localhost
```

Expected: `Syntax OK`, running service, custom HTML and HTTP 200 OK. Restarting is not necessary for ordinary static HTML edits, but is retained from the training workflow.

<!-- ![Local HTTP test](screenshots/07-local-test.png) -->

## Step 8 – Access the website

```bash
hostname -I
```

Open `http://<server-ip>` in a browser with access to the VM. Expected heading: **Welcome to My Apache Web Server!**

VirtualBox default NAT may not permit direct host-to-guest connections (including to an example guest address such as `10.0.2.15`). Use the browser inside the VM, or configure appropriate NAT port forwarding, host-only or bridged networking if external client access is needed. For example, a NAT forwarding rule from host TCP 8080 to guest TCP 80 permits access via `http://localhost:8080` on the host when configured accordingly.

<!-- ![Website in browser](screenshots/08-website.png) -->

## Troubleshooting

| Symptom | Checks |
|---|---|
| Apache fails to start | `sudo apachectl configtest`, `sudo journalctl -u httpd -n 50` |
| Connection timed out | Verify VM networking, firewall zone and client reachability |
| Connection refused | `systemctl status httpd`, `sudo ss -ltnp` |
| HTTP 403 | Check directory traversal, file permissions and SELinux context |
| Default page instead of custom page | Verify `/var/www/html/index.html` and Apache document root |

Apache logs: `/var/log/httpd/access_log` and `/var/log/httpd/error_log`.

## Optional cleanup

Only on a dedicated lab VM, if no other site depends on Apache:

```bash
sudo systemctl disable --now httpd
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

Use the same firewall zone as in Step 4. Optionally remove Apache with `sudo dnf remove httpd` after reviewing the transaction. Back up website files before removing anything. Remove any lab-specific VirtualBox forwarding rule if no longer needed.

## Notes

Adapted from the supplied Rocky Linux Apache training lab. Added verification, networking guidance and narrower permissions. Commands have not been executed in your environment.
