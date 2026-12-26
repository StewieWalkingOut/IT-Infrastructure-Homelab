# 🐧 Linux & Infrastructure Home Lab Journey

A hands-on repository documenting my practical journey into Linux system administration, networking, security, and automation. Built alongside the **Linux Upskill Challenge** as practical preparation for an upcoming B.Sc./M.Sc. in Computer Science & Engineering (*Datateknik*) and entry-level roles in IT Operations, NOC, or Technical Support.

---

## 🖥️ Home Server & Lab Environment (⏳ Upcoming)

To bridge the gap between isolated exercises and real-world infrastructure, I am building and maintaining a dedicated **Home Server**. Everything learned and tested in these individual labs is progressively deployed and integrated into this environment:

* **Infrastructure Setup:** Running Ubuntu Server (LTS) as a headless host for self-hosted services and containerized workloads.
* **Practical Integration:** Applying server hardening (`ufw`, SSH key authentication, Fail2ban), reverse proxying, automated backups, and monitoring directly to live internal services.
* **Goal:** Simulate a real production-like environment to practice troubleshooting, uptime management, and infrastructure maintenance before entering the workforce.

---

## 🛠️ Core Skills & Tools Practiced

* **Operating Systems:** Ubuntu Server (24.04 LTS), Linux File Hierarchy, Process & Service Management (`systemd`)
* **Networking & Web:** Apache2 (Virtual Hosts), HTTP/HTTPS, DNS, Local Name Resolution (`/etc/hosts`), `curl`, `ss`
* **Security & Access Control:** SSH (Key-based authentication), Users/Groups, File Permissions (`chmod`/`chown`), Firewalls (`ufw`) *(In Progress)*
* **Automation & Version Control:** Bash Scripting, `cron`, Git & GitHub *(In Progress)*

---

## 📂 Lab Projects

Each project folder contains architecture diagrams, configuration files, verification screenshots, and troubleshooting logs.

| Project | Description | Key Technologies | Status |
| :--- | :--- | :--- | :--- |
| **[Apache2 Multi-Site Web Server](./linux-webserver-project)** | Configured a single Apache2 instance to route HTTP traffic to multiple independent domains using Name-Based Virtual Hosting and isolated logs. | `Ubuntu`, `Apache2`, `systemd`, `curl` | ✅ Completed |
| **Linux Server Hardening** *(Planned)* | Securing a public-facing Linux server by disabling root SSH login, enforcing key-based auth, configuring `ufw`, and blocking brute-force attacks with Fail2ban. | `SSH`, `UFW`, `Fail2ban`, `IAM` | ⏳ Upcoming |
| **Nginx Reverse Proxy & Docker** *(Planned)* | Deploying containerized web applications behind an Nginx reverse proxy with SSL/TLS encryption. | `Docker`, `Nginx`, `HTTPS` | ⏳ Upcoming |
| **Automated Health Monitoring** *(Planned)* | Writing a script to monitor system resources (CPU, RAM, disk) and HTTP status codes, triggering automated service restarts and alerts. | `Bash` / `Python`, `cron` | ⏳ Upcoming |

---

## 📈 Learning Roadmap & Progress

* [x] **Phase 1: Core Linux & CLI** — Navigation, permissions, package management (`apt`), text processing (`grep`, `awk`), and service management (`systemd`).
* [ ] **Phase 2: Networking & Security** — Port scanning, firewalls (`ufw`), SSH hardening, and log auditing (`/var/log`).
* [ ] **Phase 3: Scripting & Automation** — Bash/Python scripting for log parsing, backups, and scheduled tasks (`cron`/`systemd` timers).
* [ ] **Phase 4: Containers & Modern Infra** — Running multi-container setups with Docker and reverse proxying with Nginx.

---

## 📫 Contact & Links

* **GitHub:** [StewieWalkingOut](https://github.com)

