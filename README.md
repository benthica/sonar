<p align="center">
  <img src="assets/sonar_logo.svg" width="120" height="120" alt="Sonar — Pixel Sonar Rings logo">
</p>

<h1 align="center">Sonar (<code>v0.1.0</code>)</h1>

<p align="center">
  <strong>Private, evolving acoustic dialect for autonomous <a href="https://github.com/yantna/seabox">Seabox</a> Swimmers — written in <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.6+</code>).</strong>
</p>

Swimmers inside a pod communicate in **compact, generation-mutating Sonar pulses** (`#a331.09800.intruder`) sealed with **Post-Quantum KEM (`pqc_kem_*`)**, **PQC Signatures (`pqc_sign`/`pqc_verify`)**, and **Honey Encryption (`honey_encrypt`/`honey_decrypt`)** — so outsiders guessing keys receive plausible fake Sonar decoys with zero error oracle, while authorized human operators retain a **10% Rosetta Stone** translator.

---

## 4-Layer Architecture

| Layer | Module | Guarantee |
| :--- | :--- | :--- |
| **1. Compact Dialect & Evolving Lexicon** | [`src/dialect.yant`](src/dialect.yant) | Pure `uses []` (`pure module`) — fixed-offset pulses (`<sigil><token4>.<score5>.<tag>`), `pod_lexicon_token` mutates on every `generation` & `pod_seed` (`ct_eq` constant-time check), `clamp_bps` formally provable via `yant prove --emit-smt2` |
| **2. Post-Quantum + Honey Envelope** | [`src/channel.yant`](src/channel.yant) | Pure `uses []` (`pure module`) — `secret[bytes[32]]` key handling, `honey_encrypt`/`honey_decrypt` zero-oracle decoy generation, and `pqc_sign`/`pqc_verify` authentication |
| **3. Human Rosetta Stone (90/10)** | `translate_human(frame)` | Swimmers converse 90% in compact pod dialect; operators with pod access decode every pulse into `[gen=1] QUARANTINE score=9800bps tag=intruder` |
| **4. Live Pod Demo** | [`src/main.yant`](src/main.yant) + [`yant.toml`](yant.toml) | Declares only `uses [IO, Crypto.Rng]`; `[policy]` denies `Proc`, `FS.Write`, `Net.Http`, `Net.Https`, `FFI` |

---

## Live Output

```text
=== Sonar v0.1 — Private Evolving Swimmer Dialect ===
sonar_pulse (gen=1): #a331.09800.intruder
true
peer_decoded_pulse:  #a331.09800.intruder
human_rosetta (10%): [gen=1] QUARANTINE score=9800bps tag=intruder
outsider_honey_decoy: ~0000.00120.6ad6232bb738a268d6f744332d4f0aa2
true
true
sonar_pulse (gen=2): #80c7.09800.intruder
gen1_listener_on_gen2_pulse: rejected (dialect evolved)
```

---

## Quick Start

Requires [`yant`](https://github.com/yantna/yant) (`v2.6+` / `main`) and a C99 compiler (`cc`, `clang`, `gcc`, or `zig cc`).

```sh
# 1. Check types and deny policy (yant.toml)
yant check --manifest yant.toml

# 2. Confirm both dialect and crypto channel modules are 100% pure
yant audit src/dialect.yant
yant audit src/channel.yant

# 3. Run unit tests (7 tests total) and formal proof obligation
yant test --ai src/dialect.yant
yant test --ai src/channel.yant
yant prove --emit-smt2 src/dialect.yant

# 4. Run live PQC + Honey Dialect + Generation Rotation demo
yant run --manifest yant.toml
```

## License

MIT
