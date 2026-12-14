# Build Guide — Active Directory SOC Lab

Build in order. Do not skip Phase 4 (isolation verification) — no attack exercise happens until it passes.

**Host used in this guide (verified Dec 12, 2026):** Windows desktop, Intel Core i7-12700KF (12 cores / 20 threads), virtualization **Enabled**, 32 GB RAM, Kingston NVMe SSD as C: with **301 GB free**, D: is a **4.29 TB USB drive** — approved for ISO library storage, powered-off VM OVA exports / backups, and lab documentation backups only, **never for live / running VM disks**.

**Fictional domain used consistently in every doc:** `lab.local`
**Lab subnet:** `10.10.10.0/24` on VirtualBox Internal Network `labnet`

---

## Phase 0 — Check space and prep the host

### 0.1 Verify C: free space

1. Open File Explorer → This PC and note free space on C:.
2. Verified value for this build: **301 GB free on C:** (Dec 12, 2026).

**Why 301 GB is sufficient:** the four VM disks have dynamic caps totaling **260 GB** (60 + 80 + 80 + 40), but dynamically allocated disks only use space for data actually written. Expected actual use is **~130–160 GB** after install and patching. Install ISOs (**~15–20 GB**) live in the ISO library on **D:**, not on C:, so they do not eat into that 301 GB. That leaves comfortable margin — *if* you follow the discipline below.

### 0.2 Disk discipline (read before creating any VM)

- [ ] **Keep at least 50 GB free on C: at all times.** Check before each new VM, snapshot, or patch run.
- [ ] Store all **live** VMs in one folder on C:, e.g. `C:\VMs\desktop-soc-lab\`.
- [ ] **Never store or run a live VM disk from D:** — D: is a 4.29 TB USB drive on this host. A disconnect mid-write can corrupt a virtual disk, and USB is far slower than the NVMe C: drive.
- [ ] D: **is** approved for cold storage only: ISO library, **powered-off** VM OVA exports / backups, and lab documentation backups (see Phase 11).
- [ ] Always choose **Dynamically allocated** storage when creating a disk. Never pre-allocate / fixed size.
- [ ] Snapshots use real disk on C:. Keep only the snapshot points named in this guide, and **prune / consolidate** snapshots after each exercise is documented.
- [ ] ISOs do not need to be deleted after install — move / keep them in `D:\desktop-soc-lab-backup\iso-library\` for rebuilds. Only delete a C: copy if you temporarily downloaded one there.

### 0.3 Host safety prep

- [ ] Windows fully updated on the host; Windows Defender and host firewall **on**.
- [ ] Confirm virtualization: Task Manager → Performance → CPU shows **Virtualization: Enabled** (verified on this host).
- [ ] Close heavy host apps while running 3–4 VMs. Normal running set is DC01 + WIN11-01 + WAZUH01; add KALI01 only for Exercise 3, and stagger / pause a VM if the host RAM gets tight.
- [ ] Decide now: no lab VM will ever be signed into a real personal, school, or work account.

---

## Phase 1 — Install VirtualBox

1. Go to the **official VirtualBox download page** (virtualbox.org — type the address yourself; do not use third-party download sites).
2. Download and install:
   - VirtualBox for Windows hosts
   - The matching **Oracle VM VirtualBox Extension Pack** (same version number)
3. Install VirtualBox with default options. Reboot if prompted.
4. Install the Extension Pack: File → Tools / Preferences → Extensions → add the downloaded pack.
5. Record the VirtualBox version in your build notes / screenshot for the portfolio.

> Only download VirtualBox, ISOs, and OVAs from the official vendor pages named in Phase 2. If a download page looks like an ad farm, you are on the wrong site — stop.

---

## Phase 2 — Download install media (official sources only)

Download these from their **official download pages**. URLs change over time, so this guide names the source rather than inventing a direct link — navigate from the vendor's home page / evaluation center.

| Media | Official source | Notes |
|---|---|---|
| Windows Server 2022 Evaluation ISO | Microsoft Evaluation Center — Windows Server 2022 evaluation download page | Free evaluation, time-limited; choose the ISO, English (US) |
| Windows 11 Enterprise Evaluation ISO | Microsoft Evaluation Center — Windows 11 Enterprise evaluation download page | Free evaluation, time-limited; choose the ISO |
| Wazuh OVA | Wazuh official documentation / download page — virtual machine (OVA) option | Imported as an appliance in Phase 6 |
| Kali Linux VirtualBox image | Kali Linux official download page — virtual machines / VirtualBox image | Pre-built VM image; do not use torrent or mirror sites |

- [ ] All four downloads complete (~15–20 GB total)
- [ ] Files saved to the ISO library on D:: `D:\desktop-soc-lab-backup\iso-library\` — not on C:. VirtualBox can attach an ISO from D: for installation; the VM's own disk stays on C:. Do not run a VM disk from D:.
- [ ] If a vendor page offers a checksum / hash, verify the download against it and note that you did — good evidence for the portfolio

---

## Phase 3 — Create the VMs with safe network settings

**Apply these network and sharing settings to EVERY VM, every time. This is the safety core of the lab.**

For each VM in VirtualBox → Settings:

- **Network → Adapter 1:** Enable, Attached to: **Internal Network**, Name: `labnet`
- **Network → Adapter 2:** Attached to: **NAT**, but **uncheck / disable "Cable Connected"** (or disable the adapter) — it stays disabled by default and is only enabled for patching with KALI01 off
- **Network → Adapter 3 and 4:** Disabled
- **Never** select Bridged Adapter for any lab VM. **Never** use Host-Only for `labnet`.
- **General → Advanced:** Shared Clipboard: **Disabled**. Drag'n'Drop: **Disabled**.
- **Shared Folders:** None. Remove any default entry if present.
- **USB / other passthrough:** Leave at defaults; do not pass personal devices into lab VMs.

### Static IP plan — `labnet` 10.10.10.0/24

| Hostname | Role | IP | Subnet mask | Gateway | DNS |
|---|---|---|---|---|---|
| DC01 | Domain Controller, DNS, DHCP | 10.10.10.10 | 255.255.255.0 | *(none — leave blank)* | 10.10.10.10 (itself) |
| WAZUH01 | Wazuh SIEM | 10.10.10.20 | 255.255.255.0 | *(none)* | 10.10.10.10 |
| WIN11-01 | Domain workstation | 10.10.10.30 via DHCP from DC01 | (from DHCP) | (from DHCP, none expected) | 10.10.10.10 (via DHCP) |
| KALI01 | Attacker | 10.10.10.99 | 255.255.255.0 | *(none)* | 10.10.10.10 |

> No gateway on `labnet` is intentional. There is nowhere for lab traffic to route *to* outside the lab — that is the point.

### VM creation specs

Create each VM with the sizing below. Storage: **VDI, Dynamically allocated**, stored under `C:\VMs\desktop-soc-lab\<VM name>\`.

| VM | RAM | vCPU | Disk cap | Install source |
|---|---:|---:|---:|---|
| DC01 | 4 GB | 4 | 60 GB | Server 2022 Eval ISO |
| WIN11-01 | 8 GB | 4 | 80 GB | Windows 11 Enterprise Eval ISO |
| WAZUH01 | 8 GB | 4 | 80 GB | Wazuh OVA (import instead of ISO install) |
| KALI01 | 4 GB | 2–4 | 40 GB | Kali VirtualBox image (import) |

- [ ] **Snapshot point S0:** After each VM is created (before first install / import completes, where practical), note its settings with a screenshot of the Network tab showing Adapter 1 = Internal Network `labnet` and Adapter 2 disabled. This screenshot is portfolio evidence of the safe design.

---

## Phase 4 — Install and promote the Domain Controller (DC01)

1. Start DC01 with Adapter 2 still **disabled** — Server installs fine with no internet.
2. Install Windows Server 2022 Evaluation — choose the **Desktop Experience** edition.
3. Set a strong, **lab-only** Administrator password. Store it in your password manager as a lab-only entry. Never reuse a real password here.
4. Rename the computer to `DC01` and reboot.
5. Set the static IP per the plan above: `10.10.10.10 / 24`, no gateway, DNS `10.10.10.10`.
6. Open Server Manager → Add Roles and Features:
   - Install **Active Directory Domain Services (AD DS)**
   - Install **DNS Server** (normally offered with AD DS)
   - Install **DHCP Server**
   - Accept the required features; do not add unrelated roles
7. Promote to a domain controller:
   - Deployment: **Add a new forest**
   - Root domain name: **`lab.local`**
   - Set a Directory Services Restore Mode (DSRM) password — lab-only, stored with the lab admin password entry
   - Accept DNS defaults, let the wizard run prerequisite checks, install, and reboot
8. After reboot, sign in as `LAB\Administrator` (or `Administrator@lab.local`).
9. Authorize and configure DHCP:
   - Server Manager → DHCP → complete DHCP configuration (authorize in AD)
   - New Scope: `LabNet`, range `10.10.10.100–10.10.10.199`, mask `/24`
   - Scope option: DNS server `10.10.10.10`. No router / gateway option — intentional.
   - *Note on WIN11-01's address:* the build plan lists WIN11-01 at 10.10.10.30 via DHCP from DC01. To make that repeatable, either create a DHCP **reservation** for WIN11-01's `labnet` MAC address at 10.10.10.30 (add 10.10.10.30 to an exclusion / use a small reservation range outside the main scope), or document the actual DHCP address it receives and update your notes. Do not hand-edit a second static address that conflicts with the scope.
10. Create the starter AD structure (fictional only — expanded in Exercise 5):
    - OUs: `Lab Users`, `Lab Workstations`, `Lab Servers`, `Disabled Accounts`
    - Security groups: `IT-Admins`, `Help-Desk`, `Standard-Users`
    - Do **not** create accounts for real people. Fictional lab users come in Exercise 5.
11. Run Windows Update later via the patching procedure (Phase 8) — not now, with Adapter 2 still off.

- [ ] **Snapshot point S1 — DC01:** Name it `S1-DC-promoted-clean`. Shut DC01 down cleanly first for a consistent snapshot.

---

## Phase 5 — Build and join the Windows 11 client (WIN11-01)

1. Start WIN11-01 with Adapter 2 **disabled**.
2. Install Windows 11 Enterprise Evaluation. For local / lab setup, use the offline / limited-setup path the installer offers if you are prompted to sign in with a Microsoft account — **do not sign in with a real Microsoft account.** Create a local account named e.g. `labadmin-local` with a lab-only password.
3. Rename the PC to `WIN11-01` and reboot.
4. Confirm its `labnet` adapter got an address from DC01's DHCP (expected 10.10.10.30 by reservation, or a 10.10.10.100+ scope address — record which). Its DNS must point to `10.10.10.10`. Test from WIN11-01:
   - `ping 10.10.10.10` — should reply (DC01 is on `labnet`)
   - `nslookup dc01.lab.local` — should resolve via DC01
5. Join the domain:
   - Settings → System → About → Rename this PC (advanced) / Domain or workgroup → Change → Domain: `lab.local`
   - Authenticate with a `lab.local` admin account, reboot, and sign in with a domain account to prove the join worked
6. Move the WIN11-01 computer object in AD Users and Computers into the `Lab Workstations` OU.

- [ ] **Snapshot point S1 — WIN11-01:** `S1-domain-joined-clean`

---

## Phase 6 — Import and configure Wazuh (WAZUH01)

1. In VirtualBox: File → Import Appliance → select the Wazuh OVA downloaded in Phase 2.
2. Before first start, edit its settings to match Phase 3 exactly:
   - RAM 8 GB, vCPU 4, disk cap as imported / expanded to 80 GB if the appliance allows
   - Adapter 1 = Internal Network `labnet`, Adapter 2 = NAT **disabled**, clipboard / drag-drop disabled, no shared folders
3. Start WAZUH01 and follow the appliance's on-screen / official-documentation first-run steps to get its console credentials. Change any default password to a lab-only password and store it with the other lab credentials.
4. Set its static IP to `10.10.10.20 / 24`, no gateway, DNS `10.10.10.10`, per the official Wazuh appliance network configuration guidance for the version you downloaded.
5. From WIN11-01 or DC01 (browser on `labnet` only), confirm you can reach the Wazuh dashboard at the address the appliance reports for `10.10.10.20` (HTTPS). You are reaching it over `labnet` only — it must not be reachable from the host browser, because the host has no `labnet` interface. That failure on the host is expected and correct.

- [ ] **Snapshot point S1 — WAZUH01:** `S1-wazuh-clean-no-agents`

---

## Phase 7 — Install Wazuh agent + Sysmon on the Windows VMs

Do DC01 first, then WIN11-01. Work entirely over `labnet`.

### 7.1 Wazuh agent

1. In the Wazuh dashboard, use the **Deploy new agent** flow for Windows:
   - Server address: `10.10.10.20`
   - Generate the install command / package the dashboard provides for your Wazuh version — follow the dashboard's current instructions rather than copying a command from a blog, because agent deployment steps change between versions
2. Run the deployment on the Windows VM, then start the Wazuh agent service:
   - Services console: confirm **WazuhSvc** (Wazuh agent) is Running, or from an elevated prompt: `NET START WazuhSvc`
3. In the dashboard, confirm the agent appears as **Active** with the correct hostname (DC01, then WIN11-01). Note the agent IDs in your build notes.

### 7.2 Sysmon

1. Download Sysmon and the configuration you will use **during a Phase 8 patching window only** (Adapter 2 enabled, KALI01 off) from the official sources:
   - Sysmon: Microsoft Sysinternals official download page
   - Config: a reputable, publicly documented Sysmon configuration (for example the SwiftOnSecurity or Olaf Hartong / sysmon-modular configurations — download from the project's official repository)
   - Save both to the Windows VM during that window, then disable Adapter 2 again.
2. Install from an elevated prompt (adjust paths to where you saved the files):
   ```bat
   Sysmon64.exe -accepteula -i sysmonconfig.xml
   ```
3. Verify:
   - Services: **Sysmon64** is Running
   - Event Viewer → Applications and Services Logs → Microsoft → Windows → Sysmon → Operational shows events (process creation, Event ID 1, etc.)
4. Confirm Sysmon events are arriving in Wazuh: dashboard → agent → Logs / Security events for that agent. If your Wazuh version needs a specific local configuration to collect the Sysmon channel, follow the current official Wazuh documentation for collecting Sysmon / Windows event channels — do not guess at `ossec.conf` edits from memory.
5. Generate harmless test activity: open a few programs, run `whoami` and `ipconfig` in a prompt, and find those events in Wazuh. Screenshot one for evidence.

- [ ] **Snapshot point S2 — DC01 and WIN11-01:** `S2-agent-and-sysmon-working`
- [ ] **Snapshot point S2 — WAZUH01:** `S2-agents-reporting`

---

## Phase 8 — Patching procedure (the only way VMs get internet)

Repeat this whenever a VM needs updates. This procedure is the control that keeps the internet exception safe.

1. **Power off KALI01** and confirm it is off in VirtualBox. Any vulnerable test VM must also be off.
2. On the VM to be patched only: Settings → Network → Adapter 2 → enable "Cable Connected" (NAT).
3. Start that VM, run its updates (Windows Update, Kali package updates, Wazuh appliance updates per vendor guidance), and reboot as needed.
4. Shut the VM down, then **disable Adapter 2 again** in settings.
5. Check C: free space (must still be ≥ 50 GB) and prune any snapshots created during patching that you don't need.
6. Record in your build notes: date, which VM was patched, that Kali was off, and that Adapter 2 was disabled again afterward.

> Never patch with Kali running. Never leave Adapter 2 enabled "to save time later." That one habit is most of the safety model.

---

## Phase 9 — Isolation verification (mandatory gate)

Now complete **every test** in [`isolation-verification.md`](isolation-verification.md):

- From a lab VM: cannot ping `<router IP>`, cannot ping `<host home IP>`, cannot ping another home device at `<home device IP>`, **can** ping DC01 (10.10.10.10) and WAZUH01 (10.10.10.20), and has **no internet** with Adapter 2 disabled.
- Fill in the results table, capture the screenshot checklist, and only then proceed.

- [ ] **Snapshot point S3 — all VMs:** `S3-isolation-verified` (take after tests pass, VMs in a clean state)

**If any isolation test fails: stop.** Do not start Exercise 3 or any attack simulation. Fix the network settings (re-check Phase 3 on every VM) and re-run all five tests.

---

## Phase 10 — Import Kali (KALI01) — last, and off by default

Kali is imported only after the domain, SIEM, and isolation tests are done.

1. Import the Kali VirtualBox image downloaded in Phase 2 (File → Import Appliance, or open the provided VM definition per Kali's official instructions for the image format you downloaded).
2. Before first start, apply Phase 3 settings: Adapter 1 = Internal Network `labnet`, Adapter 2 = NAT **disabled**, clipboard / drag-drop disabled, no shared folders. RAM 4 GB, vCPU 2–4, disk 40 GB cap, stored on C:.
3. Start KALI01, sign in, and change the default password to a lab-only password immediately.
4. Set its static IP to `10.10.10.99 / 24`, no gateway, DNS `10.10.10.10`.
5. Test **only inside the lab**: `ping 10.10.10.10` (DC01) should reply. Re-run the no-internet check from Kali with Adapter 2 disabled (see isolation doc).
6. Shut KALI01 down.

- [ ] **Snapshot point S1 — KALI01:** `S1-kali-clean-baseline`
- [ ] KALI01 powered **off** at the end of this phase. It only runs during Exercise 3, under the rules in [`exercises.md`](exercises.md).

---

## Phase 11 — Backup routine using D: (4.29 TB USB)

D: is cold storage only. Every step below that touches VM data is done with VMs **powered off**. Never run a VM from D:.

Layout (create in Phase 2 / first backup):

```text
D:\desktop-soc-lab-backup\
  iso-library\    Install media (~15–20 GB) — kept for rebuilds, no need to delete ISOs after install
  exports\        Powered-off OVA exports, one dated folder per backup run
  docs\           Copy of lab documentation, build notes, and sanitized evidence notes
```

Routine:

1. **After isolation verification passes (Phase 9):** shut down all VMs cleanly. In VirtualBox, File → Export Appliance → export each VM as an OVA into `D:\desktop-soc-lab-backup\exports\<YYYY-MM-DD>-<VM name>\`.
2. **After each exercise:** copy the updated documentation folder to `D:\desktop-soc-lab-backup\docs\` (overwrite or use a dated subfolder — pick one method and stay consistent).
3. **Monthly, and before any risky exercise:** repeat the export run into a new dated folder. Keep the two most recent exports per VM; delete older ones.
4. **Check the export finished** and note its file size in your build notes before unplugging / ignoring D:. A backup interrupted by a USB disconnect is not a backup — re-export if in doubt.
5. **To restore:** import the OVA so the restored VM disk lands on **C:**, re-check Phase 3 settings (Adapter 1 = Internal Network `labnet`, Adapter 2 disabled, no shared folders / clipboard / drag-drop), set / verify the VM's 10.10.10.x address, and re-run all of [`isolation-verification.md`](isolation-verification.md) before any exercise use.

---

## Build Complete Checklist

- [ ] C: free space still ≥ 50 GB; ISO library stored on D:, not C:
- [ ] First powered-off OVA exports and a docs backup completed to D: (Phase 11)
- [ ] DC01 promoted, domain `lab.local`, DNS + DHCP working, snapshot S1/S2/S3 taken
- [ ] WIN11-01 domain-joined, in `Lab Workstations` OU, snapshot taken
- [ ] WAZUH01 reachable on `labnet` at 10.10.10.20, agents for DC01 + WIN11-01 Active
- [ ] Sysmon running on both Windows VMs, events visible in Wazuh
- [ ] Isolation verification: all 5 tests passed and documented
- [ ] KALI01 imported, IP set, snapshot taken, **powered off**
- [ ] Every VM: Adapter 1 = Internal Network `labnet`, Adapter 2 disabled, no shared folders / clipboard / drag-drop
- [ ] All lab passwords are lab-only and stored in a password manager — none reused from real life

Next: work [`exercises.md`](exercises.md) in order.
