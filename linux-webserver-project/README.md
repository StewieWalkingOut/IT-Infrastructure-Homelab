Hands-on Apache virtual host setup on Ubuntu – config and troubleshooting.

# Apache2 Web Server Setup (Ubuntu)

Deployment, service management, custom content configuration, and log inspection of an Apache2 (`httpd`) web server on Ubuntu, completed as part of Day 7 of the [Linux Upskill Challenge](https://linuxupskillchallenge.org).

## Goal
Install and configure an Apache2 web server, verify service lifecycle controls via `systemd`, deploy custom HTML content, and inspect HTTP access logs.

## Prerequisites
* Ubuntu Server (Local Server,VM)
* `sudo` privileges
* Inbound HTTP traffic allowed on **Port 80**

## Repository Structure
* `web/index.html` – Copy of the custom webpage deployed to `/var/www/html/index.html`
* `screenshots/` – Verification screenshots of `systemctl status apache2`, live browser output, and access logs
* `notes.md` – Detailed learning notes, Linux directory breakdown, and troubleshooting log

## Implementation Steps

### 1. Installation & Network Verification
Updated package lists, installed Apache2, and retrieved the server's IP address to confirm the default landing page loaded over HTTP:
```bash
sudo apt update
sudo apt install apache2
ip a
```
*Verified by browsing to `http://<server-ip>`.*

### 2. Service Management (`systemd`)
Tested stopping, starting, and checking the status of the Apache background daemon (`httpd`):
```bash
sudo systemctl stop apache2      # Verified webpage became unreachable
sudo systemctl start apache2     # Restored web service
systemctl status apache2         # Confirmed active (running) state
```

### 3. Configuration & Custom Content Deployment
Inspected the main configuration file (`/etc/apache2/apache2.conf`) and the active site definition (`/etc/apache2/sites-enabled/000-default.conf`) to locate the `DocumentRoot` (`/var/www/html`).

Replaced the default landing page with custom content using Vim:
```bash
sudo vim /var/www/html/index.html
```

### 4. Log Inspection
Verified incoming HTTP requests and visitor IP addresses in the Apache access logs:
```bash
less /var/log/apache2/access.log
```

## Verification & Proof
`screenshots/`
![Apache Service Status](screenshots/apache-status.png)

