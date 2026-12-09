# alienworld1

```text
┌─────────────────────────────────────────────┐
│  ALIENWORLD / PERSONAL LAB                  │
│  STATUS: occasionally works on first try    │
└─────────────────────────────────────────────┘
```

I'm **alienworld**, a computer science student interested in cybersecurity, systems programming and building software that does something interesting.

I like figuring out how things work, where they break, and whether I can build something better. Occasionally, this results in a perfectly reasonable side project becoming an unreasonable engineering problem.

[Repositories](https://github.com/alienworld1?tab=repositories) · [X](https://x.com/alienworl1)

## Things I've built

| Project | What's inside |
| :--- | :--- |
| [Knock](https://github.com/alienworld1/knock) | Short-lived access to private Linux servers using WireGuard, scoped SSH and hybrid post-quantum cryptography. |
| [piTrace](https://github.com/alienworld1/piTrace) | Local-first digital forensics desktop tool for metadata, file hashes and evidence reports. |
| [FaultGlass](https://github.com/alienworld1/faultglass) | A graph-backed investigator that reproduces and reduces differences between database engines. |
| [Basin](https://github.com/alienworld1/basin) | A payment protocol that separates payee identity, receiving accounts and payment authority. |
| [Tollnote](https://github.com/alienworld1/tollnote) | A borrowing-cost meter and experimental fixed-term fee cover for Solana perpetuals traders. |
| [Mendel.AI](https://github.com/alienworld1/mendel-ai) | Multi-agent workflows for biotechnology research. |
| [chess-review](https://github.com/alienworld1/chess-review) | Offline chess analysis and game review with C++20, Qt and local UCI engines. |

## Around the lab

- **Security:** digital forensics, network security, monitoring and secure system design.
- **Software:** TypeScript, React, Go, Rust, C++, Python and Linux.
- **Experiments:** smart contracts, distributed systems, AI agents and the occasional game.

## You've been here too long. Play something.

[**Mutiny: The Fine Print →**](https://mutiny-the-fine-print.vercel.app/)

A little tactics game I built where reading the enemy's employment contracts is a legitimate military strategy. Play free in your browser, no wallet required.

[Source code](https://github.com/alienworld1/mutiny)

## Side quest / 001

An intercepted transmission from a fictional lab contains the following:

```http
GET /api/notes/42 HTTP/1.1
Host: lab.invalid
Authorization: Bearer <redacted>

HTTP/1.1 200 OK
{"id":42,"owner":"someone-else","body":"classified"}
```

The requester owns note 41, not note 42, and has no permission to read it. The API authenticates the requester successfully but returns the other user's note anyway.

**What's the vulnerability, and where should it be fixed?**

<details>
<summary>Reveal solution</summary>

**IDOR (Insecure Direct Object Reference)**, a form of broken access control also called BOLA in API security.

The server needs to authorize access to the requested note against the authenticated user's permissions before returning it. Changing numeric IDs to UUIDs alone would not fix the missing authorization check.

Flag: `ALIEN{identity_is_not_authority}`

</details>

<details>
<summary>Intercepted signal / optional bonus</summary>

`53 48 49 50 20 49 54`

<details>
<summary>Decode</summary>

Hexadecimal ASCII: `SHIP IT`.

</details>
</details>

---

<sub>Made on Earth. Mostly.</sub>
