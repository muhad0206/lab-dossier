# Authorized Lab Dossier

**Author:** Muhad M
**Scope:** Two systems in a personal, isolated training lab
**Test window:** 29 December 2026, 18:00 to 30 December 2026, 22:00 (IST)

Status note: Items marked **[confirm]** must be checked against the actual lab before submission. Only claim tests that were actually run.

---

## 1. Authorized Asset Inventory

| asset_id | asset_name | owner | environment | ip_or_url | testing_allowed | excluded_actions | approved_window | trust_boundary | identities | data_classes | evidence_classification |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LAB-01 | Local training web app | RabTech lab | Isolated localhost | http://127.0.0.1:8080 | Yes | No denial of service or third-party scanning | 29 Dec 2026 18:00 to 30 Dec 2026 22:00 IST | Host user session to local web server | Anonymous visitor; lab test user **[confirm]** | Lab test credentials; sample app records **[confirm]** | Confidential training evidence |
| LAB-02 | Deliberately vulnerable VM | RabTech lab | Private host-only network | 192.168.56.20 | Yes | No persistence or outbound traffic | 29 Dec 2026 18:00 to 30 Dec 2026 22:00 IST | Host to VM over host-only network | VM local user accounts (lab only) **[confirm]** | OS account data; service configuration; lab flags **[confirm]** | Confidential training evidence |

---

## 2. Data-Flow Diagram

```
 [Tester browser / terminal]  (Host machine, user session)
          |
          |  HTTP  (trust boundary: host -> localhost)
          v
 [LAB-01: local web app 127.0.0.1:8080]
          |
          |  (reads/writes app data)
          v
 [App data store]  (same host)

 [Tester terminal on host]
          |
          |  SSH/HTTP  (trust boundary: host -> host-only network)
          v
 [LAB-02: vulnerable VM 192.168.56.20]  (private host-only network)
          |
          X  No outbound traffic permitted (trust boundary: VM -> internet)
```

Trust boundaries:
1. Host session to LAB-01 (localhost only, not reachable from other machines)
2. Host to LAB-02 across the host-only network
3. LAB-02 to the internet (blocked; no outbound traffic allowed)

---

## 3. STRIDE Register

Ranking: High / Medium / Low, based on impact to the lab and the evidence.

| ID | Component | Threat (STRIDE) | Abuse case | Severity | Mitigation (ranked) | Tested? |
|---|---|---|---|---|---|---|
| T1 | LAB-01 login | Spoofing | Attacker guesses or reuses lab test credentials | Medium | 1. Use unique lab credentials. 2. Lock out after repeated failures. | **[confirm]** |
| T2 | LAB-01 input handling | Tampering | Crafted input modifies app data | High | 1. Validate and encode input. 2. Use parameterized queries. | **[confirm]** |
| T3 | LAB-01 logs | Repudiation | Actions are not recorded, so test activity cannot be traced | Low | 1. Enable request logging. 2. Store logs with the evidence. | **[confirm]** |
| T4 | LAB-01 responses | Information disclosure | Error messages reveal stack traces or file paths | Medium | 1. Show generic error pages. 2. Disable debug mode. | **[confirm]** |
| T5 | LAB-01 availability | Denial of service | Flooding the app with requests | Medium | 1. Rate limiting. **Not tested: DoS is excluded by the rules of engagement.** | No (excluded) |
| T6 | LAB-01 access control | Elevation of privilege | Anonymous user reaches admin functions | High | 1. Enforce server-side authorization checks. 2. Deny by default. | **[confirm]** |
| T7 | LAB-02 services | Spoofing | Weak or default VM account credentials | High | 1. Change default passwords. 2. Restrict login to the host-only network. | **[confirm]** |
| T8 | LAB-02 files | Tampering | Modification of service configuration | Medium | 1. Restrict file permissions. 2. Snapshot before testing. | **[confirm]** |
| T9 | LAB-02 network | Information disclosure | Open ports reveal running services | Medium | 1. Close unused ports. 2. Limit access to the host. | **[confirm]** |
| T10 | LAB-02 persistence | Elevation of privilege | Privilege escalation to root | High | 1. Patch or misconfigure only as intended for the lab. 2. Restore snapshot after testing. | **[confirm]** |
| T11 | LAB-02 outbound | Information disclosure | Data leaves the VM to the internet | High | 1. Block outbound traffic at the host firewall. **Persistence and outbound traffic are excluded.** | No (excluded) |

Note on T11 and T5: These are documented threats, but the rules of engagement exclude them from testing. They're included for completeness.

---

## 4. Rules of Engagement

1. **Scope.** Testing is limited to LAB-01 (127.0.0.1:8080) and LAB-02 (192.168.56.20). Nothing else on any network is in scope.
2. **Authorization.** The author owns both systems and is authorized to test them. Signed: Muhad M, 29 December 2026.
3. **Test window.** 29 December 2026, 18:00 to 30 December 2026, 22:00 (IST). Testing outside this window is not permitted.
4. **Excluded actions.** No denial of service against either asset. No third-party scanning. No persistence mechanisms on LAB-02. No outbound traffic from LAB-02.
5. **Evidence handling.** All evidence is classified as Confidential training evidence. It is stored on the lab host or an encrypted drive. Credentials, hashes, and internal addresses are removed from any public material.
6. **Escalation.** If a finding affects a system outside scope, or testing causes instability, stop and notify **[escalation contact name and method]**.
7. **Stop conditions.** Stop immediately if a system outside scope is reached, the lab host is unresponsive for more than 10 minutes, or any real personal data is encountered.
8. **Reset.** Snapshot LAB-02 before testing and restore it afterward.

---

## 5. Evidence Summary

Public summary of testing performed **[confirm, list only what was actually done]**:

- Asset inventory completed for LAB-01 and LAB-02.
- Data-flow diagram drawn with three trust boundaries.
- STRIDE register completed with ranked mitigations.
- Rules of engagement written and followed.
- Redacted screenshots: **[attach if available]**
