# Cheater Cheater - Hac-Man

## Description
This one looked like a skill issue at first. The challenge was a Pac-Man clone called Hac-Man, and the goal was to hit an absurd high score. After a few minutes of trying it normally, it was pretty clear that wasn’t the intended path.

## Solution
The provided files only included a `description.md`, so I checked the linked repo and found `PacManForCTF.jar`. Since `jar` wasn’t available on PATH, I just treated it like a ZIP and extracted the contents. That gave me two main classes: `SimplePacMan` and `JTextBasket`.

`SimplePacMan` was the easy part. The game only marked you as a winner once the score reached `6942069`, which is obviously not happening through normal play. While looking through the paint logic, I noticed it set the panel name to the current score and then called `getComponents()[0].revalidate()`. That turned out to be the useful bit.

`JTextBasket.revalidate()` was doing the real work. It read the score from the panel name, converted it to a `BigInteger`, calculated `((score * 10) + 1)^4`, and then used that result to derive the AES key and IV. The method then decrypted a Base64 ciphertext:

`6Ach6HiD0JmCc1L+RwxDRzhW3sC1kS6XydgSuWVFpxVXRU8EjfuMxIMoIzMwK/ii`

At that point, the game was basically a crypto challenge wearing a Pac-Man costume. There was no reason to play it out, so I just reproduced the derivation with the winning score and ran the decryption directly.

```js
const crypto = require('crypto');

const score = 6942069n;
const value = ((score * 10n) + 1n) ** 4n;

const dec = value.toString();
const rev = dec.split('').reverse().join('');

const key = Buffer.from(dec, 'hex');
const iv = Buffer.from(rev, 'hex');

const ct = Buffer.from(
  '6Ach6HiD0JmCc1L+RwxDRzhW3sC1kS6XydgSuWVFpxVXRU8EjfuMxIMoIzMwK/ii',
  'base64'
);

const decipher = crypto.createDecipheriv('aes-128-cbc', key, iv);
const pt = Buffer.concat([decipher.update(ct), decipher.final()]);

console.log(pt.toString('utf8'));
```

That produced the flag:

`DawgCTF{ch3at3R_ch34t3r_pumk1n_34t3r!}`