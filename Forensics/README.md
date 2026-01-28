# Forensics Challenges

## Overview

| Challenge | Difficulty | Points | Status |
|-----------|------------|--------|--------|
| [Operation Pensieve Breach](operation_pensieve_breach.md) | - | - | In Progress |

## Challenges

### Operation Pensieve Breach
Windows Domain Controller forensics challenge involving DCSync attack investigation.

**Analysis involves:**
- Windows Security event logs (Security.evtx)
- Event ID 4624 (Successful Logon)
- Event ID 4662 (Directory Service Access)
- DCSync detection via replication GUIDs

**Key findings:**
- Compromised account: `vagrant`
- Attacker IP: `192.168.56.1`
- DCSync timestamp identified via Event 4662

**Tools used:**
- `python-evtx` library
- Custom Python analysis scripts
