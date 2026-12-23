<p align="center">
  <img src="assets/sonar_banner.jpg" width="100%" alt="Sonar — Private Acoustic Dialect in Yant">
</p>

<h1 align="center">Sonar (<code>v0.2.0</code>)</h1>

<p align="center">
  <strong>Private, evolving acoustic dialect for autonomous <a href="https://github.com/yantna/seabox">Seabox</a> Swimmers — written in <a href="https://github.com/yantna/yant">Yant</a> (<code>v2.6+</code>).</strong>
</p>

Swimmers inside a pod communicate in **compact, generation-mutating Sonar pulses** (`#a331.09800.intruder`) sealed with **real NIST FIPS-203 X-Wing Hybrid KEM (`crypto_xwing_*`)**, **real NIST FIPS-204 ML-DSA-65 Signatures (`crypto_mldsa65_*`)**, **Honey Encryption (`honey_encrypt`/`honey_decrypt`)**, and a **one-way Forward-Secrecy Acoustic Ratchet (`src/ratchet.yant`)** — so outsiders guessing keys receive plausible fake Sonar decoys with zero error oracle, while authorized human operators retain a **10% Rosetta Stone** CLI translator (`src/translate.yant`).

---

## 5-Layer Architecture

| Layer | Module | Guarantee |
| :--- | :--- | :--- |
| **1. Compact Dialect & Evolving Lexicon** | [`src/dialect.yant`](src/dialect.yant) | Pure `uses []` (`pure module`) — fixed-offset pulses (`<sigil><token4>.<score5>.<tag>`), `pod_lexicon_token` mutates on every `generation` & `pod_seed` (`ct_eq` constant-time check), `clamp_bps` formally provable via `yant prove --emit-smt2` |
| **2. Post-Quantum + Honey Envelope** | [`src/channel.yant`](src/channel.yant) | Pure `uses []` (`pure module`) — `secret[bytes[32]]` key handling and `honey_encrypt`/`honey_decrypt` zero-oracle decoy generation |
| **3. Forward-Secrecy Acoustic Ratchet** | [`src/ratchet.yant`](src/ratchet.yant) | Pure `uses []` (`pure module`) — irreversible BLAKE2b chain-key ratchet (`ratchet_init` -> `ratchet_next` -> `ratchet_pulse_token`), `rt_clamp_step` formally provable via `yant prove --emit-smt2` |
| **4. Human Rosetta Stone CLI (90/10)** | [`src/translate.yant`](src/translate.yant) | Standalone CLI (`uses [IO, Env, Clock]`) — parses `--pulse`, `--pod`, `--gen` via `cli_flag`, formats UTC timestamps via `time_format_utc`, and translates valid pod pulses to `[<utc>] ROSETTA: [gen=1] QUARANTINE score=9800bps tag=intruder` |
| **5. Live Pod Demo (FIPS-203 / FIPS-204)** | [`src/main.yant`](src/main.yant) + [`yant.toml`](yant.toml) | Declares only `uses [IO, Crypto.Rng]`; `[policy]` denies `Proc`, `FS.Write`, `Net.Http`, `Net.Https`, `FFI` |

---

## Live Output

```text
=== Sonar v0.2 — X-Wing (FIPS-203) + ML-DSA-65 (FIPS-204) + Acoustic Ratchet ===
sonar_pulse (gen=1): #a331.09800.intruder
mldsa65_sig_valid:   true
peer_decoded_pulse:  #a331.09800.intruder
human_rosetta (10%): [gen=1] QUARANTINE score=9800bps tag=intruder
outsider_honey_decoy: ~0000.00120.<random-hex>
true
true
ratchet_pulse_1_tok: 8f55
ratchet_pulse_2_tok: 599f
true
sonar_pulse (gen=2): #80c7.09800.intruder
gen1_listener_on_gen2_pulse: rejected (dialect evolved)
```

---

## Quick Start

Requires [`yant`](https://github.com/yantna/yant) (`v2.6.0+`) and a C99 compiler (`cc`, `clang`, `gcc`, or `zig cc`).

```sh
# 1. Check types and deny policy (yant.toml) + standalone Rosetta CLI
yant check --manifest yant.toml
yant check src/translate.yant

# 2. Confirm dialect, channel, and ratchet modules are 100% pure
yant audit src/dialect.yant
yant audit src/channel.yant
yant audit src/ratchet.yant

# 3. Run unit tests (9 tests total) and formal proof obligations
yant test --ai src/dialect.yant
yant test --ai src/channel.yant
yant test --ai src/ratchet.yant
yant prove --emit-smt2 src/dialect.yant
yant prove --emit-smt2 src/ratchet.yant

# 4. Run live X-Wing + ML-DSA-65 + Honey + Ratchet demo
yant run --manifest yant.toml

# 5. Run standalone CLI Rosetta Translator
yant run src/translate.yant -- --pulse "#a331.09800.intruder" --gen 1 --pod seabox-pod-alpha
```

## Yantna Ecosystem

<p align="center">
  <a href="https://github.com/yantna">
    <img src="https://raw.githubusercontent.com/yantna/.github/main/profile/assets/ecosystem_map.svg" alt="Yantna Ecosystem Architecture" width="100%">
  </a>
</p>

| Repository | Role |
| :--- | :--- |
| **[`yantna/yant`](https://github.com/yantna/yant)** | Core AI-native (90/10) systems language — zero-dep Rust, ISO C99 + Cranelift JIT, closures/traits, `uses [...]`, PQC, `yant prove`, 12-tool MCP |
| **[`yantna/kala`](https://github.com/yantna/kala)** | Deterministic, verifiable ML engine (`uses []` kernels, `pre`/`post` SGD contracts, BLAKE2b-256 checkpoints) |
| **[`yantna/sonar`](https://github.com/yantna/sonar)** | Private evolving acoustic dialect (`X-Wing` + `ML-DSA-65` envelopes, Honey Encryption decoys, forward-secrecy ratchet) |
| **[`yantna/seabox`](https://github.com/yantna/seabox)** | Living autonomous ML ecosystem (Scout/Healer/Guardian, Dream Mode, Multi-Pod Ocean, Live Aquarium WS) |
| **[`yantna/glassbox`](https://github.com/yantna/glassbox)** | AI Prompt Firewall & Honey Deception Lab (`untrusted[str]` taint gates, `secret[str]` canary, `linear AuditReceipt`, Honey Tarpit, X-Ray SVG) |
| **[`yantna/veil`](https://github.com/yantna/veil)** | Zero-Oracle Secrets & Lease Broker replacing `.env` (`HardwareKey` sealing, time-bounded `linear` leases, Honey Encryption decoys) |
| **[`yantna/terrarium`](https://github.com/yantna/terrarium)** | Living Ecosystem & Conservation Arena (`linear EnergyPacket` conservation, `trait CreatureBrain`, pure capturing closures) |
| **[`yantna/mycelium`](https://github.com/yantna/mycelium)** | Zero-Trust Capability-Market Agent Swarm (least-privilege `AgentNode` isolation, `linear TaskToken`, quorum closures) |
| **[`yantna/amber`](https://github.com/yantna/amber)** | Deterministic Time-Travel Replay Engine (BLAKE2b `AmberBlock` + `ct_eq`, `linear ReplayTicket`, What-If replay, SVG diff) |

## License

MIT
