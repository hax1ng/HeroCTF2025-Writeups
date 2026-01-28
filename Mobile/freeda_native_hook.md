# HeroCTF 2025 - Freeda Native Hook

**Category:** Mobile (Android)
**Difficulty:** Hard
**Points:** 298

## The Challenge

We're given an Android APK file called `app-ctf.apk`. The description tells us it's a "vault" app with a password, and mentions something about root detection and native libraries. The hint says "don't waste too much time statically analyzing" - but spoiler alert, that's exactly what I did anyway!

## First Look

After unzipping the APK, I found the interesting stuff in the `lib` folder - two native libraries:

- `libv3.so` - The main brain of the operation
- `libtoolChecker.so` - A root detection library (RootBeer)

The app checks if your phone is rooted before giving up the flag. Classic Android security move.

## Digging Into the Native Code

Using `strings` on `libv3.so` revealed some juicy function names:

```
check_root
get_flag
Root detected - flag unavailable
```

So there's a `get_flag` function that returns "Root detected - flag unavailable" if you're on a rooted device. The challenge wants us to bypass this with Frida... but I took a different route.

## The Lazy Hacker's Approach

Instead of setting up an Android emulator and Frida (ain't nobody got time for that), I decided to just reverse engineer the decryption algorithm directly.

Using radare2, I found that `get_flag` does this:
1. Checks if device is rooted
2. If not rooted, calls a decryption function
3. Returns the decrypted flag

The decryption function was gnarly - a big switch statement with 11 cases that looked like it was designed to scare people away. But patterns emerged...

## Cracking the Code

After staring at assembly for way too long, I figured out the algorithm:

1. There are two lookup tables (48 bytes each) baked into the binary
2. There's a magic key: `0x5f9d7bc3`
3. For each character position (0-47):
   - Grab bytes from both tables at a calculated index
   - XOR them together
   - XOR with part of the magic key
   - Flip all the bits (NOT)
   - Rotate the bits right by a small amount

## The Python Solution

```python
TABLE1 = bytes.fromhex("171105b3c142d01e387c6b4e227590a3...")
TABLE2 = bytes.fromhex("31d91f31891339b22debb6d7af6d5692...")
KEY = 0x5f9d7bc3

def ror8(val, n):
    """Rotate right 8-bit value"""
    n = n % 8
    return ((val >> n) | (val << (8 - n))) & 0xFF

flag = bytearray(48)
key_bytes = KEY.to_bytes(4, 'little')

for i in range(48):
    table_idx = (i * 29 + 7) % 48
    val = TABLE1[table_idx] ^ TABLE2[table_idx] ^ key_bytes[i & 3]
    val = (~val) & 0xFF
    val = ror8(val, (i % 7) + 1)
    flag[i] = val

print(flag.decode())
```

## The Flag

```
Hero{F1NAL_57EP_Y0U_KN0W_H0W_TO_R3V3R53_4NDR01D}
```

## Lessons Learned

1. Sometimes the "intended" solution isn't the only solution
2. Native libraries on Android are just regular ELF binaries - you can analyze them like any other
3. Obfuscated code often has patterns if you look hard enough
4. The challenge said not to waste time on static analysis... but it only took me like 30 minutes to crack it this way

## Tools Used

- `unzip` - To extract the APK
- `strings` - Quick peek at what's inside
- `radare2` - For the heavy lifting reverse engineering
- `Python` - To implement the decryption

## Alternative Solution (The Intended Way)

If you wanted to do this "properly" with Frida:

1. Install the APK on a rooted Android device/emulator
2. Use Frida to hook either:
   - `get_flag()` and print its return value
   - `check_root()` and make it always return "not rooted"
   - `memcmp()` to see what the flag is being compared against
3. Enter any password in the app to trigger the comparison
4. Read the flag from Frida's output

But where's the fun in that when you can just read assembly? 😄
