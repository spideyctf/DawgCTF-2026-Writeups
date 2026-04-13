# Protocol Analysis 5: Is This Real?

## Description
Alice asks Bob to send the flag encrypted under Alice's asymmetric key. Bob checks that the sender name is `alice`, but he does not verify that the supplied public key actually belongs to Alice.

## Solution
The weakness here was simple: Bob trusted the claimed sender name, but he did not verify the public key. That meant I could generate my own asymmetric keypair, swap Alice's public key out for mine, and force Bob to encrypt the flag to a key I controlled.

The flow was:

1. Create a fresh model 5 instance.
2. Ask Alice for her opening message.
3. Generate a new asymmetric keypair.
4. Replace the final key field in Alice's message with my own public key.
5. Send the forged message to Bob.
6. Decrypt Bob's response with the matching private key.

The commands were:

```bash
curl -sS -X POST 'https://protocols.live/model/5' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

```bash
curl -sS -X POST 'https://protocols.live/alice' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":""}'
```

```bash
curl -sS -X POST 'https://protocols.live/util/gen_asym_key_pair' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":""}'
```

After replacing the final `k:` field in Alice's message with my generated public key, I forwarded the forged message to Bob:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"t:Hello|n:bob|t:this is|n:alice|k:YOUR_PUBLIC_KEY_HERE"}'
```

Bob returned an encrypted response, which I decrypted with the matching private key:

```bash
curl -sS -X POST 'https://protocols.live/util/asym_decrypt' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":0,"content":"k:YOUR_PRIVATE_KEY_HERE|YOUR_BOB_CIPHERTEXT_HERE"}'
```

That recovered the flag.

## Flag
`DawgCTF{C3RT1F13D_1NS3CUR3}`
