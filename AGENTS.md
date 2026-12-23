# AGENTS.md — Working Guide for AI Agents on `sonar`

`sonar` (`v0.2.0`) is a private, generation-mutating acoustic dialect for autonomous [Seabox](https://github.com/yantna/seabox) Swimmers, written in **[Yant](https://github.com/yantna/yant)** (`v2.6+`) with NIST FIPS-203 X-Wing Hybrid KEM, NIST FIPS-204 ML-DSA-65 signatures, Honey Encryption decoys, a forward-secrecy ratchet, and a 10% Rosetta Stone CLI translator.

## Core Invariants (Never Violate)

1. **Pure cryptographic/dialect layers**: Keep `src/dialect.yant`, `src/channel.yant`, and `src/ratchet.yant` strictly pure (`uses []`, zero ambient I/O/network).
2. **Respect `yant.toml` policy boundaries**:
   - `[policy]` denies `Proc`, `FS.Write`, `Net.Http`, `Net.Https`, and `FFI`.
   - `src/main.yant` declares only `uses [IO, Crypto.Rng]`.
3. **Zero-oracle & constant-time security**:
   - Maintain `secret[bytes[32]]` typing, `ct_eq` constant-time checks, and Honey Encryption zero-oracle decoy behavior (`honey_encrypt`/`honey_decrypt`).
   - Never expose raw keys or introduce error oracles on invalid keys/pulses.
4. **Preserve visual assets**: Keep `assets/sonar_banner.jpg` as the `README.md` hero banner (21:9, Capability Keystone blueprint) and retain `assets/sonar_logo.jpg (and assets/sonar_logo.svg)` for square icon usage.

## Module Map

| File | Responsibility |
| --- | --- |
| `src/dialect.yant` | Compact pulse format (`<sigil><token4>.<score5>.<tag>`) & evolving lexicon |
| `src/channel.yant` | Post-quantum X-Wing / ML-DSA-65 + Honey Encryption envelope |
| `src/ratchet.yant` | One-way BLAKE2b chain-key forward-secrecy acoustic ratchet |
| `src/translate.yant` | 10% Human Rosetta Stone CLI translator (`uses [IO, Env, Clock]`) |
| `src/main.yant` | Live pod demo entrypoint (`uses [IO, Crypto.Rng]`) |

## Verification Commands

```bash
yant check --manifest yant.toml
yant audit src/main.yant
yant test
yant prove --emit-smt2 src/dialect.yant
yant fmt --check src/*.yant
```

## Git & Pull Request Workflow

- Always work on a branch (`feat/...`, `fix/...`, `docs/...`), open a Pull Request against `main`, and squash-merge once verified.
