# Protocol Analysis 9: Oracle

## Description
Challenge 9 gives Bob a flag encrypted twice to Alice:

`{{FLAG}pubA, B}pubA`

Alice then repeatedly accepts messages of the form:

`pubX, X, certX, {{m}pubA, X}pubA, A`

and answers with:

`pubA, A, certA, {{m}pubX, A}pubX`

So Alice is effectively a re-encryption oracle for anything encrypted to `pubA`.

## Solution
The attack is a two-step unwrap.

First I started a fresh instance and asked Alice for her initial message. Then I forwarded that to Bob and captured Bob's ciphertext, which contained the flag wrapped twice for Alice.

Next I generated my own attacker keypair and a valid certificate for a harmless name like `mallory`. I wrapped Bob's outer ciphertext as the inner payload of a new message to Alice. That made Alice decrypt Bob's outer layer and re-encrypt the plaintext back to me.

From that reply I decrypted the attacker-layer ciphertext and recovered Bob's inner ciphertext for Alice. I then sent that recovered ciphertext back through Alice again, still wrapped for my attacker identity.

Alice decrypted the flag and re-encrypted it to me. One more decrypt with the attacker private key gave the flag.

The important idea is that Alice will happily re-encrypt anything addressed to her, so the protocol can be abused as a relay that peels off the layers one by one.

## Solver
```python
#!/usr/bin/env python3
import requests


BASE = "https://protocols.live"
UTIL = f"{BASE}/util"
ATTACKER_NAME = "mallory"


def split_items(content: str) -> list[str]:
    return content.split("|") if content else []


def value(item: str, expected_type: str) -> str:
    prefix = f"{expected_type}:"
    if not item.startswith(prefix):
        raise ValueError(f"expected {expected_type}, got {item!r}")
    return item[len(prefix) :]


class Client:
    def __init__(self) -> None:
        self.s = requests.Session()

    def post(self, path: str, content: str, conn_id: int = 0) -> str:
        r = self.s.post(
            f"{BASE}{path}",
            json={"conn_id": conn_id, "content": content},
            timeout=15,
        )
        r.raise_for_status()
        data = r.json()
        if "content" not in data:
            raise ValueError(f"missing content in response: {data}")
        return data["content"]

    def new_instance(self, chal_no: int) -> int:
        r = self.s.post(f"{BASE}/model/{chal_no}", timeout=15)
        r.raise_for_status()
        return r.json()["conn_id"]

    def asym_encrypt(self, pubkey: str, plaintext: str) -> str:
        return value(self.post("/util/asym_encrypt", f"k:{pubkey}|t:{plaintext}"), "d")

    def asym_decrypt(self, privkey: str, ciphertext: str) -> str:
        return self.post("/util/asym_decrypt", f"k:{privkey}|d:{ciphertext}")

    def gen_keypair(self) -> tuple[str, str]:
        items = split_items(self.post("/util/gen_asym_key_pair", ""))
        return value(items[1], "k"), value(items[3], "k")

    def get_cert(self, pubkey: str, name: str) -> str:
        return value(self.post("/util/get_cert", f"k:{pubkey}|n:{name}"), "d")


def parse_message(content: str) -> list[str]:
    items = split_items(content)
    if not items:
        raise ValueError("empty content")
    return items


def main() -> None:
    c = Client()
    conn_id = c.new_instance(9)

    alice_hello = c.post("/alice", "", conn_id)
    alice_items = parse_message(alice_hello)
    pub_a = value(alice_items[0], "k")

    bob_reply = c.post("/bob", alice_hello, conn_id)
    bob_items = parse_message(bob_reply)
    bob_outer = value(bob_items[3], "d")

    pub_x, priv_x = c.gen_keypair()
    cert_x = c.get_cert(pub_x, ATTACKER_NAME)

    wrapper1_plain = f"d:{bob_outer}|n:{ATTACKER_NAME}"
    wrapper1 = c.asym_encrypt(pub_a, wrapper1_plain)
    msg1 = f"k:{pub_x}|n:{ATTACKER_NAME}|d:{cert_x}|d:{wrapper1}|n:alice"
    alice_reply1 = c.post("/alice", msg1, conn_id)
    alice_reply1_items = parse_message(alice_reply1)
    rewrapped1 = value(alice_reply1_items[3], "d")

    outer1_plain = c.asym_decrypt(priv_x, rewrapped1)
    outer1_items = parse_message(outer1_plain)
    inner_to_x = value(outer1_items[0], "d")

    bob_plain = c.asym_decrypt(priv_x, inner_to_x)
    bob_plain_items = parse_message(bob_plain)
    inner_flag_for_alice = value(bob_plain_items[0], "d")

    wrapper2_plain = f"d:{inner_flag_for_alice}|n:{ATTACKER_NAME}"
    wrapper2 = c.asym_encrypt(pub_a, wrapper2_plain)
    msg2 = f"k:{pub_x}|n:{ATTACKER_NAME}|d:{cert_x}|d:{wrapper2}|n:alice"
    alice_reply2 = c.post("/alice", msg2, conn_id)
    alice_reply2_items = parse_message(alice_reply2)
    rewrapped2 = value(alice_reply2_items[3], "d")

    outer2_plain = c.asym_decrypt(priv_x, rewrapped2)
    outer2_items = parse_message(outer2_plain)
    flag_to_x = value(outer2_items[0], "d")

    flag = c.asym_decrypt(priv_x, flag_to_x)
    print(flag)


if __name__ == "__main__":
    main()
```

## Flag
`DawgCTF{ST4R3_1NTO_TH3_VO1D}`
