## ADR-001: Endpoint Full Disk Encryption (Addressing Lost Laptop Risk)
* **Status:** Accepted
* **Context:** Adilet Law Partners' lawyers frequently carry laptops to court hearings. One laptop was lost last year with unencrypted client case files. The client requires that data on a lost or stolen device be completely unreadable.
* **Options Considered:**
  1. **BitLocker Drive Encryption (Built into Windows 11 Pro):** Native OS-level full-volume encryption using AES-128/256 with TPM 2.0 / startup PIN and recovery key escrow.
  2. **VeraCrypt (Open-Source Third-Party Encryption):** Free cross-platform disk encryption tool.
  3. **Password-protected ZIP/7z archives per case:** Manual file-level encryption by lawyers.
* **Chosen Option:** **BitLocker Drive Encryption (Windows 11 Pro)** with recovery keys backed up to the IT admin vault (and Windows 11 Pro OS license standard).
* **Why:** BitLocker operates transparently at the block level without requiring lawyers to manually encrypt/decrypt files before court (eliminating human error). Unlike VeraCrypt, it integrates natively with Windows updates, TPM, and PowerShell (`Get-BitLockerVolume`) for automated compliance auditing.
* **Cost:**
  * Software license: **0 KZT** additional cost when procured pre-installed on business laptops with Windows 11 Pro (upgrade from Home to Pro is ~85,000–95,000 KZT per device if needed, included in our Hardware Standard).
  * Operational overhead: Low (one-time setup + storing 48-digit recovery key in admin records).

---

## ADR-002: Blocking Unauthorized USB Mass Storage Devices
* **Status:** Accepted
* **Context:** Clients frequently bring documents on personal USB flash drives, posing a severe malware/ransomware risk to the firm's internal network. The client requested a strict ban on USB storage sticks while keeping USB mice, keyboards, and printers functional.
* **Options Considered:**
  1. **Windows Local Group Policy / Registry (`USBSTOR` service disable + Removable Storage Access deny):** Native Windows policy blocking USB Mass Storage class drivers while permitting HID (mice/keyboards) and printer classes.
  2. **Physical USB Port Locks / Epoxy:** Physically blocking USB-A/USB-C ports.
  3. **Third-Party Endpoint DLP Suite (e.g., Kaspersky Endpoint Security / ManageEngine Device Control):** Commercial agent-based device control.
* **Chosen Option:** **Windows Local Group Policy & Registry Enforcement (`Deny_All` on Removable Disks + `USBSTOR` Start=4)**.
* **Why:** Physical locks prevent lawyers from using docking stations, external keyboards, or presentation clickers in court. Commercial DLP suites introduce recurring per-seat licensing fees unnecessary for a 10-person firm. Native Windows Policy selectively blocks only storage volumes (`WPD` and `USBSTOR`) and can be enforced and verified via PowerShell scripts.
* **Cost:**
  * Software/Hardware cost: **0 KZT** (native Windows 11 Pro capability).

---

## ADR-003: Centralized File Server & Automated Nightly Backups (Resolving the Client's Unmentioned Gap)
* **Status:** Accepted
* **Context:** *Client Gap Identified:* The client asked to block USB sticks and encrypt laptops, but failed to specify how lawyers should safely receive files from clients or recover their work if a laptop is lost, stolen, or broken. If USB drives are banned and data only lives locally on encrypted laptops, losing a laptop still means permanently losing the case files.
* **Options Considered:**
  1. **On-Premises Ubuntu File Server (Samba SMB3) + Automated Nightly `rsync` Backup:** Internal server hosting a centralized `Cases/` share (accessed over encrypted SMB3) with scheduled nightly incremental backups and a dedicated `Client-Drop/` intake workflow (scanned before access).
  2. **Public Cloud Storage (Google Drive / Dropbox):** Syncing client files to third-party consumer cloud servers.
  3. **Local External Hard Drives:** Backing up laptops onto external USB drives (contradicts the USB storage ban).
* **Chosen Option:** **On-Premises Ubuntu Server (`adilet-srv01`) with Encrypted SMB3 Shares & Automated Nightly Backups.**
* **Why:** Legal confidentiality rules strongly favor keeping sensitive litigation documents under the firm's direct physical and jurisdictional control rather than on foreign public cloud servers. Replacing USB transfers with a central server share solves the file-exchange workflow while ensuring that even if a laptop is lost at court, zero case data is lost.
* **Cost:**
  * Server OS & Backup Software (`Ubuntu Server`, `Samba`, `rsync`, `cron`): **0 KZT** (open-source).
  * Hardware cost: Included in the single office server/workstation budget (~350,000–450,000 KZT one-time hardware purchase, detailed in `docs/hardware-standard.md`).
