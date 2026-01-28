# HeroCTF 2025 - Operation Pensieve Breach - 1 Writeup

## Challenge Overview

This forensics challenge involves analyzing Windows Domain Controller Security event logs (Security.evtx) to investigate a DCSync attack. The goal is to construct a flag with the following components:

- **sAMAccountName** (lowercase) of the compromised account
- **Timestamp** when the attack began (format: DD/MM/YYYY-HH:MM:SS)
- **Attacker IP address**
- **Last legitimate IP** used to login before the attack

**Flag format:** `Hero{username;DD/MM/YYYY-HH:MM:SS;attacker_ip;legitimate_ip}`

---

## Analysis Methodology

### Tools Used
- `python-evtx` library for parsing Windows Event Log files
- `/home/kali/.local/bin/evtx_dump` CLI tool for faster parsing
- Custom Python scripts for event analysis

### Key Event IDs Analyzed
- **Event 4624**: Successful Logon (contains IP addresses, workstation names, logon types)
- **Event 4662**: Directory Service Access (for DCSync detection using replication GUIDs)
- **Event 4776**: Credential Validation (NTLM authentication)
- **Event 4768/4769**: Kerberos authentication events

### DCSync Detection GUIDs
- DS-Replication-Get-Changes: `1131f6aa-9c07-11d1-f79f-00c04fc2dcd2`
- DS-Replication-Get-Changes-All: `1131f6ad-9c07-11d1-f79f-00c04fc2dcd2`

---

## Findings

### 1. DCSync Event Detection

**Source:** Event ID 4662 with DCSync GUIDs in Security.evtx

**Finding:** The DCSync attack was performed at:
```
2025-11-22 17:09:30.444460+00:00
```

**Performed by:** `MINISTRY$` (machine account in HOGWARTS domain)

This indicates that the attacker leveraged credentials to perform directory replication, which is the hallmark of a DCSync attack.

---

### 2. Compromised Account Identification

**Source:** Event ID 4624 (Successful Logon) analysis

**Finding:** The compromised account is `vagrant`

**Evidence:**
- Timeline shows `vagrant` account logged in legitimately from local IPs
- Then logged in from a suspicious external IP (192.168.56.1) from a different workstation (DESKTOP-7970T2T)
- Shortly after, DCSync was performed

---

### 3. Attack Timeline

| Timestamp | IP Address | Logon Type | Workstation | Status |
|-----------|------------|------------|-------------|--------|
| 2025-11-22 16:36:24 | 127.0.0.1 | 2 (Interactive) | WIN-V8KVVCL47VQ | Legitimate (local) |
| 2025-11-22 16:36:55 | 127.0.0.1 | 2 (Interactive) | WIN-V8KVVCL47VQ | Legitimate (local) |
| 2025-11-22 16:37:07 | ::1 | 3 (Network) | WIN-V8KVVCL47VQ | Legitimate (local) |
| 2025-11-22 16:37:52 | ::1 | 3 (Network) | WIN-V8KVVCL47VQ | Last legitimate login |
| **2025-11-22 16:43:49** | **192.168.56.1** | 3 (Network) | **DESKTOP-7970T2T** | **ATTACK BEGINS** |
| 2025-11-22 17:09:30 | N/A | N/A | N/A | DCSync performed |

---

### 4. Attacker Identification

**Attacker IP:** `192.168.56.1`

**Evidence:**
- This is the VirtualBox host-only network gateway IP
- Login came from workstation `DESKTOP-7970T2T` (not the DC `WIN-V8KVVCL47VQ`)
- First seen at 16:43:49, before the DCSync at 17:09:30

---

### 5. Legitimate IP Analysis

**Challenge:** Finding the "last legitimate IP used to login before the attack"

**Observed legitimate logins before attack:**
- `127.0.0.1` - Local loopback (Type 2 - Interactive)
- `::1` - IPv6 localhost (Type 3 - Network)

Both are local/localhost addresses, logged from the DC itself (WIN-V8KVVCL47VQ).

---

## Flag Attempts and Reasoning

### Attempt 1 (From Previous Session)
```
Hero{vagrant;22/11/2025-16:43:49;192.168.56.1;127.0.0.1}
```
**Reasoning:** 127.0.0.1 was the last non-IPv6 legitimate IP before the attack
**Result:** INCORRECT
**User Feedback:** "i feel 127.0.0.1 is where you are wrong as thats a local ip"

---

### Attempt 2
```
Hero{vagrant;22/11/2025-16:43:49;192.168.56.1;192.168.56.100}
```
**Reasoning:**
- In VirtualBox host-only networks, guest VMs typically get 192.168.56.100+
- The DC (WIN-V8KVVCL47VQ) might have 192.168.56.100 as its network IP
- This would be the "legitimate" external IP before the attacker used 192.168.56.1
**Result:** INCORRECT

---

### Attempt 3
```
Hero{vagrant;22/11/2025-16:43:49;192.168.56.1;::1}
```
**Reasoning:**
- ::1 (IPv6 localhost) was the last IP seen before the malicious 192.168.56.1 login
- The login at 16:37:52 from ::1 was the final legitimate login before attack at 16:43:49
**Result:** INCORRECT

---

## Additional Flag Candidates to Try

### Candidate 4
```
Hero{vagrant;22/11/2025-16:43:49;192.168.56.1;192.168.56.1}
```
**Reasoning:**
- Perhaps the first login from 192.168.56.1 was legitimate (real vagrant user from host)
- Attacker hijacked the session or credentials afterward
- Same IP for both legitimate and attack

### Candidate 5
```
Hero{vagrant;22/11/2025-16:43:49;192.168.56.1;-}
```
**Reasoning:**
- If there was no external legitimate IP, the field might expect a dash
- All legitimate logins were local (127.0.0.1, ::1)

### Candidate 6 (Different timestamp interpretation)
```
Hero{vagrant;22/11/2025-16:37:52;192.168.56.1;192.168.56.1}
```
**Reasoning:**
- 16:37:52 was the last legitimate login (from ::1)
- Maybe the timestamp should be the last legitimate activity, not the first malicious one

---

## Open Questions

1. **What constitutes "legitimate IP"?**
   - Should we consider local IPs (127.0.0.1, ::1) as valid answers?
   - Is there another network IP we missed in the logs?

2. **Timestamp interpretation:**
   - Should the timestamp be when the attack started (16:43:49)?
   - Or when the DCSync was performed (17:09:30)?
   - Or something else entirely?

3. **Are there other event types to check?**
   - Kerberos events (4768, 4769) might show different IPs
   - RDP events might reveal additional connections

---

## Technical Details

### Log File Location
```
/home/kali/heroctf2025/forensics/winevt/Logs/Security.evtx
```

### Analysis Script (analyze.py)
```python
#!/usr/bin/env python3
from Evtx.Evtx import Evtx
from Evtx.Views import evtx_file_xml_view
import xml.etree.ElementTree as ET

DCSYNC_GUIDS = ['1131f6aa-9c07-11d1-f79f-00c04fc2dcd2', '1131f6ad-9c07-11d1-f79f-00c04fc2dcd2']

# Script parses:
# - DCSync events (Event ID 4662 with replication GUIDs)
# - Vagrant logons (Event ID 4624)
# - Administrator logons
```

---

## Summary

| Component | Value | Source |
|-----------|-------|--------|
| Username | vagrant | Event 4624 analysis |
| Attack Timestamp | 22/11/2025-16:43:49 | First 192.168.56.1 login |
| Attacker IP | 192.168.56.1 | Event 4624 - DESKTOP-7970T2T |
| Legitimate IP | **UNKNOWN** | Need to determine correct value |

The main uncertainty remains around the "legitimate IP" field. Based on our analysis, the vagrant account only logged in from local addresses (127.0.0.1, ::1) before the attack from 192.168.56.1.

---

## Lessons Learned

1. **DCSync detection** relies on Event ID 4662 with specific replication GUIDs
2. **VirtualBox networking**: 192.168.56.1 is typically the host machine, guests get 192.168.56.100+
3. **Workstation names** are critical for identifying attack sources (DESKTOP-7970T2T vs WIN-V8KVVCL47VQ)
4. **Local logins** from 127.0.0.1 and ::1 may not count as "legitimate IPs" in the context of network forensics
