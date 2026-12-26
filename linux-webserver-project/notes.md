# Day 7 Notes – Apache2, Services & Linux Directory Structure

## Key Concepts Learned

### 1. How Linux Organizes Configuration (`/etc`)
* Explored `/etc/apache2/` and learned how Linux services split configurations into modular files rather than one massive file.
* Inside `/etc/apache2/apache2.conf`, the directive `IncludeOptional conf-enabled/*.conf` tells Apache to merge smaller configuration files at startup.
* Found that `/etc/apache2/sites-enabled/000-default.conf` controls the active site and defines `DocumentRoot /var/www/html`, which tells Apache where to look for web files.

### 2. Managing Daemons with `systemd`
* Learned that web servers run as background services (daemons) that stay active even when no user is logged into SSH.
* Practiced using `systemctl stop`, `systemctl start`, and `systemctl status` to control the service and verify downtime vs. uptime.

### 3. Log Monitoring (`/var/log`)
* Inspected `/var/log/apache2/access.log` and saw real-time records of my own browser requests (including my client IP, timestamp, HTTP `GET` request, and `200 OK` status code).
* Checked `/var/log/apache2/error.log` to confirm no server-side errors occurred.

### 4. Security Awareness
* Exposing port 80 increases the server's attack surface alongside SSH on port 22. Keeping packages updated via `sudo apt update && sudo apt upgrade` is essential for patching vulnerabilities.

## Troubleshooting Log

* **Issue:** Encountered `E212: Can't open file for writing` in Vim when attempting to edit `/var/www/html/index.html`.
  * **Cause:** Files inside `/var/www/html/` are owned by `root`, and I opened Vim without elevated privileges.
  * **Fix:** Re-opened the file using `sudo vim /var/www/html/index.html` and cleared the default HTML using Vim's `dG` command before adding my test line.

* **Issue:** Virtual host routing conflict during extended practice (`000-default.conf`).
  * **Cause:** Apache's default site configuration intercepted incoming requests before custom virtual hosts, and the target `DocumentRoot` directory had not been created yet.
  * **Fix:** Created the missing `DocumentRoot` directory, disabled the default site with `sudo a2dissite 000-default.conf`, and mapped test domains locally in `/etc/hosts`.
