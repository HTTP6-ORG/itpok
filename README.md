# ITPOK-UTF8-70F-64L-V1: demonstration circuit, evidence and white paper

This repository contains a single built demonstration circuit for ENI6MA's Information-Theoretic Proof of Knowledge (ITPOK) protocol, the logs of the runs and tests recorded when it was built, and the white paper.

Full derivations, theorems and references: [whitepaper/ITPOK-WHITEPAPER.md](whitepaper/ITPOK-WHITEPAPER.md) (PDF: [whitepaper/ITPOK-WHITEPAPER.pdf](whitepaper/ITPOK-WHITEPAPER.pdf)).

## Citation

The white paper is on Zenodo: [https://zenodo.org/records/24693000](https://zenodo.org/records/24693000).

- Version DOI (this release): [10.5281/zenodo.24693000](https://doi.org/10.5281/zenodo.24693000)
- Concept DOI (newest version): [10.5281/zenodo.24692999](https://doi.org/10.5281/zenodo.24692999)

F. D. Rosario, L. G. Wang, O. Sulea, F. Perez, T. Elgamal, and L. Root, “Information-Theoretic Proof of Knowledge by Dynamic Fiber Projection”, Nov. 30, 2026, Academic Press. doi: [10.5281/zenodo.24693000](https://doi.org/10.5281/zenodo.24693000).

## Theory in brief

ITPOK verifies a private credential relation by dynamic fiber projection and fresh masking. The circuit partitions a catalog of $N=50{,}050$ Unicode ranks into $H=70$ balanced fibers and requires $L=64$ masked residues per event. For an enrolled credential $`K=(k_1,\ldots,k_L)`$ and private bijection $`d\in S_H`$, each turn forms

```math
y_t=d(c_t(k_t)),\qquad z_t=(y_t+m_t)\bmod H,
```

where $`c_t`$ is the public frame projection and $`m_t`$ is an independent session mask. Acceptance requires every required turn to match and the calibration check to pass. There is no partial credit.

Under uniform enrollment on the balanced catalog, and with a public view that discloses no rank-dependent information before the witness is committed, each complete response is uniform on a domain of size $H^L$. The single-event blind-forgery probability is therefore

```math
\varepsilon_{\mathrm{blind}}=H^{-L}=70^{-64}\approx8.20\times10^{-119},
\qquad
\lambda_{\mathrm{blind}}=L\log_2 H=64\log_2 70\approx392.27\text{ bits}.
```

For at most $Q$ independent events with fresh masks, the union bound is

```math
\Pr[\text{at least one forgery}]\le\min(1,Q\cdot 70^{-64}).
```

Ideal independent masks for calibration and response occupy $H+L=134$ residues and give an ideal joint guessing exponent $`134\log_2 70\approx821.32`$ bits. Static credential-and-bijection cardinality is $`50{,}050^{64}\cdot 70!\approx6.92\times10^{400}`$ (about $1{,}332$ bits). These are configuration counts and guessing bounds under the stated experiment. They are not estimates of wall-clock attack duration.

## Why information-theoretic proofs differ from computational hardness

Modern public-key cryptography, from Diffie–Hellman (1976) through RSA (1978) and Elgamal (1985), relates public mathematical data to a secret through a computation believed to resist efficient inversion. Security statements then track the best known algorithms: factoring, discrete logarithms, lattice or hash assumptions, and their quantum analogues. When those algorithms improve, as with Shor's polynomial-time quantum factoring and discrete-logarithm algorithms, or with AI-assisted discovery of new cryptanalytic techniques, the computational cost estimate changes. The security claim is conditional on an evolving hardness frontier.

Information-theoretic authentication, in the line of Shannon's secrecy systems and Wegman–Carter universal hashing, takes a different premise. The adversary's success probability is bounded by the information available in a defined view, not by the work required to invert a public instance. Additional computation on the same view cannot create a correlation that the conditional distribution does not already admit.

ITPOK applies that premise to event-bound proof of knowledge inside a secure automated enclave:

1. **Conditional unpredictability.** Theorem 1 of the white paper states that a correct complete response has probability $H^{-L}$ under the listed enrollment and disclosure assumptions. The bound holds for an adversary with unrestricted classical, quantum or AI-assisted computation that is limited to the classical query interface.
2. **Independence from number-theoretic hardness.** The acceptance predicate uses private projection, modular addition in $`\mathbb{Z}_{70}`$ and equality. It exposes no RSA modulus and no public discrete-logarithm instance. Progress on factoring or elliptic-curve discrete logarithms does not change the conditional distribution of the private response.
3. **Fresh masking across events.** Theorem 2 gives perfect secrecy of the ideally masked residue vector relative to the unmasked private vector. Independently refreshed masks keep captured prior transcripts from fixing the next valid witness.
4. **Classical interface vs coherent search.** A remote claimant, including a quantum computer, submits classical witnesses to single-use events. Grover-style coherent search of a fixed target does not apply to that interface; the operative aggregate bound remains $`Q\cdot 70^{-64}`$.

The implication for system design is scoped: where the enclave withholds enrollment and mask state and enforces the classical, single-use interface, the core guessing guarantee does not depend on the future efficiency of cryptanalysis. Computational cryptography remains necessary for other goals (public verifiability, transferable signatures, key exchange over open channels). ITPOK addresses private, event-bound witness verification under an information restriction. The two traditions answer different security experiments; for the experiment ITPOK defines, the information-theoretic bound is the stronger type of guarantee because it does not rest on a conjectured computational lower bound.

Canonical parameters, proofs, historical comparison tables and references are in [whitepaper/ITPOK-WHITEPAPER.md](whitepaper/ITPOK-WHITEPAPER.md).

## How the circuit is hardened

A hardened deployment keeps the enrolled credential, the fiber permutation and the per-event mask state inside an authorized proving and verifying boundary. The public view is limited to challenge metadata, masked witnesses and one terminal verdict. The verifier does not publish intermediate match state.

Hardening controls that the circuit and the production design enforce:

1. **Fresh masks.** Each event draws independent secret masks. Prior transcripts do not fix the next valid residue vector.
2. **Event binding.** Each `Event_ID` is bound to the intended claimant, verifier, destination, request contents and expiry before admission.
3. **Single use.** On acceptance the event is marked SPENT, its masks are zeroized, and the same witness returns `REPLAY`. A new event gets new frames and new masks.
4. **Uniform refusal.** Wrong guesses return the same wire token, `DENIED / ceremony_rejected`, so the failure cause is not disclosed on the wire.
5. **Rate limit.** After a fixed number of failures the holder receives `RATE_LIMITED`.
6. **Atomic consumption.** The production design retires the event before any protected effect is applied, so a consumed witness cannot authorize a second operation.
7. **Binary integrity.** The harness loads a digest-pinned WebAssembly module (`wasm32-wasip1`). The published digests in `SHA256SUMS` and `MANIFEST.json` are the check for that artifact.

The bound $`\Pr[\text{acceptance}]\le Q\cdot 70^{-64}`$ holds for a remote endpoint that withholds enrollment and mask state and that exposes only the classical query interface above. This repository's runnable file is a mechanism demonstration: it embeds synthetic enrollment so the acceptance, replay and refusal paths can be reproduced. A hardened endpoint does not ship those secrets with the public artifact.

## Contents

| Path | What it is |
|---|---|
| `payload/itpok-circuit.mjs` | The circuit: a Node.js harness with built-in modules only, embedding a digest-pinned WebAssembly module (`wasm32-wasip1`) |
| `payload/MANIFEST.json` | Public facts about the build: digests, sizes, target, imports and exports, profile parameters |
| `evidence/` | The logs recorded at build time: `info` (text and JSON), the `pass`, `replay`, `wrong` and `run` scenarios, TAP test results and timings, `PROOF.md`, and the circuit's sha256 |
| `whitepaper/ITPOK-WHITEPAPER.md` | White paper Markdown. Display math uses GitHub math fences; inline math uses `$`. Figures: `itpok-architecture.png`, `itpok-exponents.png` |
| `whitepaper/ITPOK-WHITEPAPER.pdf` | Same white paper as PDF (18 pages) |
| `bin/` | Standalone executables of the same maximal reference circuit for macOS (arm64, x64), Linux (x64, arm64) and Windows (x64), compressed, with `bin/SHA256SUMS.txt`. See [USAGE.md](USAGE.md) |
| `USAGE.md` | How to verify and run the executables on each OS, and the Node.js fallback |
| `CHANGELOG.md` | Changes by version |
| `SHA256SUMS` | sha256 of every other file in the repository |

Identities:

- Circuit file sha256: `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`, 326,486 bytes.
- Embedded WASM sha256: `fc3a54940de6f2a00a9a79cdc96da7de2144ad3046f13f6eb54be2cc47bde5f8`, 229,813 bytes.
- Circuit_ID: `768c30c23bda486b`.

## Usage

This repository is the **maximal reference demonstration** of ITPOK: the full 50,050-entry catalog, $H = 70$ fibers and $L = T = 64$ turns per event, with the whole catalog and enrolment embedded in each build. The large size of the executables is intended. Lighter profiles (smaller catalogs or fewer turns) are possible as separate builds.

Standalone executables are in [`bin/`](bin/), so the circuit runs without Node.js. Pick the archive for your system, check it against `bin/SHA256SUMS.txt`, extract it and run it:

```
cd bin
shasum -a 256 -c SHA256SUMS.txt --ignore-missing     # Linux: sha256sum -c SHA256SUMS.txt --ignore-missing
tar -xJf itpok-circuit-macos-arm64.tar.xz            # or -macos-x64, -linux-x64, -linux-arm64; Windows: itpok-circuit-windows-x64.zip
./itpok-circuit-macos-arm64 info
./itpok-circuit-macos-arm64 run --seed 21 --clock 1700000000
```

The executables are not signed. macOS Gatekeeper and Windows SmartScreen warn on first run. Per-OS instructions, the full command list, checksum steps and the Node.js fallback are in **[USAGE.md](USAGE.md)**. Changes by version are in [CHANGELOG.md](CHANGELOG.md).

## Quick start (Node.js)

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

- **Acceptance.** The holder's prover answers 64 frames, each with a masked residue in $`\mathbb Z_{70}`$, and the verifier accepts. The event is then SPENT and its masks are zeroized.
- **Single use.** Presenting the same witness again returns `REPLAY`. Presenting it to a new event is refused, because the frames and masks are fresh.
- **Refusal.** A blind guess and a guess with one symbol wrong are both refused with the same wire token, `DENIED / ceremony_rejected`, so the cause is not revealed.
- **Rate limiting.** After three failures the holder receives `RATE_LIMITED`.
- **Slice.** In a one-turn test instance, exactly 1 of the 70 candidate residues is accepted.
- **Key-space figures.** `info` prints the online bound, $70^{-64}=2^{-392.27}$ per event, alongside the sizes of the offline search spaces.

## Threat Model

The ITPOK circuit establishes an information-theoretic security bound under a protected remote-endpoint verification model, in which an adversary may request events, submit witnesses, observe public challenge frames and receive aggregate verification decisions while the private verification state remains within a trusted execution boundary.

The probability of successful blind forgery across Q presentations is bounded by:

```
Pr[forgery] ≤ Q · 70⁻⁶⁴
```

This corresponds to approximately 392 bits of information-theoretic blind-forgery resistance under the defined conditions of uniform conditional response entropy. The bound applies to adversaries with unrestricted classical, quantum, supercomputing, or AI-assisted computational resources and is independent of integer factorization, discrete logarithms, elliptic-curve mathematics, and other computational hardness assumptions.

### Security Coverage

- **Classical brute-force resistance:** An online response space of approximately 1.22 × 10¹¹⁸ possible combinations.
- **Quantum cryptanalysis resistance:** A verification predicate independent of the mathematical problems targeted by Shor’s algorithm.
- **AI-assisted cryptanalysis resistance:** Security derived from information uncertainty rather than computational difficulty.
- **Private verification:** Credentials, bijective mappings, session masks, and intermediate verification states remain within the trusted execution boundary.
- **Dynamic challenge generation:** Event-specific fiber projections and session masks establish dynamically constructed proof requirements.
- **Replay resistance:** Single-use proof events and spent-state enforcement within the execution lifecycle.
- **Transcript protection:** SHAKE256-based computational masking derived from a 512-bit secret.
- **Commitment integrity:** SHA-512-based cryptographic commitments.
- **Execution hardening:** Fixed-iteration verification and aggregate verdict generation designed to minimize observable information leakage.
- **Attempt governance:** Event retirement, presentation limits, and rate enforcement within the active execution environment.

### Reference Implementation

The published repository provides a maximally expanded, self-contained demonstration of the ITPOK construction using synthetic enrollment material and an integrated proving mechanism. It illustrates the operational behavior of the protected verification architecture, its combinatorial scalability, and its application to secure automated enclaves.

The reference implementation combines approximately 800,000 bits of idealized configuration capacity, 392 bits of theoretical online blind-forgery resistance, and a 256-bit generic quantum security reference for the specified computational mask-key and digest-preimage attack models.

## Notes on the evidence

The logs in `evidence/` are unmodified copies of the build-time records. They refer to the circuit by its original build location, `release/itpok-circuit.mjs`; in this repository the same file, with the same sha256, is `payload/itpok-circuit.mjs`. `PROOF.md` also lists build logs that are not included here (mint, package, wipe and WASIX-attempt logs), and it refers to the build script, which is not included either. The Rust source, mint scripts and build configuration are not part of this repository.

## Licence

No licence is granted. The original prototype was marked closed source (`"licence": "none (closed source)"` in `MANIFEST.json`). Publishing this repository does not grant any right to copy, modify or redistribute its contents.
