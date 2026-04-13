# Dust to Dust

## Description
We were given `encoder.c` and `output.txt`. The encoder only implements level 1 compression, so the goal was to reverse that step and reconstruct the original bitmap.

## Solution
`encoder.c` reads the input as rows of `0` and `1` characters. It expects each row length to be a multiple of 3 and the total number of rows to be a multiple of 2.

The compression logic works on each `2x3` block:

```c
buffer[0] = arr[l*2][w*3];
buffer[1] = arr[l*2][w*3 + 1];
buffer[2] = arr[l*2][w*3 + 2];
buffer[3] = arr[l*2 + 1][w*3];
buffer[4] = arr[l*2 + 1][w*3 + 1];
buffer[5] = arr[l*2 + 1][w*3 + 2];
```

Those six bits are interpreted as a binary value and then stored as a printable character:

```c
c = (char)(0b00100000 + bin);
```

Each compressed row is written out, followed by `}`. The whole file ends with `~`.

To decompress it, I split `output.txt` on `}` and ignored the trailing `~`. For each character, I subtracted `0x20`, converted the result back to 6 bits, and expanded those bits into the original `2x3` block. Doing that for every row reconstructs the bitmap.

A short solver was enough to rebuild the image:

```python
from pathlib import Path


data = Path("output.txt").read_text()
assert data.endswith("~")

rows = data[:-1].split("}")
if rows and rows[-1] == "":
    rows.pop()

decoded = []
for row in rows:
    top = []
    bottom = []
    for ch in row:
        value = ord(ch) - 0x20
        bits = f"{value:06b}"
        top.append(bits[:3])
        bottom.append(bits[3:])
    decoded.append("".join(top))
    decoded.append("".join(bottom))

Path("recovered_bits.txt").write_text("\n".join(decoded) + "\n")

height = len(decoded)
width = len(decoded[0])

with open("recovered.pbm", "w") as f:
    f.write(f"P1\n{width} {height}\n")
    for line in decoded:
        f.write(" ".join(line) + "\n")
```

Running that reconstructs the original `198 x 100` monochrome bitmap. Rendering the PBM reveals the flag visually.

## Flag
`DawgCTF{Th1s_w4s_1nspIr3d_By_UND3RT4L3!}`
