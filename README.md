# Apache Web Server on Rocky Linux 9

A hands-on Linux administration lab for installing Apache HTTP Server, configuring network access and hosting a custom static HTML page.

## Architecture

![Apache architecture](diagrams/Architecture.png)

A browser sends an HTTP request over TCP port 80 to a reachable Rocky Linux VM. The firewall permits HTTP traffic, and Apache serves content from `/var/www/html/index.html`. SELinux and filesystem permissions govern access to the content. Internet exposure is not required.

## Environment

| Component | Configuration |
|---|---|
| OS | Rocky Linux 9 |
| Virtualization | Oracle VirtualBox |
| Web server | Apache HTTP Server (`httpd`) |
| Package manager | DNF |
| Service manager | systemd |
| Firewall | firewalld |
| Security | SELinux |
| Protocol | HTTP / TCP 80 |

## Objectives

- Install and manage Apache using DNF and systemd.
- Permit HTTP traffic through firewalld.
- Host a custom HTML page and configure permissions and SELinux contexts.
- Verify local and remote website accessibility.

## Repository structure

```text
apache-webserver-rocky-linux/
├── README.md
├── installation.md
├── diagrams/
│   └── Architecture.png
└── screenshots/   # Add your own lab screenshots
```

## Deployment workflow

1. Update Rocky Linux and verify network connectivity.
2. Install Apache and enable its service.
3. Configure the firewall.
4. Create the website and configure permissions and SELinux.
5. Restart Apache and test the website.

Follow the [installation guide](installation.md) for commands, verification and troubleshooting.

## Verification

```bash
systemctl is-active httpd
systemctl is-enabled httpd
sudo firewall-cmd --list-all
curl -I http://localhost
hostname -I
```

Open `http://<server-ip>` from a browser that can reach the VM. Expected result: **Welcome to My Apache Web Server!**

## Project results

<!-- Upload your own screenshots before uncommenting these references.
![Apache service](screenshots/03-apache-service.png)
![Firewall configuration](screenshots/04-firewall.png)
![Website in browser](screenshots/08-website.png)
-->

## Learning outcomes

Linux package management, service lifecycle management, HTTP networking, firewall administration, file permissions, SELinux and basic web server troubleshooting.

## Future enhancements

- Configure Apache virtual hosts and HTTPS.
- Enable log monitoring and automate deployment with Ansible.

## Lab scope

This is an HTTP-only learning environment, not a production security baseline. Adapted from the supplied training lab; commands should be verified in your own VM.
