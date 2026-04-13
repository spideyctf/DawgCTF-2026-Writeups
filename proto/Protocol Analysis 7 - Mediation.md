# Protocol Analysis 7: Mediation

## Description
Challenge 7 uses a protocol where Alice sends `pubA, A, certA, nA`, Bob replies with `pubB, B, certB, nB, {B, nB, nA}privB`, and Alice later expects `pubX, X, certX, nX, {X, nX, nA}privX`.

Alice then responds with `{A, nX, nA}privA`, and Bob accepts `{A, nB, nA}privA` and sends the flag.

The flaw is that Bob does not require the second message to come from Bob specifically. He only needs a valid certificate for some identity `X` and a valid signature over `(X, nX, nA)`. That means an attacker can choose `X`, set `nX = nB`, and use Alice as a signing oracle.

## Solution
The attack is a clean relay with one forged message in the middle.

I started a fresh instance and asked Alice for her first message so I could capture `nA`. Then I relayed that to Bob and captured `nB` from his reply.

Next, I generated my own keypair and a valid certificate for a non-reserved name such as `mallory`. I signed `n:mallory|d:nB|d:nA` with my private key, then sent Alice the forged second message using my keypair and cert. Alice signed it as expected, which gave me `{alice, nB, nA}privAlice`.

Finally, I forwarded that signature to Bob, and he returned the flag.

## Solver
```python
#!/usr/bin/env python3
import json
import re
import sys
import urllib.error
import urllib.request


BASE = "https://protocols.live"
CHAL = 7
ATTACKER_NAME = "mallory"


def post(path: str, payload: dict) -> dict:
    req = urllib.request.Request(
        BASE + path,
        data=json.dumps(payload).encode(),
        headers={"Content-Type": "application/json"},
        method="POST",
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        return json.loads(resp.read().decode())


def parse_content(content: str) -> list[tuple[str, str]]:
    if not content:
        return []
    items = []
    for part in content.split("|"):
        key, value = part.split(":", 1)
        items.append((key, value))
    return items


def expect_types(content: str, types: list[str]) -> list[str]:
    items = parse_content(content)
    got = [kind for kind, _ in items]
    if got != types:
        raise ValueError(f"expected {types}, got {got}: {content}")
    return [value for _, value in items]


def extract_flag(text: str) -> str:
    match = re.search(r"DawgCTF\{[^}]+\}", text)
    if not match:
        raise ValueError(f"flag not found in: {text}")
    return match.group(0)


def main() -> int:
    instance = post(f"/model/{CHAL}", {})
    conn_id = instance["conn_id"]

    alice_hello = post("/alice", {"conn_id": conn_id, "content": ""})["content"]
    _pub_a, _alice_name, _cert_a, n_a = expect_types(alice_hello, ["k", "n", "d", "d"])

    bob_reply = post("/bob", {"conn_id": conn_id, "content": alice_hello})["content"]
    _pub_b, _bob_name, _cert_b, n_b, _bob_sig = expect_types(
        bob_reply, ["k", "n", "d", "d", "d"]
    )

    keypair = post("/util/gen_asym_key_pair", {"conn_id": conn_id, "content": ""})["content"]
    _, pub_x, _, priv_x = expect_types(keypair, ["t", "k", "t", "k"])

    cert_x = post(
        "/util/get_cert",
        {"conn_id": conn_id, "content": f"k:{pub_x}|n:{ATTACKER_NAME}"},
    )["content"]
    (cert_x,) = expect_types(cert_x, ["d"])

    sig_x = post(
        "/util/asym_sign",
        {
            "conn_id": conn_id,
            "content": f"k:{priv_x}|t:n:{ATTACKER_NAME}|d:{n_b}|d:{n_a}",
        },
    )["content"]
    (sig_x,) = expect_types(sig_x, ["d"])

    alice_sig = post(
        "/alice",
        {
            "conn_id": conn_id,
            "content": f"k:{pub_x}|n:{ATTACKER_NAME}|d:{cert_x}|d:{n_b}|d:{sig_x}",
        },
    )["content"]
    (alice_sig,) = expect_types(alice_sig, ["d"])

    flag_reply = post("/bob", {"conn_id": conn_id, "content": f"d:{alice_sig}"})["content"]
    (flag_text,) = expect_types(flag_reply, ["t"])

    flag = extract_flag(flag_text)
    print(flag)
    return 0


if __name__ == "__main__":
    try:
        raise SystemExit(main())
    except (KeyError, ValueError, urllib.error.URLError) as exc:
        print(f"error: {exc}", file=sys.stderr)
        raise SystemExit(1)
```

## Flag
`DawgCTF{F33L1NG_1NS3CUR3}`
