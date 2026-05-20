# Docker Monitoring and WordPress Deployment

This project implements a lightweight infrastructure setup using Docker Compose. It encapsulates automated system monitoring scripts into a localized container and spins up a full-featured WordPress CMS alongside a secure MySQL backend database.

## System Architecture

The environment consists of three interconnected services managed dynamically via a single orchestration file:

* **Monitoring Service**: An isolated Ubuntu environment that uses `cron` to execute custom system health monitoring scripts at designated intervals.
* **Database Service (MySQL)**: A secure relational database core configured explicitly to host the WordPress schema.
* **WordPress Service**: The frontend Content Management System utilizing an Apache web server framework.

---

## Technical Features & Compliance

* **Process Management Alternative**: Replaced standard host-level `systemd` processes with a containerized internal `cron` scheduling daemon.
* **Data Persistence**: Leverages Docker **Named Volumes** to guarantee critical data blocks (script output logs, active live-site source files, and database memory states) persist on the host filesystem independently of container lifecycle events (`docker compose down`).
* **Resiliency Configuration**: Implements aggressive restart policies (`restart: unless-stopped`) on structural service definitions to guarantee high-availability and automatic crash-recovery operations.
* **Decoupled Secret Scoping**: System credentials, runtime passwords, and target configurations are securely extracted from application syntax into isolated local environment resource states.

---

## Project Structural Layout

```text
Docker-monitoring/
├── scripts/
│   ├── disk_monitor.sh
│   ├── ram_monitor.sh
│   └── log_watcher.sh
├── crontab
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
