# HeroCTF 2025 - Bootloader Writeup

**Category:** Misc
**Difficulty:** Medium (498 points)
**Author:** Thib / Haxor

## TL;DR

Find a hidden passphrase in a U-Boot binary, use it to access the bootloader shell, dump memory to find an AES key, decrypt the flag.

**Flag:** `Hero{SUCC3SSFULLY_3XPL0173D_B00TL04D3R}`

---

## The Challenge

We're given a U-Boot bootloader binary (`u-boot.bin`) and a service to connect to. The description tells us:
- Architecture: ARMv7 32-bit little-endian
- Encryption: AES-128 ECB

When we connect to the service, it boots up and spits out an encrypted flag:

```
Press passphrase to stop autoboot, or wait 5 seconds to start boot
## Starting application at 0x40200000 ...
Boot completed, here is your flag : CE04188B3AA1F39921E5ABBCB0BD7531BB723B6ECA66C3FEDCA81C587E8588350C1035DA0D1C58E6868FE8E46CFC7551
```

So we have an encrypted blob, and we need to find the key to decrypt it. Easy, right? (Spoiler: it took a while)

---

## Step 1: Poking Around the Binary

First thing I did was throw `strings` at the binary to see what's inside:

```bash
strings u-boot.bin | grep -i passphrase
```

Found this interesting line:
```
Press passphrase to stop autoboot, or wait %d seconds to start boot
```

So the bootloader wants a passphrase to stop autoboot. If we can find it, maybe we get a shell!

Looking around that area of the binary, I found something juicy right before that message:

```
bFoL^GMSThEpSPVX2LU@Zx^58M$h!nMaoRBzu7Wa
```

That's 40 random-looking characters sitting right before the "Press passphrase" string. Suspicious!

---

## Step 2: Getting a Shell

I wrote a quick Python script to connect and send that passphrase at the right moment:

```python
import socket
import time

passphrase = "bFoL^GMSThEpSPVX2LU@Zx^58M$h!nMaoRBzu7Wa"

s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
s.connect(('dyn01.heroctf.fr', 13413))

# Wait for the autoboot prompt, then send passphrase
s.send(b"\n")
time.sleep(0.5)

# ... wait for "stop autoboot" message ...
s.send(passphrase.encode())
```

And boom - we get a U-Boot shell prompt:
```
=>
```

Now we're cooking!

---

## Step 3: Memory Hunting

The bootloader runs `go 0x40200000` which jumps to firmware at that address. The environment variables told us:
- `fwaddr=0x40200000` (where firmware lives)
- `fwsize=0x00000B30` (firmware is ~2.8KB)

So I dumped that memory region:

```
=> md 0x40200a00 0x58
```

And found some interesting stuff:

```
40200af0: e12fff1e 746f6f42 6d6f6320 74656c70  ../.Boot complet
40200b00: 202c6465 65726568 20736920 72756f79  ed, here is your
40200b10: 616c6620 203a2067 00000000 33323130   flag : ....0123
40200b20: 37363534 42413938 46454443 00000000  456789ABCDEF....
40200b30: 0000000a dec03713 0df0adba 42424242  .....7......BBBB
40200b40: 66778899 4c51466b 60767058 70701060  ..wfkFQLXpv``.pp
```

See those bytes at `0x40200b34`? Let me translate from little-endian:
- `dec03713` → `1337c0de` (leet code!)
- `0df0adba` → `baadf00d` (bad food - classic debug magic)
- `42424242` → `BBBB`
- `99887766` → just some bytes

That's gotta be the key!

---

## Step 4: Decryption Time

```python
from Crypto.Cipher import AES

enc_flag = bytes.fromhex("CE04188B3AA1F39921E5ABBCB0BD7531BB723B6ECA66C3FEDCA81C587E8588350C1035DA0D1C58E6868FE8E46CFC7551")

key = bytes.fromhex("1337c0debaadf00d4242424299887766")

cipher = AES.new(key, AES.MODE_ECB)
print(cipher.decrypt(enc_flag))
```

Output:
```
b'Hero{SUCC3SSFULLY_3XPL0173D_B00TL04D3R}\x00\x00\x00\x00\x00\x00\x00\x00\x00'
```

---

## What I Learned

1. **Check strings around interesting messages** - the passphrase was literally sitting right before the prompt that asked for it

2. **Debug magic values are everywhere** - `1337c0de`, `baadf00d`, `deadbeef`, `cafebabe` - developers love their hex jokes

3. **U-Boot is pretty hackable** - once you're in the shell, you can dump memory, modify environment variables, and generally do whatever you want

4. **Little-endian is annoying** - ARM stores bytes backwards, so `dec03713` in memory is actually `1337c0de` as a value

---

## Tools Used

- Python with pycryptodome
- `strings`, `xxd`, `binwalk` for binary analysis
- netcat for initial poking
- Patience (lots of it)

---

## Flag

```
Hero{SUCC3SSFULLY_3XPL0173D_B00TL04D3R}
```

GG to the challenge author - this was a fun one that combined binary analysis, bootloader exploitation, and crypto in a nice package!
