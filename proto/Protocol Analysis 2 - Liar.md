# Protocol Analysis 2: Liar

## Description
Bob only releases the flag if the speaker identifies themself as Charlie, but Alice’s script says `alice`. The protocol has no authentication, so the attack is just to relay Alice’s first message to Bob after changing the claimed sender name.

## Solution
I started a fresh instance for model 2, asked Alice for her first outbound message, changed `n:alice` to `n:charlie`, and forwarded the modified message to Bob. Since nothing in the protocol was authenticated, Bob accepted the forged identity claim and returned the flag.

The commands were:

```bash
curl -sS -X POST 'https://protocols.live/model/2' \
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
  -d '{"conn_id":49680248633183,"content":"t:Hello|n:charlie|t:this is|n:alice|t:give me the flag"}'
```

The response contained the flag.

## Flag
`DawgCTF{CH4NG3_0F_PL4N5}`
