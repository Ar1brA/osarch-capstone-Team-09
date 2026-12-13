# OS Architecture Capstone — Adilet Law Partners (Variant 7)

## Team Information
Team Name:** Team-09
Client:** Variant 7 — Adilet Law Partners (Senior Partner: Askar N.)
Staff Profile:** 10 people (6 lawyers, 2 assistants, 1 office manager, 1 senior partner)
Members & Roles:**
  Arman Ibrayev:  Linux Server architecture, Bash automation (onboarding, inventory, scheduled backup/cleanup), network configuration, and server-side runbooks.
  Mikhail Martsinovskiy:  Windows 11 workstation architecture, BitLocker disk encryption, Group Policy/Security baselines (USB blocking & password policy), PowerShell automation, and client-side runbooks.
  Shared Responsibilities:* Architecture design (`docs/`), Architecture Decision Records (`decisions.md`), cross-testing runbooks, and `BUILD-LOG.md` maintenance.

## Client Requirements & Identified Gap
  Core Request:** Laptops frequently travel to court; one was lost last year with sensitive client case files. The client requires full disk encryption if a device is stolen, a strict password policy, and a complete block on   external USB storage devices to prevent malware infection from client-provided drives.
  Special Deliverables:** Disk encryption on the Windows node, enforced password policy, USB storage restriction, and a specific runbook for handling a lost/stolen laptop.
  Identified Gap (Client Omission):** The client focused purely on physical laptop loss and USB malware, completely overlooking **centralized data backup and secure remote file synchronization** (if a laptop is lost or destroyed, how do lawyers recover their active court documents without relying on banned USB drives?) as well as remote wipe / account lockout mechanisms. This is addressed in our architecture and `docs/decisions.md`.

## Shell Selection Rationale *(To be expanded in Milestone 2)*
PowerShell:** Used on the Windows 11 staff node for native management of local users/groups, NTFS permissions, BitLocker status verification, Registry/GPO USB mass-storage restrictions, and hardware inventory via CIM/WMI.
Bash:** Used on the Ubuntu Server node for POSIX user/group provisioning, Samba/SFTP share directory permissions, `cron`/`systemd` scheduled backups and log rotation, and server hardware inventory.

## Repository Structure
 `docs/` — Network architecture diagram, hardware standards (KZT), and Architecture Decision Records (ADRs).
 `scripts/bash/` & `scripts/powershell/` — Automation scripts for onboarding, inventory, and scheduled jobs.
 `runbooks/` — Step-by-step incident response guides (including the Lost Laptop runbook).
 `evidence/` — Deployment walkthrough and verification screenshots.

## AI Usage Declaration
In accordance with course policy, AI tools were utilized as follows:
 `README.md`, `docs/architecture.md`, `docs/decisions.md` — Gemini was used to structure initial Markdown templates, format ASCII network diagrams, and refine English technical terminology. All architectural choices, network addressing, cost calculations, and client gap analyses were reviewed, adapted, and verified by Arman Ibrayev and Mikhail Martsinovskiy.
