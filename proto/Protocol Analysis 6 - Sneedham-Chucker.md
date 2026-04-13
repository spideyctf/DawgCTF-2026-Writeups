# Protocol Analysis 6: Sneedham-Chucker

## Description
This challenge was a Needham-Schroeder-style public-key protocol between Sneed and Chuck. The bug was the classic man-in-the-middle issue: Chuck accepted Sneed's encrypted first message as long as it decrypted correctly under Chuck's key, but the protocol did not bind the responder's identity strongly enough to stop relaying through an attacker-controlled keypair.

## Solution
The attack was to insert myself as the middleman with my own keypair and a harmless certificate name like `cowboy`. From there, I could decrypt Alice/Sneed's messages, forward the parts Chuck expected, and bounce the responses back and forth until I recovered the final symmetric ciphertext.

The flow was:

1. Generate an attacker keypair.
2. Generate a certificate for a harmless name such as `cowboy`.
3. Start a fresh model 6 instance.
4. Ask Chuck for his public key and cert.
5. Send Sneed my attacker public key and cert.
6. Decrypt Sneed's first reply to recover `nA` and Sneed's public key.
7. Re-encrypt that exact plaintext to Chuck and forward it.
8. Forward Chuck's response back to Sneed unchanged.
9. Decrypt Sneed's next response to recover `nB`.
10. Re-encrypt `nB` to Chuck and send it.
11. Decrypt Chuck's final symmetric ciphertext with the derived key.

The commands were:

```bash
curl -sS -X POST 'https://protocols.live/util/gen_asym_key_pair' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":""}'
```

That returns the attacker keypair. I kept the public and private values from the response.

```bash
curl -sS -X POST 'https://protocols.live/util/get_cert' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_PUBLIC_KEY_HERE|n:cowboy"}'
```

Then I started the model 6 instance:

```bash
curl -sS -X POST 'https://protocols.live/model/6' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

Chuck's opening message gave me his public key and cert.

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":""}'
```

I sent Sneed my attacker public key and cert instead of a normal participant identity:

```bash
curl -sS -X POST 'https://protocols.live/alice' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"k:YOUR_PUBLIC_KEY_HERE|n:cowboy|k:YOUR_CERT_HERE"}'
```

That produced Sneed's first encrypted reply. I decrypted it with my private key to recover `nA` and Sneed's public key:

```bash
curl -sS -X POST 'https://protocols.live/util/asym_decrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_PRIVATE_KEY_HERE|YOUR_ALICE_MESSAGE_HERE"}'
```

Then I re-encrypted that exact plaintext to Chuck's public key and forwarded it:

```bash
curl -sS -X POST 'https://protocols.live/util/asym_encrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_CHUCK_PUBLIC_KEY_HERE|t:YOUR_DECRYPTED_PLAINTEXT_HERE"}'
```

Chuck's reply went back to Sneed unchanged:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"YOUR_REENCRYPTED_MESSAGE_HERE"}'
```

Sneed then sent the next encrypted message. I decrypted that too to recover `nB`:

```bash
curl -sS -X POST 'https://protocols.live/alice' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"YOUR_BOB_RESPONSE_HERE"}'
```

```bash
curl -sS -X POST 'https://protocols.live/util/asym_decrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_PRIVATE_KEY_HERE|YOUR_SECOND_ALICE_MESSAGE_HERE"}'
```

After that, I re-encrypted `nB` to Chuck and sent it back:

```bash
curl -sS -X POST 'https://protocols.live/util/asym_encrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_CHUCK_PUBLIC_KEY_HERE|t:YOUR_DECRYPTED_NB_HERE"}'
```

Chuck returned the final symmetric ciphertext.

At that point the shared symmetric key was derived as:

`sha256((nA + nB).encode()).hexdigest()`

and the nonce was the first 24 hex characters of that digest.

The final decrypt used the symmetric utility:

```bash
curl -sS -X POST 'https://protocols.live/util/sym_decrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_SHA256_HEX_KEY_HERE|d:YOUR_24_HEX_NONCE_HERE|d:YOUR_FINAL_CIPHERTEXT_HERE"}'
```

That recovered the flag.

## Flag
`DawgCTF{FORM3RLY_S3CUR3}`
