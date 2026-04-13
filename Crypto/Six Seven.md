# Six Seven

## Description
We were given a Python script, `chall.py`, and a ciphertext file, `output(1).txt`. The hint about “streaming” pointed toward a stream cipher.

Inspecting the code showed that the flag was encrypted with a custom keystream generator. The keystream started from a single random byte and every later byte was generated deterministically from the previous one.

## Solution
The main weakness was that the entire keystream depended on only one byte of entropy. That means there were only 256 possible seeds, which makes the cipher easy to brute-force.

The flag format was also known: `DawgCTF{...}`. That made the search even easier, since we only had to test candidates that decrypted to something starting with the expected prefix.

The solve was straightforward:

1. Convert the ciphertext from hex to bytes.
2. Try every possible starting byte from `0` to `255`.
3. Rebuild the keystream using the same `gen()` function from the script.
4. XOR the keystream with the ciphertext.
5. Check whether the result begins with `DawgCTF{`.

Only one seed produced a valid plaintext.

## Flag
`DawgCTF{please_use_secrets_in_your_stream_ciphers_69bfe194af43f0cd}`
