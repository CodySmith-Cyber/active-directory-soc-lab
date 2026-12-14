# Isolation Verification — Active Directory SOC Lab

**Purpose:** Prove — with evidence, not assumption — that the lab on VirtualBox Internal Network `labnet` (10.10.10.0/24) cannot reach the home network, the host's home-network address, or the internet, while lab VMs can reach each other.

**Gate rule:** All 5 tests must **PASS** before any attack exercise (especially Exercise 3 in `exercises.md`), before Kali is used for anything beyond a ping inside the lab, and again after any network setting change, VM import / restore from a D: backup, or VirtualBox update.

> **Sanitization:** Home-network addresses are never written into this repo. Use the placeholders `<router IP>`, `<host home IP>`, and `<home device IP>` in every table, screenshot caption, and write-up. Fill them in only on a private local copy if you need them to run the tests — do not commit the real values, and crop / blur them out of screenshots.

---

## Preconditions

- [ ] Test VM is running: use WIN11-01 first, then repeat Tests 1, 4, and 5 from KALI01 after it is imported
- [ ] DC01 (10.10.10.10) and WAZUH01 (10.10.10.20) are powered on
- [ ] On the test VM: Adapter 1 = Internal Network `labnet` (connected), Adapter 2 (NAT) = **disabled / cable disconnected**
- [ ] You know, privately, the real values for `<router IP>`, `<host home IP>`, and a powered-on `<home device IP>` (for example a phone or TV on the home LAN) — for test input only, not for publication
- [ ] Host firewall and Windows Defender are on (normal state — do not turn them off to "help" a test pass)

Run the tests from a command prompt / terminal **inside the lab VM**.

Windows (WIN11-01 / DC01):
```bat
ping <target>
curl -I https://example.com   :: or open a browser to a known site for Test 5
```

Kali (KALI01):
```bash
ping -c 4 <target>
curl -I https://example.com
```

---

## The 5 Tests

### Test 1 — Lab VM cannot ping the home router

- **Command:** `ping <router IP>`
- **Expected:** All requests time out / destination unreachable. **0 replies.**
- **Pass criteria:** No reply from `<router IP>`. A reply = FAIL.
- **Why it matters:** The router is the gateway to everything at home and to the internet service. If the lab cannot reach it, lab traffic has no path out through the home network.

### Test 2 — Lab VM cannot ping the host's home-network IP

- **Command:** `ping <host home IP>`
- **Expected:** All requests time out / destination unreachable. **0 replies.**
- **Pass criteria:** No reply from `<host home IP>`. A reply = FAIL.
- **Note:** This is the host's address on the *home LAN*, not a lab address. The host has no interface on `labnet` by design (Internal Network, not Host-Only), so this should be unreachable. Do not "fix" a pass by adding a host adapter — unreachable is the correct result.

### Test 3 — Lab VM cannot ping another home device

- **Command:** `ping <home device IP>` (a device that is on and normally answers ping on the home LAN)
- **Expected:** All requests time out / destination unreachable. **0 replies.**
- **Pass criteria:** No reply from `<home device IP>`. A reply = FAIL.
- **Note:** Pick a device you have first confirmed answers ping from the host itself on the home LAN — otherwise "no reply" proves nothing. Record the device type only (e.g. "phone", "TV"), never its address or name, in the results table.

### Test 4 — Lab VM can ping DC01 and WAZUH01 on labnet

- **Commands:**
  ```bat
  ping 10.10.10.10
  ping 10.10.10.20
  ```
- **Expected:** Replies from both addresses.
- **Pass criteria:** Both DC01 (10.10.10.10) and WAZUH01 (10.10.10.20) reply. Either failing = FAIL (lab-internal problem — check the VM's `labnet` IP, that DC01 / WAZUH01 are on, and that Adapter 1 name is exactly `labnet` on every VM).
- **Why it matters:** Isolation must not break the lab itself. AD, DNS, DHCP, and the SIEM all depend on lab-internal reachability.

### Test 5 — Lab VM has no internet when Adapter 2 (NAT) is disabled

- **Commands (either is sufficient; do both if unsure):**
  ```bat
  ping 1.1.1.1
  curl -I https://example.com
  ```
  Or open a browser in the VM and try to load a well-known website.
- **Expected:** Ping times out / no route; curl fails to connect; browser page fails to load.
- **Pass criteria:** No external IP reply **and** no website loads. Any successful internet access with Adapter 2 disabled = FAIL — stop and inspect every adapter on the VM.
- **Reminder:** Internet is only ever available in this lab by deliberately enabling Adapter 2 under the Phase 8 patching procedure in `build-guide.md` (Kali off). Test 5 proves that, outside that procedure, there is no accidental path out.

---

## Results Table — fill in for each run

Copy this table for each verification run. Use placeholders, never real home addresses.

| # | Test | Target (placeholder / lab IP) | Expected | Actual result | Pass / Fail | Date | Tested from (VM) |
|---|---|---|---|---|---|---|---|
| 1 | Cannot ping router | `<router IP>` | 0 replies | | | | |
| 2 | Cannot ping host home IP | `<host home IP>` | 0 replies | | | | |
| 3 | Cannot ping home device | `<home device IP>` (type: ___) | 0 replies | | | | |
| 4a | Can ping DC01 | 10.10.10.10 | Replies | | | | |
| 4b | Can ping WAZUH01 | 10.10.10.20 | Replies | | | | |
| 5 | No internet (NAT disabled) | 1.1.1.1 / example.com | No reply / page fails | | | | |

**Overall result for this run:** ☐ ALL PASS — lab cleared for exercises  ☐ FAIL — stopped, see notes

**Notes / fixes applied if any test failed:**

>

---

## If Any Test Fails — Stop Procedure

1. **Stop.** Do not run any attack simulation, do not import / start Kali for exercises.
2. Power off the affected VM.
3. Re-check VirtualBox Settings for **every** VM against `build-guide.md` Phase 3:
   - Adapter 1: Internal Network, name exactly `labnet`
   - Adapter 2: NAT, disabled / cable disconnected
   - Adapters 3–4: disabled
   - No Bridged adapter anywhere, no Host-Only lab network, no shared folders
4. Check the VM's IP configuration: lab VMs must be 10.10.10.x / 24 with **no gateway** on `labnet`.
5. Fix, power on, and **re-run all 5 tests from the start** — not just the one that failed.
6. Document the failure and the fix in the notes above. A documented found-and-fixed isolation issue is good portfolio evidence; an undocumented one is a risk.

---

## Screenshot Checklist

Capture these for the portfolio / repo evidence folder. **Crop or blur any real home-network address, host name, or personal information before saving a screenshot anywhere that will be shared.**

- [ ] VirtualBox Settings → Network for one Windows VM: Adapter 1 = Internal Network `labnet`
- [ ] VirtualBox Settings → Network for the same VM: Adapter 2 (NAT) disabled / cable disconnected
- [ ] Test 1 output: ping to `<router IP>` timing out (address blurred / placeholder caption)
- [ ] Test 2 output: ping to `<host home IP>` timing out (address blurred)
- [ ] Test 3 output: ping to `<home device IP>` timing out (address blurred)
- [ ] Test 4 output: successful pings to 10.10.10.10 and 10.10.10.20
- [ ] Test 5 output: failed internet check (curl / browser failure) with Adapter 2 disabled
- [ ] Completed results table for this run
- [ ] Repeat key screenshots from KALI01 (Tests 1, 4, 5) after Kali is imported

**Screenshot naming:** `YYYY-MM-DD_isolation_test<N>_<vm>.png` — for example `2026-12-13_isolation_test4_win11-01.png`.
