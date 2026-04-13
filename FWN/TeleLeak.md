# TeleLeak

## Description
The app exposed Spring Boot Actuator and, critically, `/actuator/heapdump`.

The intended bug was that the heap dump leaked live application objects, including the seeded admin account. The login flow hashes the password in JavaScript before sending it, so the stored SHA-256 hex digest is enough to authenticate if it is submitted directly as the password form value.

## Solution
The solve path was to download the heap dump from the exposed actuator endpoint and parse the live `com/example/TeleLeak/User` objects out of the HPROF.

The admin row recovered from memory was:

- `username = admin`
- `role = ROLE_ADMIN`
- `password = f374e70b2d71eb7188c0eda0b6a13d47ca5abd681118de48354f003d8af534f5`

The validator concatenates decimal numbers with no delimiter, which is a cute little annoyance. For each input character it computes `inputChar XOR keyA[i%4] XOR keyB[i%4]`, appends that integer as decimal text, and compares the final string. I solved the missing delimiters by using the known `DawgCTF{...}` format and printable ASCII constraints.

Once the leaked hash was known, the login step was straightforward: submit that hash directly to `/login` as the password value instead of trying to re-derive the plaintext password.

After that, visiting `/admin/dashboard` returned the flag.

## Flag
`Dawgctf{w3b_m3m_Dumpz!}`
