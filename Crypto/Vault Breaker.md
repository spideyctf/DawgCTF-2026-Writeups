# Vault Breaker

## Description
We were given a PDF document filled with a bunch of strange, cryptic glyphs.

## Solution
The fastest path here was visual recognition rather than PDF forensics. The glyphs were not random noise or hidden metadata; they were a pigpen-style substitution cipher, specifically the Dada Urka cipher.

Once the pattern was identified, the content was easy to decode by feeding the symbols into dcode.fr and using its visual cipher solver. That gave the plaintext directly without needing to build a custom extractor or dig through the PDF structure.

## Flag
`DawgCTF{EXTREMELYLONGPASSWORD}`
