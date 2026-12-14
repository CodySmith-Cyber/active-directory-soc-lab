# Exercises — Active Directory SOC Lab

Five employer-facing exercises, in order. Each one produces evidence you can show in a portfolio and talk about in an interview.

**Standing rules for every exercise**

- Domain: `lab.local` · Subnet: `labnet` 10.10.10.0/24 · DC01 10.10.10.10 · WAZUH01 10.10.10.20 · WIN11-01 10.10.10.30 · KALI01 10.10.10.99
- Fictional users and data only. No real credentials, no personal files, no real malware.
- Snapshot the involved VMs before you start; name snapshots `Ex<N>-pre` (e.g. `Ex3-pre`).
- Adapter 2 (NAT) stays **disabled** except where an exercise explicitly calls for the Phase 8 patching procedure in `build-guide.md`.
- Sanitize every screenshot before it leaves the lab folder: no real home addresses, host names, or personal info. Lab IPs (10.10.10.x) and fictional usernames are fine to show.
- Prune / consolidate exercise snapshots once the exercise is documented and backed up to D: (see build guide Phase 11).

---

## Exercise 1 — Hybrid Identity: Active Directory → Microsoft Entra Cloud Sync (conceptual tie-in)

### Objective

Connect the on-premises `lab.local` domain conceptually to the Microsoft Entra ID tenant built in the companion **iam-identity-lab** (Phases 0–6 complete), so the same fictional identity story exists on-prem and in the cloud — the hybrid pattern most employers actually run. This completes the intent of the IAM lab's optional Phase 7 (on-prem AD).

### Important cautions — read first

- **This exercise is conceptual / carefully scoped, not "sync everything and see."** Plan the design on paper first; the live sync step is optional and only done if the preconditions below are all met.
- Entra Cloud Sync runs on a domain-joined Windows Server with an agent that needs **internet access**. In this lab that means a deliberate, temporary exception:
  - Only connect / run sync during a **Phase 8-style window**: Adapter 2 (NAT) temporarily enabled **on DC01 (or the designated sync server) only**, **KALI01 powered off**, no other exercise running.
  - Disable Adapter 2 again as soon as the sync configuration / test is done, and record the window in your notes (date, start/end, what was synced, that Kali was off, that Adapter 2 was disabled afterward).
  - **Re-run `isolation-verification.md` after the window** before resuming any other exercise.
- A non-routable domain suffix like `lab.local` will not verify in Entra ID. The standard solution is adding an **alternate UPN suffix** in Active Directory Domains and Trusts and assigning it to the lab users you intend to sync. Document the suffix you use as a fictional / placeholder value in the repo — do not publish a real tenant domain, tenant ID, or any credential.
- **Never sync a real account.** Only the fictional lab users from Exercise 5 (or a small fictional pilot group) are in sync scope. Start with a pilot group, not the whole domain.
- Do not publish screenshots showing a real tenant name / ID, real email addresses, or sign-in details. Crop to the fictional user and the sync status only.

### Steps overview

1. **Design (paper first):** Draw the flow — `lab.local` AD → Cloud Sync agent on the server → Entra ID — and write down: sync scope (pilot group only), UPN suffix plan, which attributes matter (name, UPN, group membership), and what "success" looks like (one fictional user appears in Entra with the expected UPN and group).
2. **Prepare AD:** Add the alternate UPN suffix (AD Domains and Trusts), set it on the pilot fictional user(s), and put them in a dedicated `Sync-Pilot` security group.
3. **Prepare Entra (portal, from the host browser — not from a lab VM):** Review the existing iam-identity-lab tenant state: the fictional users/groups already there, Conditional Access and MFA policies from that lab. Decide how an on-prem-synced user differs from the cloud-only users you created before (source = Windows Server AD vs. cloud).
4. **Install / configure Cloud Sync (only in the controlled NAT window above):** Follow Microsoft's current official Cloud Sync documentation for agent install and scoping — steps and portal layout change, so use the vendor doc, not a saved blog post. Scope to the pilot group only. Provision on demand / test with **one** fictional user first.
5. **Verify:** In Entra, confirm the pilot user appears with source = on-prem AD, correct UPN suffix, and expected group membership. In AD, change a harmless attribute (e.g. the fictional user's department) and, in a second controlled window if needed, confirm the change flows to Entra. Note the direction: AD is authoritative for synced objects — cloud edits to synced attributes are restricted, which is itself a talking point.
6. **Close the window:** Disable Adapter 2, confirm KALI01 is still off, re-run isolation verification, and snapshot DC01 (`Ex1-post-sync-design` — name it for the state you actually reached: design-only vs. live pilot sync).

### Evidence to capture

- [ ] Hybrid architecture diagram (AD → agent → Entra), fictional values only
- [ ] Design notes: sync scope, UPN suffix plan, pilot group, success criteria
- [ ] Screenshot: pilot fictional user in AD with the alternate UPN suffix (sanitized)
- [ ] Screenshot (if live sync done): user in Entra showing on-prem source, cropped to exclude tenant identifiers
- [ ] Written comparison: cloud-only user (iam-identity-lab) vs. synced user — who is authoritative, where MFA / Conditional Access is enforced, what happens on leaver (link to Exercise 5)
- [ ] NAT window log entry + post-window isolation re-verification result

---

## Exercise 2 — Group Policy Hardening

### Objective

Harden the `lab.local` domain with Group Policy the way an employer expects a junior IAM / sysadmin analyst to: strong authentication policy first, then attack-surface reduction, and prove each policy actually applied to WIN11-01.

### Steps overview

Work in Group Policy Management on DC01. Create **separate, clearly named GPOs** (one purpose per GPO) linked to the appropriate OU — do not edit the Default Domain Policy for everything.

1. **Password policy** (domain-level — Default Domain Policy or a dedicated password GPO at the domain root, per current best practice; document your choice):
   - Minimum length: 14 characters
   - Complexity: enabled
   - Maximum password age: 90 days (note in your write-up that modern guidance debates rotation — the lab point is demonstrating the control)
   - Minimum password age: 1 day
   - Password history: remember 24
2. **Account lockout policy:**
   - Threshold: 5 invalid attempts
   - Lockout duration: 30 minutes
   - Reset lockout counter after: 30 minutes
   - *Note for Exercise 3:* this policy is what will lock the target account during the brute-force test — that lockout is expected evidence, not a mistake.
3. **Disable SMBv1:** Policy to disable the SMBv1 client / server (via the Windows feature / registry-based policy documented by Microsoft for your Server/Win11 versions). Verify on WIN11-01 with the current Microsoft-documented check (e.g. the SMBv1 feature state / `Get-SmbServerConfiguration` output) and record the result.
4. **USB / removable storage restriction:** In a GPO linked to `Lab Workstations`: deny read / write access to removable disks (User or Computer Configuration → Policies → Administrative Templates → System → Removable Storage Access). Test with no real personal device — if you test with a USB stick, use a blank lab-only stick, never one with personal files.
5. **Audit policy (feeds the SIEM):** Advanced Audit Policy on DC01 and WIN11-01 (via GPO):
   - Audit Logon / Logoff: Success and Failure
   - Audit Account Logon (credential validation): Success and Failure
   - Audit Account Management and Directory Service Access (DC01): Success and Failure
   - Confirm the resulting Security event IDs (e.g. 4624, 4625, 4740) are being generated and reaching Wazuh (Exercise 3 depends on this).
6. **Apply and verify on WIN11-01:**
   - `gpupdate /force`, reboot if prompted
   - `gpresult /r` (and `gpresult /h report.html` for a readable copy kept in the lab only)
   - Test the password policy by trying to set a short password on a fictional test user — it must be rejected
   - Test lockout later, as part of Exercise 3 — do not burn the target account now

### Evidence to capture

- [ ] Screenshot / export list of GPO names, links, and status (Group Policy Management tree)
- [ ] Screenshot of password + lockout settings
- [ ] `gpresult` summary from WIN11-01 showing the GPOs applied
- [ ] SMBv1 verification output from WIN11-01
- [ ] Short-password rejection test result
- [ ] One-paragraph write-up per policy: what risk it addresses and where you linked it (domain vs. OU) and why

---

## Exercise 3 — Brute-Force Detection in Wazuh + Incident Report

### Objective

Simulate a password brute-force attack **inside the lab only** (KALI01 → WIN11-01), detect it in Wazuh, triage it like a SOC analyst, and document it with the incident report template. This is the centerpiece detection exercise.

### Safety preconditions — all must be true

- [ ] Isolation verification (all 5 tests) passed **today**, including from KALI01, and is documented
- [ ] KALI01 Adapter 1 = `labnet` only; Adapter 2 **disabled** for the entire exercise — the attack traffic never needs internet
- [ ] Target is a **fictional lab account** on WIN11-01 created for this test (e.g. `lab.brute.target` — fictional, lab-only password). Never target the domain Administrator account, and never target anything outside 10.10.10.0/24
- [ ] Snapshots: `Ex3-pre` on KALI01, WIN11-01, DC01, and WAZUH01
- [ ] You have a time window with no other lab work running, and you will power KALI01 off when finished

### Steps overview

1. **Prepare the target:** On DC01 / WIN11-01, confirm the fictional target account exists, is enabled, and you know its correct password (you will verify lockout / recovery afterward). Confirm Wazuh agents on WIN11-01 and DC01 are Active and Sysmon is running. Generate one **successful** logon with the target account so you have a clean baseline event.
2. **Baseline check:** In Wazuh, find the baseline successful logon (Event ID 4624) for the target account. Screenshot the query / filter you used — you will reuse it.
3. **Simulate the attack (lab-internal only):** From KALI01 (10.10.10.99) against WIN11-01 (10.10.10.30), generate a controlled burst of failed logons against the fictional target account using a small, lab-only wordlist (a text file you create with ~20–30 wrong passwords plus, at the end if your tooling allows, no correct password — the goal is detection and lockout, not a successful crack). Suitable approaches, using the tool documentation for exact syntax:
   - A network logon tool already present in Kali (for example a Hydra or Medusa run against SMB on 10.10.10.30, limited to the fictional account and your small wordlist), **or**
   - Repeated manual / scripted failed logon attempts from Kali if a tool run is unreliable — the detection target is the Windows Security log, not the tool.
   Keep the attempt count modest (enough to trigger lockout at 5 and a clear alert cluster — tens, not thousands). Stop the tool once lockout is observed.
   **Do not** download wordlists, exploit code, or samples from the internet during this exercise — if you need a file you don't have, stop, and get it in a separate Phase 8 window with Kali off afterward before resuming.
4. **Observe the account lockout:** On DC01 / WIN11-01, confirm the target account is locked (Event ID 4740, account properties show locked). Record the time.
5. **Detect in Wazuh:** In the Wazuh dashboard, hunt for the attack:
   - Filter to WIN11-01 / DC01 agents, the target username, and the exercise time window
   - Find the cluster of **4625 (failed logon)** events, the source IP **10.10.10.99**, and the **4740 (account locked out)** event
   - Note which Wazuh rule(s) / alert level fired for authentication failures / multiple failed logons, if your Wazuh version raises one — record the rule ID and level exactly as shown; if no grouped alert fired, say so honestly and show the event cluster you triaged manually (that honesty is itself good analyst practice)
   - Check Sysmon / other logs for related process or network events from the same window and note whether they add context
6. **Triage (think like the analyst on shift):** Write down: first failed attempt time, last attempt time, total failed count, source IP, target account, whether any attempt **succeeded** (it must not have — if one did, treat it as a finding and say so), affected hosts, and your assessment (simulated brute force, contained to lab).
7. **Respond (lab version):** Unlock the fictional account (or wait out the lockout — document which), reset its password to a new lab-only value, and confirm a successful logon works again. No other containment is needed in an isolated fictional lab — state that explicitly in the report, with the reasoning (isolated network, fictional account, attacker VM under your control and now powered off).
8. **Shut down:** Power **KALI01 off**. Confirm Adapter 2 is still disabled everywhere.
9. **Write it up:** Complete a full report using [`../templates/incident-report-template.md`](../templates/incident-report-template.md) within a day, while times and counts are fresh.

*Optional extension (safe, no real malware):* After the brute-force exercise is documented, run a small set of **Atomic Red Team** tests relevant to authentication / discovery on WIN11-01, following the Atomic Red Team project's own safety guidance, and confirm the telemetry appears in Wazuh / Sysmon. Snapshot first; revert if a test leaves the VM in a strange state.

### Evidence to capture

- [ ] Isolation verification results from the same day
- [ ] Screenshot: Wazuh agent status (Active) before the attack
- [ ] Attack parameters note: source 10.10.10.99, target 10.10.10.30, fictional account, attempt count, tool used, start/stop times
- [ ] Screenshot: cluster of 4625 events in Wazuh filtered to the target account / source IP
- [ ] Screenshot: 4740 lockout event and / or locked account properties
- [ ] Wazuh rule ID / alert level that fired (or honest note that triage was manual)
- [ ] Completed incident report (from the template) saved with the exercise evidence
- [ ] Confirmation note: account unlocked + password reset, successful logon verified, KALI01 powered off

---

## Exercise 4 — Vulnerability Scan, Patch, Rescan (Nessus Essentials)

### Objective

Run the full vulnerability management loop on the lab: scan with Nessus Essentials, triage findings, patch / remediate, and **rescan to prove the fix** — before-and-after evidence is the whole point.

### Notes and cautions

- **Nessus Essentials** is Tenable's free tier with an IP limit (historically 16 IPs — confirm the current limit and terms on Tenable's official site when you register). This lab (4 VMs) fits comfortably. Register / download only from Tenable's official site.
- Install the scanner on a lab VM that makes sense (commonly WIN11-01, DC01, or a utility role on WAZUH01's host — pick one, document it, and keep its network settings at the Phase 3 standard: `labnet` Adapter 1, Adapter 2 disabled except for the controlled windows below).
- Nessus needs internet **twice**: initial activation / plugin download, and plugin updates before a rescan. Both are **Phase 8 windows**: scanner VM Adapter 2 temporarily enabled, **KALI01 off**, then Adapter 2 disabled again. Scanning itself happens **only over `labnet`** with Adapter 2 disabled.
- Use **credentialed scanning** with a fictional-scope lab admin account created for scanning (e.g. `lab.scanner`) so Nessus can check patch levels and configuration properly. Store that password as lab-only. Note in your write-up why credentialed results are more complete than unauthenticated results.
- Scan **only 10.10.10.0/24 lab addresses.** Never add a home-LAN address to a scan target — the scanner on `labnet` should not be able to reach one anyway (isolation), and the target list is your second control.

### Steps overview

1. **Install and activate** Nessus Essentials in a Phase 8 window (Kali off); let the initial plugin feed finish; disable Adapter 2.
2. **Snapshot** the scanner VM and target VMs (`Ex4-pre-scan`).
3. **Baseline scan:** Create a Basic Network Scan: targets = `10.10.10.10, 10.10.10.20, 10.10.10.30` (add 10.10.10.99 only if Kali happens to be on for a scan — normally leave Kali off and out of scope, and say why). Add the `lab.scanner` credentials. Run the scan over `labnet`.
4. **Triage:** Export / save the report. Sort by severity. Pick the findings you will actually fix in this exercise — typically: missing Windows patches, SMBv1 or weak SMB configuration (should already be improved by Exercise 2 — a clean result here *validates* Exercise 2), weak / outdated TLS or service configuration, and any unsupported software Nessus flags on the eval images. Write a one-line disposition for every Critical / High: fix now, or accept with a reason (e.g. "eval OS limitation").
5. **Remediate:** Patch Windows VMs using the Phase 8 procedure (one VM at a time, Kali off, Adapter 2 disabled afterward). Apply configuration fixes via GPO where Exercise 2 patterns apply. Reboot as needed.
6. **Update plugins** in a short Phase 8 window if Tenable requires it for a fair rescan, then disable Adapter 2 again.
7. **Rescan:** Run the identical scan (same targets, same credentials, same template). Compare counts by severity, before vs. after.
8. **Write the delta:** Which findings cleared, which remain and why, and what you would schedule next in a real environment (patch cadence, exception process). If a finding will not clear on an eval image, say so plainly — do not claim a clean scan you don't have.

### Evidence to capture

- [ ] Nessus scan configuration screenshot: targets limited to 10.10.10.x, credentialed scan enabled (no password visible)
- [ ] Baseline results summary: counts by severity + list of Critical / High findings
- [ ] Triage / disposition table for Critical / High findings
- [ ] Patching log: Phase 8 windows used, VMs patched, Adapter 2 re-disabled confirmations
- [ ] Rescan results summary with a before / after severity comparison table
- [ ] Short write-up: what cleared, what remains + reason, next steps in a real org

---

## Exercise 5 — AD Joiner / Mover / Leaver (Identity Lifecycle)

### Objective

Run the full identity lifecycle in Active Directory for fictional users — the on-prem mirror of the joiner / mover / leaver work already completed in Entra ID in the iam-identity-lab — and prove with screenshots and log review that access follows the person's status, nothing more.

### Fictional users for this exercise

Create only these fictional people. Passwords are lab-only, set per the Exercise 2 password policy, with "change at next logon" where the step calls for it.

| User | Username | Starts as | Lifecycle path |
|---|---|---|---|
| Sam Okafor | `sam.okafor` | New hire, Help Desk | Joiner → Mover (to IT) → (stays active) |
| Grace Tallis | `grace.tallis` | Standard user, Operations | Joiner → Leaver |
| Victor Lume | `victor.lume` | Contractor, time-limited | Joiner with account expiry → Leaver by expiry + disable |

*(Names match the fictional naming style of the companion IAM lab for continuity; these are not real people.)*

Starter structure (from the build guide): OUs `Lab Users`, `Lab Workstations`, `Lab Servers`, `Disabled Accounts`; groups `IT-Admins`, `Help-Desk`, `Standard-Users`. Add as needed: `Operations-Users`, `Contractors` — document every group you create and what access it is meant to represent (in this lab, group membership itself is the access — tie it to a GPO or a Wazuh-visible logon in your notes where you can).

### Steps overview

#### Joiner (do for each user, starting with Sam)

1. Create the account in `Lab Users` OU: name, UPN (`<username>@lab.local` — plus the alternate suffix from Exercise 1 if you set one), department / title filled in with fictional values.
2. Set a temporary lab-only password, check **"User must change password at next logon."**
3. Add to the correct starting groups only (least privilege): Sam → `Help-Desk` + `Standard-Users`; Grace → `Operations-Users` + `Standard-Users`; Victor → `Contractors` only, and set Victor's **Account expires** date to a near fictional end date.
4. Log on as the user on WIN11-01 (first user: Sam). Confirm the forced password change works, the desktop loads, and `whoami /groups` shows exactly the expected memberships — no more.
5. In Wazuh / DC01 Security log, find the account creation (4720) and group-add (4728 / 4732, as applicable) events for the user. Screenshot one.

#### Mover (Sam: Help Desk → IT)

1. Simulate a role change with a fictional "ticket note" in your exercise write-up: Sam moves from Help Desk to IT, effective now.
2. In AD: update Sam's title / department, **remove** `Help-Desk`, **add** `IT-Admins`. The remove is the step people forget in real life — call it out in your notes.
3. Have Sam log off / log on WIN11-01 again (group membership changes need a new logon). Verify with `whoami /groups`: `IT-Admins` present, `Help-Desk` gone.
4. Find the group-change events in the DC01 Security log / Wazuh and screenshot the removal event specifically.

#### Leaver (Grace, then Victor)

1. **Grace — scheduled leaver:** On the fictional end date (use today, and say so):
   - Disable the account immediately (do not delete it)
   - Reset the password to a new unknown lab-only value
   - Remove Grace from **all** groups except `Domain Users` (primary group)
   - Move the account object to the `Disabled Accounts` OU
   - Add a description note: `Leaver — disabled <date>, lab exercise`
   - Test: attempt to log on as Grace on WIN11-01 — it must fail. Screenshot / log the failure (4625 with a disabled-account substatus, as shown in your logs).
   - Find the disable (4725) and group-removal events in Wazuh.
2. **Victor — contractor expiry:** Let / set the account expiry to pass, then verify Victor can no longer log on. Still perform the same leaver steps (disable, remove groups, move to `Disabled Accounts`) — expiry alone is not offboarding. Document why both controls matter.
3. **Retention note:** Write down your lab retention rule and follow it: disabled leaver accounts are kept in `Disabled Accounts` for the exercise portfolio, not deleted, so the audit trail stays reviewable. State what a real org might do differently (retention period, then deletion per policy).

#### Review (the IAM habit)

- Export / screenshot the final state: `Disabled Accounts` OU contents, Sam's current groups, and a table of all three users (status, OU, groups, expiry if any).
- Cross-check against Entra concepts from Exercise 1: what would sync, what would not, and where you would disable first in a hybrid org (answer in your write-up: disable on-prem AD, let it flow, and also revoke sessions / disable in Entra for speed — describe it, don't just name it).

### Evidence to capture

- [ ] Screenshot: AD OU / group structure before joiners
- [ ] Per user: account properties (UPN, department, expiry for Victor) — sanitized, fictional only
- [ ] `whoami /groups` output after joiner logon and after Sam's mover logon (before/after group sets)
- [ ] Wazuh / Security log events: 4720 (created), group add, group **remove** (mover), 4725 (disabled), failed leaver logon
- [ ] Screenshot: `Disabled Accounts` OU with Grace and Victor after offboarding
- [ ] Final lifecycle summary table: user → joiner state → mover / expiry → leaver state, with dates
- [ ] One-page write-up: where access could have lingered (stale group, unexpired contractor, deleted-too-early account) and how your process prevented it

---

## Portfolio Packaging Checklist (after all 5 exercises)

- [ ] Each exercise has: objective, dated notes, evidence screenshots (sanitized), and a short "what I learned / what I'd do in production" paragraph
- [ ] Incident report from Exercise 3 is complete (template in `../templates/`)
- [ ] Before / after scan comparison from Exercise 4 is in table form
- [ ] Isolation verification results are current (re-run after the Exercise 1 sync window and any restore from D:)
- [ ] Snapshots pruned on C: (≥ 50 GB free maintained); powered-off OVA exports + docs backed up to D: per build guide Phase 11
- [ ] KALI01 powered off; Adapter 2 disabled on every VM — final state photo / screenshot of VirtualBox VM list
