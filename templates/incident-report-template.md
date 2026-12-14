# Incident Report — [Short Title]

> **Lab note (keep this line in lab reports, remove it for a real-world template):** This report documents a simulated incident in a fictional, isolated home lab (`lab.local`, 10.10.10.0/24). All users, hosts, and activity are fictional / simulated. No real systems, people, or data were involved.

| Field | Value |
|---|---|
| Incident ID | LAB-YYYY-### (e.g. LAB-2026-001) |
| Date / time detected (include timezone) | |
| Reported / detected by | |
| Detection source | ☐ Wazuh alert  ☐ Windows Event Log  ☐ Sysmon  ☐ User report  ☐ Other: ___ |
| Severity (assessed) | ☐ Low  ☐ Medium  ☐ High  ☐ Critical |
| Status | ☐ Open  ☐ Contained  ☐ Resolved  ☐ Closed |
| Incident type | e.g. Brute-force authentication, Malware (suspected), Policy violation, Vulnerability, Other |

---

## 1. Summary

_2–4 sentences: what happened, what was affected, and the outcome. Write this last, keep it factual._

>

## 2. Affected Systems and Accounts

| Hostname | IP (lab: 10.10.10.x) | Role | How affected |
|---|---|---|---|
| | | | |
| | | | |

| Account (fictional in lab) | Type (user / admin / service) | How affected (targeted / compromised / locked) |
|---|---|---|
| | | |

**Was any attempt successful?** ☐ No  ☐ Yes — describe exactly what succeeded and the evidence:

>

**Data involved:** ☐ None / fictional lab data only  ☐ Other — describe:

>

## 3. Timeline

_All times with timezone. Reconstruct from logs, not memory._

| Time | Event | Source (log / alert / observation) |
|---|---|---|
| | First observed malicious / anomalous activity | |
| | | |
| | Detection (alert fired / analyst noticed) | |
| | Account lockout / automated response (if any) | |
| | Analyst containment action | |
| | Activity confirmed stopped | |
| | Systems / account restored | |

## 4. Detection and Analysis

**Indicators observed:**

- Source IP(s):
- Target account(s) / host(s):
- Event IDs / log entries (e.g. 4625, 4740, 4624):
- Wazuh rule ID(s) / alert level(s), exactly as shown:
- Sysmon event(s), if relevant:
- Tools / technique observed (describe, map to MITRE ATT&CK if you can — e.g. T1110 Brute Force):

**Volume and pattern:**

- Total failed attempts:
- Time window (first → last attempt):
- Attempt rate / pattern (steady, burst, password-spraying across accounts, etc.):

**Analyst assessment:**

> _What you believe happened, how confident you are, and what evidence supports it. Separate confirmed facts from assumptions._

## 5. Impact Assessment

- **Confidentiality:** ☐ None  ☐ Potential  ☐ Confirmed — describe:
- **Integrity:** ☐ None  ☐ Potential  ☐ Confirmed — describe:
- **Availability:** ☐ None  ☐ Potential  ☐ Confirmed — describe (include any account lockout impact on the legitimate user):
- **Scope check:** How did you confirm the activity was limited to the systems above? (logs reviewed, other hosts / accounts checked)

>

## 6. Containment, Eradication, and Recovery

| Action taken | Time | By whom | Result / verification |
|---|---|---|---|
| e.g. Target account locked out automatically by policy (4740) | | System | |
| e.g. Attacker VM / source isolated or powered off | | | |
| e.g. Affected account password reset | | | |
| e.g. Account unlocked after verification | | | Successful logon tested: ☐ Yes |
| e.g. VM reverted to pre-incident snapshot (if applicable) | | | Snapshot name: |

**Eradication notes:** _Was there anything to remove (persistence, tools, created accounts)? How did you check? "None found" must be backed by what you actually reviewed._

>

**Recovery verification:** _How you confirmed normal operation was restored (successful logon, services up, logs clean for a defined watch period)._

>

## 7. Evidence

_List every artifact. Screenshots must be sanitized before sharing — fictional lab values (10.10.10.x, fictional usernames) are fine; real addresses, names, or credentials are never included._

| # | Artifact | Description | Location / filename |
|---|---|---|---|
| 1 | Screenshot | | |
| 2 | Log export | | |
| 3 | | | |

## 8. Lessons Learned and Recommendations

**What worked:**

>

**What was slow, missing, or unclear:**

>

**Recommendations** _(each with an owner and, in a real org, a due date):_

| # | Recommendation | Type (policy / technical / monitoring) | Priority |
|---|---|---|---|
| 1 | e.g. Keep / lower account lockout threshold to ___ | Policy | |
| 2 | e.g. Add / tune Wazuh rule for ___ failed logons in ___ minutes | Monitoring | |
| 3 | e.g. Enforce MFA for ___ | Technical | |

## 9. Analyst Sign-Off

| | Name | Date |
|---|---|---|
| Analyst | | |
| Reviewer (if any) | | |

**Distribution / filing:** _Where this report is stored (lab: exercise evidence folder; back up docs to D: per build guide Phase 11)._
