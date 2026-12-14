# Interview Talking Points — Active Directory SOC Lab

For Cody Smith: CompTIA A+ certified, UMGC cybersecurity student, IAM focus, active Secret clearance, Navy veteran (Seabees, Construction Mechanic Second Class). This lab is the on-prem companion to the Entra ID **iam-identity-lab**.

**Honesty rule for every answer below:** Call it a home lab, built on your own desktop, with fictional users. Never present it as employer or production experience. Interviewers trust candidates who label lab work clearly — and the design rigor is the selling point anyway.

---

## 30-Second Pitch

> "On top of my Entra ID lab — where I built fictional users and groups, RBAC, MFA with Conditional Access, access reviews, and a full joiner/mover/leaver cycle — I built an on-prem Active Directory SOC lab on my own desktop to complete the hybrid picture. For safety, it runs on a VirtualBox Internal Network with no bridge to my home network and internet disabled by default, and I documented isolation tests proving the lab can't reach my router or home devices. In it I run a Server 2022 domain controller, a domain-joined Windows 11 workstation, and Wazuh as my SIEM with Sysmon on the endpoints. I've hardened it with Group Policy, detected a simulated brute-force attack in Wazuh and written it up as an incident report, run a Nessus scan-patch-rescan cycle, and run the same identity lifecycle in AD that I ran in Entra. Everything is documented on my GitHub."

**Shorter version (15 seconds), if they ask "what have you built lately?":**

> "An isolated Active Directory lab on my desktop — domain controller, Windows 11 client, and Wazuh SIEM — where I practice GPO hardening, log detection, and the identity lifecycle, designed so it provably can't touch my home network."

---

## Likely Q&A

### Safety / design

**Q: How do you make sure a home lab with an attacker VM is safe?**
A: Isolation by design, then verification. Lab traffic runs only on a VirtualBox **Internal Network** (`labnet`, 10.10.10.0/24) — no Bridged adapter, no Host-Only network for the lab, so the host doesn't even have an interface on the lab subnet and there's no route to my home LAN. Every VM's second adapter (NAT) is disabled by default and only enabled for patching, with Kali powered off, then disabled again. No shared folders, clipboard, or drag-and-drop. Fictional users only, no real credentials or malware — attacks are simulations like failed-logon generation and Atomic Red Team. Before any attack exercise I run and document five isolation tests: the lab VM can't ping my router, can't ping my host's home IP, can't ping other home devices, **can** ping the DC and Wazuh inside the lab, and has no internet with NAT disabled. If a test fails, I stop.

**Q: Why Internal Network instead of NAT or bridged for everything — isn't that inconvenient?**
A: That's the trade I wanted. Bridged would put an attacker VM on my home LAN — unacceptable. NAT-everything would give VMs internet by default and blur the boundary. Internal Network gives the VMs each other and nothing else, which matches what the exercises need (AD, DNS, SIEM) and makes the internet exception deliberate and logged instead of ambient.

**Q: What happens if a VM gets messed up during an exercise?**
A: I snapshot before every exercise, so I revert rather than clean. Live disks live on my NVMe C: drive (301 GB free when I sized it, dynamic disks, ~130–160 GB expected actual use against 260 GB of caps, and I keep at least 50 GB headroom). Backups are powered-off OVA exports and the ISO library on my 4.29 TB USB D: drive — never live disks on USB, because a disconnect can corrupt them.

### Active Directory / IAM

**Q: Walk me through your joiner / mover / leaver process in AD.**
A: Joiner: create the account in the right OU with a temporary password and forced change at first logon, add only the groups for the starting role — least privilege — then verify by actually logging on and checking `whoami /groups`, and confirm the creation events (4720, group adds) in the log. Mover is where access leaks in real companies, so my process removes the old role group in the same change as adding the new one, then re-verifies group membership at next logon. Leaver: disable immediately — don't delete — reset the password, strip group memberships, move the object to a Disabled Accounts OU, and test that logon fails. For a contractor I also set an account expiry, but I still do the full disable process, because expiry alone isn't offboarding. I ran the same lifecycle in Entra ID in my IAM lab, so I can compare where you'd act first in a hybrid environment.

**Q: What's the difference between your Entra lab and this AD lab — why both?**
A: Most employers are hybrid. The Entra lab is cloud identity: RBAC, MFA, Conditional Access, access reviews, audit logs. This lab is the on-prem source of truth many of those cloud identities sync from. I also scoped a Cloud Sync design — pilot group only, alternate UPN suffix because `lab.local` isn't routable, AD authoritative for synced attributes — and I treated the sync agent's internet need as a controlled exception in an otherwise offline lab. That contrast is the point: same lifecycle, different control plane, different enforcement (GPO vs. Conditional Access).

**Q: How did you harden the domain?**
A: Separate GPOs per purpose, linked at the right level: 14-character minimum password policy with history and complexity, lockout at 5 attempts for 30 minutes, SMBv1 disabled and verified on the client, removable-storage restrictions on workstations, and an advanced audit policy (logon, credential validation, account management) chosen specifically so the SIEM would have the events — 4624, 4625, 4740 — that my detection exercise needed. I verified application with `gpresult` and by testing that a short password was rejected, rather than assuming the policy applied.

### SOC / detection

**Q: Tell me about a detection you built or an incident you handled.**
A: Simulated brute force, end to end. From Kali on the lab network only, against a fictional account on the Windows 11 workstation, with a small lab-only wordlist — tens of attempts, not thousands, enough to trip lockout. In Wazuh I filtered to the target account and time window and found the cluster of 4625 failed logons from the Kali IP, then the 4740 lockout event, after confirming a clean 4624 baseline first. I triaged it like a real alert: first/last attempt, count, source, whether anything succeeded (it didn't), then responded — unlocked and reset the fictional account, verified a good logon, powered Kali off — and wrote the whole thing up on a standard incident report template with timeline, indicators, impact, and recommendations. *(If your Wazuh run triaged manually rather than via a grouped alert, say so — see exercises.md — honesty here reads as maturity.)*

**Q: Why Wazuh and Sysmon?**
A: Wazuh is a real, free, open-source SIEM/XDR I could run at home, so my log-review and alert-triage reps transfer to commercial SIEM concepts: agents, event collection, rules, dashboards. Sysmon gives the endpoint depth Windows' default logs miss — process creation with command lines, network connections — and pairing the two taught me to check whether a detection gap is a logging gap first.

**Q: How do you know your logging actually works?**
A: I tested it before I needed it: generated known activity (`whoami`, `ipconfig`, normal logons), found those exact events in Wazuh, and only then ran the attack exercise. A SIEM you haven't verified is just a dashboard.

### Vulnerability management

**Q: Have you done vulnerability scanning?**
A: In the lab, the full loop with Nessus Essentials: credentialed scan of just the lab subnet — and I can explain why credentialed results are more complete — triaged Criticals and Highs with a disposition for each, patched through a controlled procedure, then rescanned with the identical scan and compared severity counts before and after. The rescan is the part I'd stress: a finding isn't fixed because you ran a patch, it's fixed because the rescan says so. I also kept honest exceptions where an eval image couldn't clear a finding.

### Foundations / A+ tie-in

**Q: How does your A+ show up in this lab?**
A: It's the troubleshooting layer underneath: sizing VMs against real host resources (i7-12700KF, 32 GB RAM — staggering VMs so the host doesn't swap), DNS/DHCP diagnosis when the client didn't get the right address, reading Event Viewer before reaching for the SIEM, and documenting everything so someone else could rebuild it. The lab is basically applied A+ — operating systems, networking, security — plus the IAM layer from my degree program at UMGC.

**Q: What would you do differently with a real budget / in production?**
A: Separate hardware or a proper hypervisor host instead of a desktop, centralized backup with restore testing, a real ticketing queue for the lifecycle and incidents instead of my documents, MFA enforced on the AD-admin tier with privileged access workstations, patch automation and reporting, and log retention / forwarding off the SIEM host itself. And in production, the brute-force account would trigger a real escalation path — in my lab the "escalation" is my incident report, which I wrote to that standard anyway.

**Q: What are you working on next?**
A: Network+ then Security+ on my current certification path, and going deeper on the IAM side — the Entra lab is still my lead portfolio piece, and this AD lab feeds it: hybrid identity, Conditional Access, and access governance are where I want to specialize.

---

## Numbers to Have Ready (from this lab — update after you build)

- Host: i7-12700KF, 12 cores / 20 threads, 32 GB RAM, C: 301 GB free at sizing; D: 4.29 TB USB for backups / ISOs
- 4 VMs · 260 GB total dynamic disk caps · ~130–160 GB expected actual use · 50 GB minimum host headroom rule
- Lab subnet 10.10.10.0/24 · 5 isolation tests, all must pass before attack exercises
- Password policy: 14-char minimum · Lockout: 5 attempts / 30 minutes
- Brute-force exercise: your actual failed-attempt count, first→last time window, Wazuh rule ID if one fired
- Nessus exercise: your actual before → after severity counts — use the real numbers from your scans, never these placeholders

## Phrases to Use / Avoid

- Use: "in my home lab," "fictional users," "simulated attack," "I verified by…," "the rescan showed…"
- Avoid: "at my last job we…" for lab work, "proficient in enterprise AD" (say "hands-on lab experience with AD DS, GPO, and the identity lifecycle"), and any claim of a clean scan / fired alert that your evidence doesn't show
