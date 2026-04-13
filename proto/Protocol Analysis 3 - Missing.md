# Protocol Analysis 3: Missing

## Description
The shared protocol manual showed that for challenge 3, Alice had no actions at all, while Bob only waited for a single plaintext message:

`Hello`, `B`, `this is`, `A`, `give me the flag`

After receiving that message, Bob responded with:

`here it is`, `[FLAG]`

That meant there was no authentication, no prior session state from Alice, and no cryptography to bypass. The attack was just to create a challenge instance and send Bob the exact message he expected while claiming to be Alice.

## Solution
I created a model 3 instance, took the returned `conn_id`, and sent Bob the expected content directly.

```bash
curl -sS -X POST 'https://protocols.live/model/3' \
  -H 'Content-Type: application/json' \
  -d '{}'
```

Then I forwarded the exact message Bob wanted:

```bash
curl -sS -X POST 'https://protocols.live/bob' \
  -H 'Content-Type: application/json' \
  -d '{"conn_id":49680248633183,"content":"t:Hello|n:bob|t:this is|n:alice|t:give me the flag"}'
```

Bob returned the flag directly.

## Flag
`DawgCTF{N0_0N3_3LS3_H0M3}`
