# Evidence — Active Directory SOC Lab

Screenshots from the VirtualBox lab build, December 12–13, 2026. The lab runs on the isolated Internal Network "Labnet" (10.10.10.0/24) with no route to the home network or the internet. All names and addresses are lab-internal.

## 01 — DC01 roles installed
![Server Manager roles](01-server-manager-roles.png)
**What it shows:** Server Manager on DC01 with AD DS, DHCP, and DNS roles all green/healthy after promotion to domain controller for dc01.lab.local.
**What it proves:** The domain controller is built and its core services are healthy (Phase 4).

## 02 — DHCP scope for Labnet
![DHCP scope](02-dhcp-scope-labnet.png)
**What it shows:** The DHCP console on dc01.lab.local with the IPv4 scope [10.10.10.0] "LabNet" and its address pool, leases, reservations, and options.
**What it proves:** DHCP service for the isolated lab network is configured on DC01.

## 03 — OU and group structure created with PowerShell
![AD OUs and groups](03-ad-ous-and-groups.png)
**What it shows:** `Get-ADOrganizationalUnit` returning Domain Controllers, Lab Users, Lab Workstation, Lab Servers, and Disabled Accounts, and `Get-ADGroup` returning IT-Admins, Help-Desk, and Standard-Users in the Lab Users OU.
**What it proves:** The lab's OU/group structure was built by script and verified by query, not just drawn up on paper.

## 04 — WIN11-01 domain-joined, in the right OU
![WIN11-01 in Lab Workstations](04-win11-01-in-lab-workstations.png)
**What it shows:** Active Directory Users and Computers with the WIN11-01 computer object sitting in the Lab Workstations OU of lab.local.
**What it proves:** The Windows 11 workstation successfully joined the domain and was placed in the intended OU (Phase 5).

## 05 — WIN11-01 talking to the domain controller
![WIN11-01 connectivity](05-win11-01-dc-connectivity.png)
**What it shows:** From WIN11-01 (10.10.10.11, DNS suffix lab.local): four successful pings to 10.10.10.10 and `nslookup dc01.lab.local` resolving to 10.10.10.10 via DC01's DNS.
**What it proves:** Layer-3 connectivity and DNS resolution inside Labnet work from the workstation to the DC.

## 06 — Wazuh dashboard reachable inside the lab
![Wazuh health check](06-wazuh-dashboard-health-check.png)
**What it shows:** The Wazuh dashboard health-check page loading from WIN11-01 at https://10.10.10.20 (WAZUH01), with the monitoring and statistics index pattern checks passing.
**What it proves:** The Wazuh 4.14.11 SIEM stack is installed and serving its dashboard to lab workstations (Phase 6). *(Image cropped to the VM window to remove an unrelated overlapping terminal.)*

## 07 — Checkpoint snapshot after the domain join
![Snapshot S1-domain-joined-clean](07-snapshot-domain-joined-clean.png)
**What it shows:** The VirtualBox snapshot "S1-domain-joined-clean," taken December 13, 2026, 7:26 PM.
**What it proves:** Each verified phase was snapshotted before moving on, so any later phase can be rolled back to a known-good state.
