# HeroCTF 2025 Writeups

[![CTF](https://img.shields.io/badge/CTF-HeroCTF%202025-blue)](https://ctftime.org)
[![Challenges](https://img.shields.io/badge/Challenges-8-green)]()
[![Categories](https://img.shields.io/badge/Categories-6-orange)]()

Writeups for challenges solved during **HeroCTF 2025**.

---

## Challenge Overview

| Category | Challenge | Difficulty | Points | Status |
|----------|-----------|------------|--------|--------|
| Web | [Tomwhat](Web/tomwhat.md) | Easy | 379 | Solved |
| Web | [SAMLevinson](Web/samlevinson.md) | Medium | 445 | Solved |
| Web | [Revoked](Web/revoked.md) | Medium | - | Solved |
| Reverse Engineering | [The Obsidian Optimizer](Reverse_Engineering/the_obsidian_optimizer.md) | Hard | 500 | In Progress |
| Forensics | [Operation Pensieve Breach](Forensics/operation_pensieve_breach.md) | - | - | In Progress |
| Mobile | [Freeda Native Hook](Mobile/freeda_native_hook.md) | Hard | 298 | Solved |
| Misc | [Bootloader](Misc/bootloader.md) | Medium | 498 | Solved |
| Programming | [Whac-A-Mole](Programming/whac_a_mole.md) | Very Easy | 234 | Solved |

---

## Categories

### Web (3 challenges)

- **[Tomwhat](Web/tomwhat.md)** - Exploiting Tomcat's shared session configuration and the examples webapp to bypass username filtering
- **[SAMLevinson](Web/samlevinson.md)** - CVE-2022-41912 exploitation in crewjam/saml Go library via assertion injection
- **[Revoked](Web/revoked.md)** - SQL injection combined with JWT revocation bypass using base64 padding tricks

### Reverse Engineering (1 challenge)

- **[The Obsidian Optimizer](Reverse_Engineering/the_obsidian_optimizer.md)** - Binary analysis challenge involving JIT compilation and runtime code modification

### Forensics (1 challenge)

- **[Operation Pensieve Breach](Forensics/operation_pensieve_breach.md)** - Windows Security event log analysis to investigate a DCSync attack on a Domain Controller

### Mobile (1 challenge)

- **[Freeda Native Hook](Mobile/freeda_native_hook.md)** - Android APK analysis with native library reverse engineering to extract the flag without Frida

### Misc (1 challenge)

- **[Bootloader](Misc/bootloader.md)** - U-Boot bootloader exploitation: finding hidden passphrases, memory dumping, and AES decryption

### Programming (1 challenge)

- **[Whac-A-Mole](Programming/whac_a_mole.md)** - Image processing challenge using OpenCV color masking and connected components analysis

---

## Techniques & Tools Used

### Exploitation Techniques
- Session hijacking via shared Tomcat sessions
- SAML assertion injection (CVE-2022-41912)
- SQL injection with UNION-based data extraction
- JWT revocation bypass via base64 padding
- Bootloader shell access and memory dumping
- Native library reverse engineering

### Tools
| Category | Tools |
|----------|-------|
| Web | `curl`, `Burp Suite`, Python `requests` |
| Reverse Engineering | `radare2`, `strings`, `Binary Ninja` |
| Forensics | `python-evtx`, custom Python scripts |
| Mobile | `unzip`, `radare2`, `strings` |
| Crypto | `pycryptodome` (AES-128 ECB) |
| Programming | `OpenCV`, `numpy`, `pwntools` |

---

## Repository Structure

```
HeroCTF2025_Writeups/
├── README.md
├── Web/
│   ├── tomwhat.md
│   ├── samlevinson.md
│   └── revoked.md
├── Reverse_Engineering/
│   └── the_obsidian_optimizer.md
├── Forensics/
│   └── operation_pensieve_breach.md
├── Mobile/
│   └── freeda_native_hook.md
├── Misc/
│   └── bootloader.md
└── Programming/
    └── whac_a_mole.md
```

---

## Key Takeaways

1. **Defense in Depth Matters** - Multiple challenges showed how bypassing one security control can compromise an entire system (Tomwhat, Revoked)

2. **Keep Dependencies Updated** - SAMLevinson exploited a 2022 CVE that was already patched in the library

3. **String Matching != Secure Comparison** - The JWT revocation bypass demonstrated why exact string matching can fail for encoded data

4. **Static Analysis Works** - Despite hints suggesting dynamic analysis, challenges like Freeda Native Hook were solvable through pure reverse engineering

5. **Debug Values Are Everywhere** - The Bootloader challenge featured classic debug magic values (`1337c0de`, `baadf00d`)

---

## About HeroCTF

[HeroCTF](https://www.heroctf.fr/) is a CTF organized by music students with a passion for music... wait, no, that's someone else. It's a great CTF with well-designed challenges across multiple categories.

---

## License

This repository is for educational purposes. Challenge content and samples belong to the HeroCTF organizers.
