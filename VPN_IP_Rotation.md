
# VPN IP Rotation — Backend & Infrastructure Automation

## Project Overview

A Python-based backend designed to automate DNS record updates when VPN server IP addresses change, with an emphasis on operational safety, validation, and recoverability.

## My Role

Independent developer and project owner, responsible for architecture, implementation, testing, and infrastructure integration.

## Engineering Contributions

- Developed a lightweight HTTP API using the Python standard library, without third-party runtime dependencies.
- Implemented DNS record management through an external provider API, including preflight checks, dry-run, and CLI-based apply and rollback operations.
- Developed asynchronous candidate IP connectivity checks.
- Designed a two-step confirmation mechanism for potentially disruptive changes.
- Implemented strict input validation, fail-closed behavior, and safeguards against unintended production operations.
- Built an automated test suite covering backend behavior, input validation, failure scenarios, and regression testing.

## Validation and Current Status

- Preflight, dry-run, and candidate IP connectivity checks have been validated on a Linux VPS.
- The local test suite passed 450+ automated tests as of December 2026.
- Additional HTTP Apply safety mechanisms have been implemented and tested locally but have not been deployed to production.
- Automated HTTP Apply remains intentionally disabled.

The backend manages DNS records rather than directly modifying VPN server network settings.

## Technology Stack

- **Backend:** Python 3.10, HTTP API, standard library
- **Data storage:** SQLite
- **Integrations:** DNS provider API, n8n
- **Infrastructure:** Linux VPS, systemd
- **Testing:** pytest, unittest, regression tests
- **Version control:** Git, GitHub

## Repository and Confidentiality

The source repository is private. This case study describes the engineering approach without exposing infrastructure configurations, credentials, or sensitive network details.
