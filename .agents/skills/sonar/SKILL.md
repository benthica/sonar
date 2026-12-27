---
name: sonar
description: Work safely on Sonar (private, generation-mutating PQC acoustic dialect in Isurus). Use when editing dialect, Honey Encryption channel, ratchet, or Rosetta Stone translator modules.
---

# Sonar Skill

Sonar (`v0.2.0`) is a private, generation-mutating acoustic dialect for autonomous Seabox Swimmers written in Isurus (`v3.5.0+`).

## Core Invariants
- Keep `src/dialect.isr`, `src/channel.isr`, and `src/ratchet.isr` strictly pure (`uses []`, zero ambient I/O/network).
- Respect `isurus.toml`: deny `Proc`, `FS.Write`, `Net.Http`, `Net.Https`, `FFI`; `src/main.isr` uses only `[IO, Crypto.Rng]`.
- Preserve `secret[bytes[32]]` typing, constant-time `ct_eq`, and Honey Encryption zero-oracle decoy behavior (`honey_encrypt` / `honey_decrypt`).
- Never expose raw keys or introduce error oracles on invalid keys or pulses.

## Module Map
- `src/dialect.isr`: compact pulse format (`<sigil><token4>.<score5>.<tag>`) and evolving lexicon
- `src/channel.isr`: post-quantum X-Wing / ML-DSA-65 + Honey Encryption envelope
- `src/ratchet.isr`: one-way BLAKE2b chain-key forward-secrecy ratchet
- `src/translate.isr`: 10% Human Rosetta Stone CLI translator (`uses [IO, Env, Clock]`)
- `src/main.isr`: live pod demo entrypoint (`uses [IO, Crypto.Rng]`)

## Verification Commands
```bash
isurus check --manifest isurus.toml
isurus audit src/main.isr
isurus test
isurus prove --emit-smt2 src/dialect.isr
isurus fmt --check src/*.isr
```
