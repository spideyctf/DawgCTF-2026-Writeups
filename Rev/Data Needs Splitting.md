# Data Needs Splitting

## Description
The challenge only gave a domain: `data-needs-splitting.umbccd.net`.

Basic HTTP and DNS A lookups did not give anything useful, but the TXT records contained the actual payload: a Base64-encoded JAR split across numbered DNS chunks.

## Solution
The TXT records for `data-needs-splitting.umbccd.net` were prefixed `00` through `16`. I concatenated the chunk bodies in numeric order and Base64-decoded the result to recover a JAR containing:

```text
META-INF/
META-INF/MANIFEST.MF
Loader.class
Main.class
assets/file.dat
```

`Main` loads `/assets/file.dat` through `Loader.defineClass(...)`, and that file turns out to be another Java class: `Validator`.

`Validator.validate()` reads one line of input and checks it against a computed decimal stream. The class uses two long constants:

- `2194307438957234483`
- `148527584754938272`

For each character at index `i`, it computes a repeating XOR mask from those constants and appends the decimal value of `ord(ch) ^ a ^ b`. The final concatenated output is compared against:

```text
145511939249997195145441944550467175145531942549987228145401943650017203145451934650207244145651934650127169
```

The validator concatenates those decimal values with no delimiter, which is the annoying part of the solve. For each input character it computes `inputChar XOR keyA[i%4] XOR keyB[i%4]`, appends that integer as decimal text, and compares the final string. I recovered the missing boundaries using the known `DawgCTF{...}` format and the fact that the flag characters had to stay printable.

That produces four repeating masks:

```text
14483, 19361, 5104, 7292
```

With that, the target stream can be decoded character by character using the standard flag format.

## Flag
`DawgCTF{J@v@_My_B3l0v3d}`
