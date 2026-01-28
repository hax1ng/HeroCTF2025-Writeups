# Mobile Challenges

## Overview

| Challenge | Difficulty | Points | Platform |
|-----------|------------|--------|----------|
| [Freeda Native Hook](freeda_native_hook.md) | Hard | 298 | Android |

## Challenges

### Freeda Native Hook
Android APK reverse engineering challenge. The app contains a "vault" protected by root detection.

**Intended solution:** Use Frida to hook native functions and bypass root detection.

**Alternative solution:** Static analysis of `libv3.so` to reverse engineer the decryption algorithm:
- Two lookup tables (48 bytes each)
- XOR operations with magic key `0x5f9d7bc3`
- Bitwise NOT and rotate-right operations

**Key Insight:** The hint said "don't waste time on static analysis" - but static analysis was actually faster than setting up a dynamic analysis environment.

**Tools used:**
- `radare2` for disassembly
- Python for implementing the decryption
