# 🆔 UUID Generator

Generate random version 4 UUIDs in bulk — locally, with cryptographic randomness.

## What it does

UUID Generator produces version 4 (random) UUIDs — the
`xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx` identifiers used for database keys,
request IDs, file names, session tokens, and anywhere else you need an ID
that is effectively guaranteed unique without asking a central authority.

You can generate up to 20 at a time, in lowercase or UPPERCASE, and copy
the whole batch in one click — handy when you are seeding test data,
naming a set of files, or pasting IDs into a fixture. A fresh batch is
generated as soon as the page opens, so there is always a set ready.

## Features

- **Up to 20 UUIDs per batch** — set the count (1–20) and regenerate.
- **UPPERCASE toggle** — for systems and databases that store UUIDs in
  upper case.
- **Copy all** — one click copies the entire list, one UUID per line.
- **Cryptographically random** — uses the browser's native
  `crypto.randomUUID()` where available.
- **Built-in fallback** — on older browsers without `randomUUID`, it
  constructs a spec-correct v4 UUID from `crypto.getRandomValues` bytes,
  setting the version and variant bits by hand. Either way, the
  randomness is cryptographic — never `Math.random`.
- Changing the count or the case toggle regenerates the batch instantly.

## How to use

1. Set **Count** to how many UUIDs you need (between 1 and 20).
2. Tick **UPPERCASE** if your target system expects upper-case IDs.
3. Click **Generate** for a fresh batch — or just change any option and
   the batch refreshes on its own.
4. Click **Copy all** and paste the list where you need it.

## Example

A batch of 3, generated with the defaults:

```
3f6d2a41-9c8e-4b7a-a5d1-2e6f0c94b813
8b1e57c2-4d90-4f3b-9a26-71c5de08f4a9
c47a09d5-61be-42e8-b3f7-5d2a91e6c04d
```

Note the third group always starts with `4` (the version) and the fourth
group starts with `8`, `9`, `a`, or `b` (the variant) — that is what makes
these version 4 UUIDs. With UPPERCASE ticked, the same batch comes back
in capital letters and digits.

## Run it

This tool is **one self-contained `index.html` file**. There is nothing to
install and nothing to build:

- Download or clone this repo and open `index.html` in any modern browser.
- Or just double-click the file — it works from `file://` too.

It works **fully offline**, has **no dependencies**, and **no data ever
leaves your device**.

**Live demo:** https://sensicode99.github.io/uuid-generator/

Project demos are also linked from the author's site:
https://sensicode99.com

## Tech note

Vanilla HTML, CSS, and JavaScript in a single file. Zero external assets —
no frameworks, no CDNs, no fonts, no trackers. UUIDs come from
`crypto.randomUUID()` when the browser provides it, with a manual
RFC 4122 v4 construction from `crypto.getRandomValues` as the fallback.

## License

MIT — see [LICENSE](LICENSE).

Copyright (c) 2026 SensiCode99 — https://github.com/SensiCode99
