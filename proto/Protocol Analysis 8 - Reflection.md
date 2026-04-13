# Protocol Analysis 8: Reflection

## Description
The challenge referenced the shared protocol-analysis PDF. For challenge 8, the protocol was a reflection-style handshake between Alice and Bob.

Alice sends `pubA, A, certA`, then receives `pubX, X, certX, nX1`, signs `X, nX1, nA`, and later signs `A, nA, nX2` for the attacker-controlled identity from the second step.

Bob sends `pubB, B, certB`, receives `pubA, A, certA, nA`, signs `A, nA, nB`, and finally accepts a valid Alice signature in the last step.

The mistake was that Alice would sign attacker-chosen identity material in step 3, and Bob would accept a valid Alice signature in his final step. The working transcript was a reflection variant: use Alice’s bundle with Bob’s nonce, then feed Bob’s bundle back into Alice, and forward Alice’s signature to Bob.

## Solution
I started a fresh instance and collected Alice’s and Bob’s opening messages. Then I sent Bob Alice’s identity bundle along with a nonce, which caused Bob to reply with a fresh nonce and a signature.

After that, I sent Alice Bob’s identity bundle along with Bob’s nonce. Alice returned a signature over Bob’s bundle, and that was the value Bob wanted in the final step. Forwarding it back to Bob produced the flag.

The individual commands were:

```bash
curl -sS -X POST 'https://protocols.live/model/8' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

```bash
curl -sS -X POST 'https://protocols.live/alice' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":""}'
```

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":""}'
```

Send Bob Alice’s identity bundle plus a nonce:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"pubA|alice|certA|n:0000000000000000000000000000000000000000000000000000000000000000"}'
```

Bob replies with his nonce and a signature over the reflected data.

Then send Alice Bob’s identity bundle plus Bob’s nonce:

```bash
curl -sS -X POST 'https://protocols.live/alice' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"pubB|bob|certB|n:YOUR_BOB_NONCE_HERE"}'
```

Alice returns the signature Bob needs. Forward that response back to Bob:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"YOUR_ALICE_SIGNATURE_HERE"}'
```

Bob returns the flag.

## Flag
`DawgCTF{4SK_4ND_U_SH4LL_R3C31V3}`
