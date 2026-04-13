# Protocol Analysis 1: Can You Hear Me?

## Description
The local `description.md` only linked to the shared Protocol Analysis PDF. In challenge 1, Bob expects a plaintext message with a fixed format:

`Hello`, `bob`, `this is`, `alice`, `give me the flag`

If he receives that message, he replies in plaintext with:

`here it is`, `[FLAG]`

Since there was no authentication or encryption, the attack was just to send Bob the exact message he expected and read the flag from the response.

## Solution
I created a challenge instance and then sent Bob the expected content directly.

```bash
curl -sS -X POST 'https://protocols.live/model/1' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

That returned a `conn_id`, which I used in the request to Bob:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"t:Hello|n:bob|t:this is|n:alice|t:give me the flag"}'
```

Bob replied in plaintext with the flag.

## Flag
`DawgCTF{PR0T0C0LS_R_3ZPZ}`
