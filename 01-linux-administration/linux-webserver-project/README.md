<<<<<<< HEAD:01-linux-administration/linux-webserver-project/README.md
Hands-on Apache virtual host setup on Ubuntu – config and troubleshooting.

# Apache2 Multi-Site Virtual Host Setup (Ubuntu)

Deployment and configuration of a single Apache2 (`httpd`) web server hosting multiple independent websites (`site1.se` and `site2.test`) via Name-Based Virtual Hosting on Ubuntu 24.04. Built as part of Day 7 of the [Linux Upskill Challenge](https://linuxupskillchallenge.org).

## Goal
Configure one Apache2 instance listening on Port 80 to route HTTP traffic to two separate `DocumentRoot` directories based on the requested domain name, with isolated access/error logs and local DNS resolution.

## How It Works (Architecture)
Both websites share the same server IP address and Port `80`. Apache inspects the HTTP `Host` header on incoming requests and routes them to the matching Virtual Host configuration:

```text
Client Request (Port 80)
       │
       ├── Host: site1.com / www.site1.com   ──► site1.conf ──► /var/www/site1/index.html
       │
       └── Host: site2.com / www.site2.com ──► site2.conf ──► /var/www/site2/index.html
```

## Prerequisites
* Ubuntu 24.04 LTS (VirtualBox VM / VPS)
* `sudo` privileges
* Inbound HTTP traffic allowed on **Port 80**

## Repository Structure
* `config/` – Apache Virtual Host configurations (`site1.conf`, `site2.conf`)
* `web/` – HTML document root files (`site1/index.html`, `site2/index.html`)
* `screenshots/` – Verification proof of service status, HTTP routing, and logs
* `notes.md` – Detailed learning reflections, Linux directory breakdown, and troubleshooting log

## Implementation Steps

### 1. Installation & Service Verification
Installed Apache2 and verified daemon lifecycle management via `systemd`:
```bash
sudo apt update && sudo apt install -y apache2
sudo systemctl stop apache2      # Verified downtime
sudo systemctl start apache2     # Restored service
systemctl status apache2         # Confirmed active (running)
```

### 2. Document Roots & Permissions
Created isolated web directories for each site and assigned ownership to the Apache service user (`www-data`):
```bash
sudo mkdir -p /var/www/site1 /var/www/site2
sudo chown -R www-data:www-data /var/www/site1 /var/www/site2
```

### 3. Virtual Host Configuration
Created `site1.conf` and `site2.conf` in `/etc/apache2/sites-available/`, disabled the default site, and enabled both custom Virtual Hosts:
```bash
sudo a2dissite 000-default.conf
sudo a2ensite site1.conf site2.conf
sudo apache2ctl configtest       # Verified: Syntax OK
sudo systemctl reload apache2
```

### 4. Local Name Resolution (`/etc/hosts`)
Mapped both root domains and `www` aliases locally to route traffic to the server:
```text
127.0.0.1   site1.com www.site1.com site2.com www.site2.com
```

## Verification & Results
Tested both domains via `curl` to confirm isolated content routing:
```bash
\$ curl http://site1.com
Hello from sajt1

\$ curl http://site2.com
Hello from site2
```
## Verification & Proof
`screenshots/`
![Apache Service Status](screenshots/apache-status.png)

=======
Hands-on Apache virtual host setup on Ubuntu – config and troubleshooting.

# Apache2 Multi-Site Virtual Host Setup (Ubuntu)

Deployment and configuration of a single Apache2 (`httpd`) web server hosting multiple independent websites (`site1.com` and `site2.test`) via Name-Based Virtual Hosting on Ubuntu 24.04. Built as part of Day 7 of the [Linux Upskill Challenge](https://linuxupskillchallenge.org).

## Goal
Configure one Apache2 instance listening on Port 80 to route HTTP traffic to two separate `DocumentRoot` directories based on the requested domain name, with isolated access/error logs and local DNS resolution.

## How It Works (Architecture)
Both websites share the same server IP address and Port `80`. Apache inspects the HTTP `Host` header on incoming requests and routes them to the matching Virtual Host configuration:

```text
Client Request (Port 80)
       │
       ├── Host: site1.com / www.site1.com   ──► site1.conf ──► /var/www/site1/index.html
       │
       └── Host: site2.com / www.site2.com ──► site2.conf ──► /var/www/site2/index.html
```

## Prerequisites
* Ubuntu 24.04 LTS (VirtualBox VM / VPS)
* `sudo` privileges
* Inbound HTTP traffic allowed on **Port 80**

## Repository Structure
* `config/` – Apache Virtual Host configurations (`site1.conf`, `site2.conf`)
* `web/` – HTML document root files (`site1/index.html`, `site2/index.html`)
* `screenshots/` – Verification proof of service status, HTTP routing, and logs
* `notes.md` – Detailed learning reflections, Linux directory breakdown, and troubleshooting log

## Implementation Steps

### 1. Installation & Service Verification
Installed Apache2 and verified daemon lifecycle management via `systemd`:
```bash
sudo apt update && sudo apt install -y apache2
sudo systemctl stop apache2      # Verified downtime
sudo systemctl start apache2     # Restored service
systemctl status apache2         # Confirmed active (running)
```

### 2. Document Roots & Permissions
Created isolated web directories for each site and assigned ownership to the Apache service user (`www-data`):
```bash
sudo mkdir -p /var/www/site1 /var/www/site2
sudo chown -R www-data:www-data /var/www/site1 /var/www/site2
```

### 3. Virtual Host Configuration
Created `site1.conf` and `site2.conf` in `/etc/apache2/sites-available/`, disabled the default site, and enabled both custom Virtual Hosts:
```bash
sudo a2dissite 000-default.conf
sudo a2ensite site1.conf site2.conf
sudo apache2ctl configtest       # Verified: Syntax OK
sudo systemctl reload apache2
```

### 4. Local Name Resolution (`/etc/hosts`)
Mapped both root domains and `www` aliases locally to route traffic to the server:
```text
127.0.0.1   site1.com www.site1.com site2.com www.site2.com
```

## Verification & Results
Tested both domains via `curl` to confirm isolated content routing:
```bash
\$ curl http://site1.com
Hello from site1

\$ curl http://site2.com
Hello from site2
```

## Real-World Use Cases
This lab mirrors daily tasks in Junior Systems Administration, Web Hosting, and IT Operations:

* **Multi-Tenant Hosting & Cost Optimization:** Consolidating multiple company websites or internal portals onto a single Linux server IP using Name-Based Virtual Hosting (`ServerName` / `ServerAlias`) instead of provisioning separate servers for each domain.
* **Pre-Production Staging & DNS Testing:** Overriding public DNS via `/etc/hosts` to safely preview and test website updates on a staging server before pointing live customer DNS records to it.
* **Zero-Downtime Configuration & Incident Response:** Validating syntax changes with `apache2ctl configtest` and applying `systemctl reload` instead of restarting, ensuring a broken config on one site does not take down other live sites on the same host.
* **Isolated Log Auditing:** Separating `access.log` and `error.log` per Virtual Host so support engineers can quickly isolate traffic spikes, `404` errors, or application crashes to a specific website.

## Troubleshooting Highlights
*(See [notes.md](notes.md) for the full troubleshooting log and Day 7 reflections).*


## Verification & Proof
`screenshots/`
![Apache Service Status](screenshots/apache2-status.png)
![Curl test results](screenshots/curl-site1site2.png)


>>>>>>> bd7b2f32d393884a796774e72e679d5f0e7a997d:linux-webserver-project/README.md
