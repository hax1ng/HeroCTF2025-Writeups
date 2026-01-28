# Programming Challenges

## Overview

| Challenge | Difficulty | Points | Topic |
|-----------|------------|--------|-------|
| [Whac-A-Mole](whac_a_mole.md) | Very Easy | 234 | Image processing |

## Challenges

### Whac-A-Mole
Automated image processing challenge - count moles in base64-encoded images within 1 second per round.

**Solution approach:**
1. HSV color space conversion
2. Color masking for brown (body) and dark gray (head)
3. Morphological operations to merge nearby blobs
4. `cv2.connectedComponentsWithStats()` for counting

**Challenges faced:**
- Moles have two distinct colors (head vs body)
- Grass creates noise at bottom of images
- Mole sizes decrease in later rounds
- Network latency with 1-second timeout

**Tools used:**
- OpenCV (`cv2`)
- NumPy
- pwntools for networking
