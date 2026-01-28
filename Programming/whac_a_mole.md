# Whac-A-Mole - HeroCTF 2025

**Category:** Programming
**Points:** 234
**Difficulty:** Very Easy

## The Challenge

We're given a server that sends us base64-encoded images of a Whac-A-Mole game and asks us to count how many moles are in each image. We have just 1 second to respond with the correct count. Get 15 rounds right and we get the flag!

## What We're Working With

The images look like this - cartoon moles popping out of a grassy field:

![Mole Example](test_image.png)

Each mole has a brown/tan body and a dark gray head with googly eyes. The background is green grass.

## The Approach

The hint mentioned "color masking" and OpenCV's `connectedComponentsWithStats` function, so the strategy is:

1. **Find the moles by their color** - Moles are brown and dark gray, grass is green
2. **Merge the parts together** - Each mole's head and body might be detected separately
3. **Count the blobs** - Each merged blob = one mole

## The Solution

Here's the key part of the code:

```python
# Detect brown/tan mole bodies
lower_brown = np.array([0, 30, 50], dtype=np.uint8)
upper_brown = np.array([30, 200, 200], dtype=np.uint8)
brown_mask = cv2.inRange(hsv, lower_brown, upper_brown)

# Detect dark gray/black mole heads
lower_dark = np.array([0, 0, 20], dtype=np.uint8)
upper_dark = np.array([180, 80, 100], dtype=np.uint8)
dark_mask = cv2.inRange(hsv, lower_dark, upper_dark)

# Combine both masks
mole_mask = cv2.bitwise_or(brown_mask, dark_mask)

# Merge nearby blobs (head + body = one mole)
mole_mask = cv2.morphologyEx(mole_mask, cv2.MORPH_CLOSE, np.ones((15, 15)))

# Remove tiny noise
mole_mask = cv2.morphologyEx(mole_mask, cv2.MORPH_OPEN, np.ones((3, 3)))

# Count the moles!
num_labels, labels, stats, _ = cv2.connectedComponentsWithStats(mole_mask)
```

### The Tricky Parts

1. **Moles have two colors** - The head is dark gray, the body is brown. We need to detect both and merge them.

2. **The grass at the bottom is noisy** - Some dark patches in the grass get detected. We filter out anything touching the very bottom of the image.

3. **Moles get smaller in later rounds** - Started with `MIN_AREA = 1500` but had to lower it to `400` to catch the tiny moles in rounds 10+.

4. **Network latency is brutal** - The server is in Europe with a 1-second timeout. Sometimes the network is just too slow. Solution? Keep retrying until we get a good connection!

## Running It

```bash
python3 -m venv venv
source venv/bin/activate
pip install opencv-python numpy pwntools

# Run it (might need multiple tries due to network)
while true; do python3 solve.py; done
```

## The Flag

After getting through all 15 rounds:

```
Hero{c0l0r_m4sk1ng_4_c1u5t3r1ng_30cbdb51ae9a289fadcaa7be2f534151}
```

The flag translates to "color masking 4 clustering" - exactly what we did!

## Lessons Learned

- HSV color space is great for color detection (better than RGB)
- Morphological operations (`MORPH_CLOSE`, `MORPH_OPEN`) are super useful for cleaning up masks
- Sometimes the hardest part of a CTF challenge is just network latency
- When in doubt, just keep retrying!
