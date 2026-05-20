# WordPress Deployment & Containerized Monitoring with CI/CD Pipeline

This repository contains a fully automated infrastructure solution utilizing Docker Compose to orchestrate a WordPress web application, a MySQL database, and a custom containerized system monitoring service. It also includes a robust GitHub Actions CI/CD pipeline for automated smoke testing and secure image publishing.

---

## Architectural Overview

The infrastructure consists of three core services running inside an isolated Docker network:

1. **WordPress Service**: Running on a stable Apache/PHP framework, mapped to host port `8080`.
2. **Database Service (MySQL 8.0)**: An isolated relational database backend securely provisioned via environment properties.
3. **Monitoring Service**: A custom **Ubuntu 22.04** container executing scheduled shell scripts via an embedded `cron` daemon to track system metrics without relying on host-level `systemd`.

---

## Key Engineering Features

* **Strict Versioning Policy**: Avoids unstable `:latest` tags across all core components. Base images are pinned to explicit LTS releases (e.g., `ubuntu:22.04`), and custom artifacts are tracked using explicit release tags (`V0.1`).
* **Automated CI/CD Smoke Testing**: Every code push triggers a headless execution environment on GitHub Actions (`ubuntu-22.04`) to validate the Compose structure, stand up the application, verify actual HTTP status codes (`200`/`302`), and audit active cross-container database linkages.
* **Continuous Delivery**: Upon passing all structural validation gates, the pipeline securely logs into Docker Hub and pushes the updated monitoring image utilizing the release tag (`V0.1`).
* **Data Persistence**: Uses named volumes (`monitoring_logs`, `db_data`, `wp_data`) to decouple critical site data and operational diagnostic logs from volatile container runtimes.
* **Decoupled Secret Scoping**: System configurations and database authorization values are abstracted into an untracked local `.env` block protected via explicit project `.gitignore` rules.

---

## Directory Structural Layout

```text
devops-internship/
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions CI/CD pipeline configuration
├── scripts/
│   ├── script1.sh             # System monitoring script 1 (RAM usage check)
│   ├── script2.sh             # System monitoring script 2 (Disk space check)
│   └── script3.sh             # System monitoring script 3 (Service status check)
├── crontab                    # Task scheduler configuration for monitoring cronjobs
├── Dockerfile                 # Custom monitoring image recipe (Ubuntu base)
├── docker-compose.yml         # Services orchestrator (WordPress, MySQL, Monitoring)
├── .env.example               # Template for system environment variables
├── .gitignore                 # Files excluded from git tracking (hides local .env)
└── README.md                  # Project documentation and deployment guide
