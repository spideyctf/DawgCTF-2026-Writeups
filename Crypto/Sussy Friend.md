# Sussy Friend

## Description
I stumbled across these Among Us pics on my friend’s PC, and he said they were super important. The goal was to figure out what they meant. The flag format was capital letters, like `DawgCTF{HELLOFRIEND}`.

## Solution
This challenge was really visual cryptography disguised as a meme. The Among Us images contained a hidden message encoded through the crewmates' colors and block arrangement.

The pattern matches the Hexahue cipher, which uses combinations of six colors arranged in small grids to represent letters of the alphabet. Instead of translating every block by hand, I identified the cipher type and decoded it with a Hexahue decoder on dcode.fr.

That recovered the plaintext directly.

## Flag
`DawgCTF{C0L0R5AREFUN}`
