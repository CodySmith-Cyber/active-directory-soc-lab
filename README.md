# Active Directory SOC Lab

> **Honest labeling:** This is a personal home lab built and run on a single desktop PC for learning and portfolio purposes. It is not employer, production, or enterprise experience. All users, data, attacks, and incidents in this lab are fictional or simulated. Screenshots and write-ups are sanitized — no real credentials, personal files, or home-network addresses are included.

A safe, fully isolated Active Directory + SOC lab for practicing the work of an IAM / SOC / help desk analyst: build a Windows domain, join a workstation, ship logs to a SIEM, harden with Group Policy, detect a simulated attack, scan and patch vulnerabilities, and run a full joiner / mover / leaver lifecycle.

This lab completes the on-premises Active Directory phase (optional Phase 7) of the companion Entra ID lab: [iam-identity-lab](https://github.com/CodySmith-Cyber/iam-identity-lab).

**Author:** Cody Smith — CompTIA A+ certified, UMGC cybersecurity student, focus area Identity & Access Management (IAM), active Secret clearance.

**Fictional domain:** `lab.local` · **Lab subnet:** `10.10.10.0/24` on VirtualBox Internal Network `labnet`

---

## Safety First — Isolation Architecture

Safety is the headline design requirement, not an afterthought. This lab is designed so lab traffic cannot reach the host PC's home network, and the home network cannot reach the lab.

### Non-negotiable rules

1. **VirtualBox Internal Network only** for lab traffic
   - Network name: `labnet`
   - Subnet: `10.10.10.0/24` (fictional lab subnet, used consistently in all docs)
   - **NO Bridged networking — ever.**
   - **NO Host-Only networking for the lab network.** Internal Network means the VMs can talk to each other, but the host does not get an interface on `labnet` and there is no route from `labnet` to the home LAN.

2. **Internet is off by default**
   - Every VM has Adapter 2 set to NAT, **disabled by default**.
   - Adapter 2 is only enabled temporarily for patching / downloads, and **only** while Kali and any vulnerable VMs are powered off.
   - Adapter 2 is disabled again before any attack or detection exercise resumes.

3. **No bridges between the lab and real life**
   - No shared folders
   - No shared clipboard
   - No drag-and-drop
   - No port forwarding

4. **Fictional data only**
   - Fictional users only (see the exercises), no real people
   - No real credentials in any VM — never sign a lab VM into personal email, banking, school, or work accounts
   - No personal files copied into any VM

5. **No real malware**
   - No downloaded malware samples in this lab
   - Attacks are simulations: built-in tools, Atomic Red Team tests, and controlled failed-logon generation only

6. **Snapshots and power discipline**
   - Snapshot every VM before each exercise — revert instead of trying to clean a trashed VM
   - Resource caps on every VM (see sizing table below)
   - Vulnerable / attacker VMs stay **powered off** when not actively in use
   - Host Windows Defender and host firewall stay on; VirtualBox is kept updated

7. **Isolation is verified, not assumed**
   - Before any attack exercise, all five tests in [`docs/isolation-verification.md`](docs/isolation-verification.md) must pass and be documented.

### How isolation works, in one picture

```text
Home LAN  <router IP> / <host home IP> / phones, TVs, other devices
   ^
   |  NO route, NO bridge, NO shared adapter
   X
   |
Desktop host (Windows, VirtualBox)
   |
   +-- VirtualBox Internal Network: labnet  10.10.10.0/24
         |
         +-- DC01      10.10.10.10   Windows Server 2022 Eval — AD DS, DNS, DHCP
         +-- WAZUH01   10.10.10.20   Wazuh SIEM
         +-- WIN11-01  10.10.10.30   Windows 11 Eval client (DHCP from DC01)
         +-- KALI01    10.10.10.99   Kali Linux (attacker, off by default)

   Adapter 2 (NAT, DISABLED by default on every VM)
         - Enabled only for patching, only while KALI01 is off
```

---

## Virtual Machines

Sizing is tailored to the host PC used for this build (verified Dec 12, 2026): Intel Core i7-12700KF (12 cores / 20 threads, virtualization enabled), 32 GB RAM, Kingston NVMe SSD as C: with 301 GB free, and a **4.29 TB USB drive as D:**. D: is approved for ISO library storage, powered-off VM OVA exports / backups, and lab documentation backups — **live / running VM disks are never stored or run from D:.**

| VM | Role | OS | RAM | vCPU | Disk (dynamic cap) | IP on `labnet` |
|---|---|---|---:|---:|---:|---|
| DC01 | Domain Controller — AD DS, DNS, DHCP | Windows Server 2022 Evaluation | 4 GB | 4 | 60 GB | 10.10.10.10 (static) |
| WIN11-01 | Domain-joined workstation | Windows 11 Enterprise Evaluation | 8 GB | 4 | 80 GB | 10.10.10.30 (DHCP reservation / DHCP) |
| WAZUH01 | SIEM — log collection, alerting, dashboards | Wazuh (OVA) | 8 GB | 4 | 80 GB | 10.10.10.20 (static) |
| KALI01 | Attacker / tester — off by default | Kali Linux (VirtualBox image) | 4 GB | 2–4 | 40 GB | 10.10.10.99 (static) |
| **Total** | | | **24 GB if all on at once** | | **260 GB cap** | |

**RAM note — stagger when the host is tight:** 24 GB is the total if all four VMs run at the same time. The host itself needs RAM too. Normal running set is DC01 + WIN11-01 + WAZUH01 (20 GB). Power KALI01 on only for Exercise 3, and if the host feels tight, pause or shut down WIN11-01 while Kali runs. Never let the host start swapping — if it does, stop a VM, don't push through.

### Disk — why 301 GB free on C: is sufficient

Verified Dec 12, 2026: **C: has 301 GB free.** That is sufficient for this lab *with dynamic disks and snapshot discipline* — it would not be sufficient if the disks were pre-allocated.

- Total dynamic-disk caps: **260 GB** (60 + 80 + 80 + 40). That is a ceiling, not what is used on day one.
- **Expected actual use: ~130–160 GB** once all four VMs are installed and patched, because dynamically allocated disks only consume space for data actually written.
- Install ISOs / images: **~15–20 GB** — store them in the ISO library on **D:** (see Backup Routine below), not on C:. That removes the old "delete ISOs after install" pressure; keep them on D: for rebuilds.
- **Keep at least 50 GB host headroom on C: at all times.** If free space on C: approaches 50 GB, stop and clean up before continuing — a host that runs out of disk is the main way a VM lab can actually hurt the host PC.
- Snapshot discipline: snapshots consume real disk on C:. Keep only the named snapshot points in the build guide, prune / consolidate old snapshots after an exercise is documented, and delete snapshots you no longer need instead of letting chains grow.
- **Never use D: (USB) for live / running VM disks.** USB can disconnect mid-write and corrupt a virtual disk, and it is far slower than the NVMe C: drive. D: is for cold storage only: ISOs, powered-off exports, and document backups.

### Backup routine using D: (4.29 TB USB)

D:'s size makes it the lab's cold-storage and backup drive — used only while VMs are powered off for VM data.

Suggested layout:

```text
D:\desktop-soc-lab-backup\
  iso-library\          Server 2022, Win11 Eval, Wazuh OVA, Kali image (~15–20 GB)
  exports\              Powered-off OVA exports, dated: 2026-12-xx-DC01\, etc.
  docs\                 Copy of this repo / lab documentation and evidence notes
```

Routine:

1. **After the build passes isolation verification:** shut down all VMs cleanly, then in VirtualBox use File → Export Appliance to export each VM as an OVA to `D:\desktop-soc-lab-backup\exports\<date>-<vm>\`. Exports are only taken from powered-off VMs.
2. **After each exercise:** copy the updated lab documentation (and sanitized evidence notes) to `D:\desktop-soc-lab-backup\docs\`. Keep screenshots intended for GitHub sanitized before they leave the lab folder.
3. **Monthly / before a risky exercise:** repeat the OVA export with a new date folder. Keep the two most recent exports per VM; delete older exports to keep D: tidy (with 4.29 TB there is no urgency, but dated discipline prevents confusion about which export is current).
4. **Restore test note:** an export only counts as a backup once you know the process — to restore, import the OVA on C:, re-apply the Phase 3 network settings check (Adapter 1 = Internal Network `labnet`, Adapter 2 disabled), and re-run isolation verification before use.
5. Never run a VM directly from D:, and never point a VM's disk setting at a file on D: to "save C: space" — copy / import it back to C: first.

---

## Skills Demonstrated

- Virtualization and network isolation (VirtualBox Internal Networks, NAT control, snapshot management)
- Windows Server administration: Active Directory Domain Services, DNS, DHCP, organizational units, users and groups
- Group Policy hardening (password / lockout policy, SMBv1 disable, USB restrictions, audit policy)
- Endpoint telemetry: Wazuh agent deployment, Sysmon installation and configuration
- SIEM use: log review, alert triage, dashboarding, detection of brute-force authentication activity
- Vulnerability management: Nessus Essentials scanning, remediation, rescanning to verify fixes
- Identity lifecycle: joiner / mover / leaver processes in Active Directory, tied conceptually to Microsoft Entra ID / Cloud Sync
- Incident documentation using a consistent incident report template
- Technical writing: build guide, verification checklist, exercise write-ups, and interview talking points

## Repository Layout

```text
active-directory-soc-lab/
  README.md
  docs/
    build-guide.md               Step-by-step build, in order
    build-log-2026-12-13.md      Session log: Phases 5–6 completed (Win11 client + Wazuh SIEM)
    isolation-verification.md    The 5 isolation tests — must pass before any attack exercise
    exercises.md                 5 employer-facing exercises with evidence checklists
    interview-talking-points.md  30-second pitch and likely Q&A
  templates/
    incident-report-template.md  Reusable incident report for Exercise 3 and beyond
```

## Build Order

1. Follow [`docs/build-guide.md`](docs/build-guide.md) end to end.
2. Complete and document [`docs/isolation-verification.md`](docs/isolation-verification.md).
3. Work the exercises in [`docs/exercises.md`](docs/exercises.md) in order, capturing the listed evidence for each.
4. Use [`docs/interview-talking-points.md`](docs/interview-talking-points.md) to prepare to talk about it.

## Companion Projects

- **iam-identity-lab** — Microsoft Entra ID: fictional users/groups, RBAC, MFA + Conditional Access, joiner/mover/leaver, access reviews, audit-log review (Phases 0–6 complete)
- **home-network-security-lab** — repurposed laptop running Ubuntu Server + Docker: AdGuard Home, Suricata in detect-only mode, WireGuard
- **help-desk-troubleshooting-labs** and **cybersecurity-grc-portfolio** — see GitHub profile: github.com/CodySmith-Cyber
