# Misc Challenges

## Overview

| Challenge | Difficulty | Points | Topic |
|-----------|------------|--------|-------|
| [Bootloader](bootloader.md) | Medium | 498 | U-Boot exploitation |

## Challenges

### Bootloader
U-Boot bootloader exploitation challenge involving binary analysis and cryptography.

**Attack chain:**
1. Extract hidden passphrase from binary using `strings`
2. Use passphrase to access U-Boot shell during autoboot
3. Dump memory to find AES-128 encryption key
4. Key contained debug magic values: `1337c0de`, `baadf00d`
5. Decrypt the flag using AES-128 ECB

**Architecture:** ARMv7 32-bit little-endian

**Key Insight:** Debug magic values and hardcoded credentials are often left in binaries.

**Tools used:**
- `strings`, `xxd`, `binwalk`
- Python with `pycryptodome`
