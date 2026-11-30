# PROOF: ITPOK-UTF8-70F-64L-V1 prototype circuit

Built on the box on 2026-11-30 08:21 PST by `scripts/build.sh`, which ran mint → build → package → runs and tests → wipe.

- Circuit file: `prototypes/itpok-demo-circuit/release/itpok-circuit.mjs`, sha256 `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`
- Embedded WASM: sha256 `fc3a54940de6f2a00a9a79cdc96da7de2144ad3046f13f6eb54be2cc47bde5f8`, 229813 bytes, target **wasm32-wasip1**. WASIX was tried and fell back; see `wasix-attempt.log.txt`
- Circuit_ID 768c30c23bda486b. The enrolment is synthetic and anyone holding the file can run it. This is a mechanism demonstration, not proof that a person knows a secret.

## Results (seed 21, clock 1700000000)

| Check | Wire result | Local cause | Log |
|---|---|---|---|
| Holder proves and presents | ALLOWED / circuit_accepted_and_burned | PASS; event SPENT; mask_zeroized true | pass.log.txt |
| Same witness replayed | REPLAY / spent_record | EVENT_SPENT | replay.log.txt |
| Witness replayed on a new event | DENIED / ceremony_rejected | STATE_MALFORMED | replay.log.txt |
| Blind guess | DENIED / ceremony_rejected | STATE_MALFORMED | wrong.log.txt |
| One symbol wrong | DENIED / ceremony_rejected | FAIL | wrong.log.txt |
| Denials identical on the wire | wire_uniform true | — | wrong.log.txt, run.log.txt |
| Holder after 3 failures | RATE_LIMITED / rate_limited | — | run.log.txt |
| Slice (throwaway k′, d′) | 70 candidates, 1 accepting, 0 cross-frame replays accepted | — | run.log.txt |
| Tests | 14/14 passed | — | tests.tap.txt |

The online bound is 70^-64 = 2^-392.27 ≈ 10^-118.09 per event, with one try per event.
The effective offline floor is 2^256, set by SHAKE256 or Grover; see info.log.txt.

## Secret hygiene

The following were overwritten, then deleted, after the tests: `generated/secrets.rs`, the private mint record, the probe circuit and every
`target*` directory. See wipe.log.txt. The leak tests ran against the mint record *before* it was wiped. They found that `info` and the
run output contain no tape, opening, commitment or catalog tag, credential, permutation, labels or catalog order.
The zeroization probe found that the mask region was non-zero after S0 and was all zero after the verdict.

## Files

| File | Contents |
|---|---|
| info.log.txt | `info` (human-readable) |
| info-json.log.txt | `info --json` |
| pass.log.txt, replay.log.txt, wrong.log.txt, run.log.txt | Scenario runs |
| tests.tap.txt | TAP results |
| tests-timing.log.txt | Time taken by each test |
| mint.log.txt | Public mint summary: Circuit_ID and pool counts |
| package.log.txt | Package step output |
| sha256.log.txt | Circuit file sha256 |
| wipe.log.txt | Confirms the secret artifacts are gone |
| wasix-attempt.log.txt | Evidence for the WASIX fallback |

## Gaps

- Constant time is best effort under the JIT. The timing medians are about 0.03 ms each, and the test tolerance is 1.5×.
- Spent state lasts only for one run.
- The SHAKE reader state is not explicitly zeroized.
- Host memory can be read; the threat model is remote-only.
- Each rebuild re-mints a new circuit.

See the README's "Known gaps" section.
