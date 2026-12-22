---
name: sonar
description: Work safely on Sonar (private, generation-mutating PQC acoustic dialect in Yant). Use when editing dialect, Honey Encryption channel, ratchet, or Rosetta Stone translator modules.
---

# Sonar Skill

Sonar (`v0.2.0`) is a private, generation-mutating acoustic dialect for autonomous Seabox Swimmers written in Yant (`v2.6+`).

## Core Invariants
- Keep `src/dialect.yant`, `src/channel.yant`, and `src/ratchet.yant` strictly pure (`uses []`, zero ambient I/O/network).
- Respect `yant.toml`: deny `Proc`, `FS.Write`, `Net.Http`, `Net.Https`, `FFI`; `src/main.yant` uses only `[IO, Crypto.Rng]`.
- Preserve `secret[bytes[32]]` typing, constant-time `ct_eq`, and Honey Encryption zero-oracle decoy behavior (`honey_encrypt` / `honey_decrypt`).
- Never expose raw keys or introduce error oracles on invalid keys or pulses.

## Module Map
- `src/dialect.yant`: compact pulse format (`<sigil><token4>.<score5>.<tag>`) and evolving lexicon
- `src/channel.yant`: post-quantum X-Wing / ML-DSA-65 + Honey Encryption envelope
- `src/ratchet.yant`: one-way BLAKE2b chain-key forward-secrecy ratchet
- `src/translate.yant`: 10% Human Rosetta Stone CLI translator (`uses [IO, Env, Clock]`)
- `src/main.yant`: live pod demo entrypoint (`uses [IO, Crypto.Rng]`)

## Verification Commands
```bash
yant check --manifest yant.toml
yant audit src/main.yant
yant test
yant prove --emit-smt2 src/dialect.yant
yant fmt --check src/*.yant
```
