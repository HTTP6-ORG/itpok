# ITPOK-UTF8-70F-64L-V1: demonstration circuit, evidence and white paper

This repository contains a single built demonstration circuit for ENI6MA's Information-Theoretic Proof of Knowledge (ITPOK) protocol, the logs of the runs and tests recorded when it was built, and the white paper.

> **Demo-secrets warning.** The circuit file contains its own enrolment: the synthetic credential, the fiber permutation, the catalog, the commitment opening and the DRBG keys. These values are **public once this repository is published**. Anyone with the file can extract them, run the prover, and pass. The circuit demonstrates the mechanism. It does not protect anything, and it must never be used to authenticate a real person, account or transaction.

## Contents

| Path | What it is |
|---|---|
| `payload/itpok-circuit.mjs` | The circuit: a Node.js harness with built-in modules only, embedding a digest-pinned WebAssembly module (`wasm32-wasip1`) |
| `payload/MANIFEST.json` | Public facts about the build: digests, sizes, target, imports and exports, profile parameters |
| `evidence/` | The logs recorded at build time: `info` (text and JSON), the `pass`, `replay`, `wrong` and `run` scenarios, TAP test results and timings, `PROOF.md`, and the circuit's sha256 |
| `whitepaper/ITPOK-WHITEPAPER.md`, `whitepaper/ITPOK-WHITEPAPER.pdf` | The white paper, "Information-Theoretic Proof of Knowledge by Dynamic Fiber Projection" (30 November 2026), in Markdown source and PDF (18 pages). The two figures that the Markdown source references are embedded only in the PDF |
| `SHA256SUMS` | sha256 of every other file in the repository |

Identities:

- Circuit file sha256: `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`, 326,486 bytes.
- Embedded WASM sha256: `fc3a54940de6f2a00a9a79cdc96da7de2144ad3046f13f6eb54be2cc47bde5f8`, 229,813 bytes.
- Circuit_ID: `768c30c23bda486b`.

## Quick start

You need Node.js 18 or later. The logs were recorded with Node v24.22.1. The circuit uses no network and no npm packages.

```
sha256sum -c SHA256SUMS                       # or: shasum -a 256 -c SHA256SUMS
node payload/itpok-circuit.mjs info           # public parameters and key-space figures
node payload/itpok-circuit.mjs info --json
node payload/itpok-circuit.mjs run    --seed 21 --clock 1700000000   # the full scenario
node payload/itpok-circuit.mjs pass   --seed 21 --clock 1700000000   # holder proves:      ALLOWED / circuit_accepted_and_burned
node payload/itpok-circuit.mjs replay --seed 21 --clock 1700000000   # same witness again: REPLAY / spent_record
node payload/itpok-circuit.mjs wrong  --seed 21 --clock 1700000000   # blind and one-symbol-off guesses: DENIED / ceremony_rejected
```

Add `--json` to any run command for JSON lines. Exit code 0 means that every check in the scenario passed. Runs are deterministic for a given seed and clock: with `--seed 21 --clock 1700000000`, the `run` and `pass` output reproduces `evidence/run.log.txt` and `evidence/pass.log.txt` byte for byte.

## What the demonstration shows

- **Acceptance.** The holder's prover answers 64 frames, each with a masked residue in `Z_70`, and the verifier accepts. The event is then SPENT and its masks are zeroized.
- **Single use.** Presenting the same witness again returns `REPLAY`. Presenting it to a new event is refused, because the frames and masks are fresh.
- **Refusal.** A blind guess and a guess with one symbol wrong are both refused with the same wire token, `DENIED / ceremony_rejected`, so the cause is not revealed.
- **Rate limiting.** After three failures the holder receives `RATE_LIMITED`.
- **Slice.** In a one-turn test instance, exactly 1 of the 70 candidate residues is accepted.
- **Key-space figures.** `info` prints the online bound, `70^-64 = 2^-392.27` per event, alongside the sizes of the offline search spaces.

## Threat model

The bound `Pr[acceptance] ≤ Q · 70^-64` over `Q` presentations is information-theoretic under a **remote-endpoint-only** model. In that model the adversary can request events and submit witnesses to a verifier it cannot inspect, and it may use unlimited classical, quantum or AI-assisted computation. The bound does not depend on factoring, discrete logarithms or any other hardness assumption.

The following are outside the model, and each defeats the bound:

- **Holding this file.** It contains the secrets and the prover. This published file is therefore *not* an instance of the protected endpoint; it shows how such an endpoint behaves.
- Reading the host's memory, and timing or other side channels.
- Insiders at the minting step.
- Relay of live frames to a genuine holder.
- Observation of a human holder's fiber selections at the interface. This is analysed in the white paper; a single observed session reduces the margin from about 392 bits to about 47 bits.

Other limits of the prototype:

- The masks come from SHAKE256 keyed by a 512-bit secret, so hiding of captured transcripts is computational.
- The commitment is a SHA-512 hash commitment.
- Constant-time behaviour is best effort under the JavaScript JIT.
- Spent and rate-limit state lasts for one process run.
- The 256-bit "effective floor" printed by `info` is conditional. It applies to attacks on the mask key or on a published digest, not to someone holding the file.

## Notes on the evidence

The logs in `evidence/` are unmodified copies of the build-time records. They refer to the circuit by its original build location, `release/itpok-circuit.mjs`; in this repository the same file, with the same sha256, is `payload/itpok-circuit.mjs`. `PROOF.md` also lists build logs that are not included here (mint, package, wipe and WASIX-attempt logs), and it refers to the build script, which is not included either. The Rust source, mint scripts and build configuration are not part of this repository.

## Licence

No licence is granted. The original prototype was marked closed source (`"licence": "none (closed source)"` in `MANIFEST.json`). Publishing this repository does not grant any right to copy, modify or redistribute its contents.
