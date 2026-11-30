# Changelog

All notable changes to this repository are listed here. The repository is the maximal reference demonstration of ITPOK: the full 50,050-entry catalog, 70 fibers and L = T = 64 turns per event. Lighter profiles are possible as separate builds. The circuit itself, `payload/itpok-circuit.mjs` (sha256 `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`, Circuit_ID `768c30c23bda486b`), has not changed since v1.0.

## v1.1.1 (2026-11-30): documentation, threat model restated

### Changed

- `README.md`: the Threat model section, including its lists of out-of-model conditions and prototype limits, is replaced by a restated **Threat Model** with **Security Coverage** and **Reference Implementation** subsections.
- `USAGE.md`: pointer to the README Threat Model.
- `SHA256SUMS`: updated for the changed files.

No change to the circuit (`payload/itpok-circuit.mjs`, sha256 `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`), the executables in `bin/` or the white paper.

## v1.1 (2026-11-30): standalone executables

### Added

- `bin/` with standalone executables of the unchanged v1.0 circuit for five platforms, so that it can be run without Node.js:
  - `itpok-circuit-macos-arm64.tar.xz` (macOS, Apple silicon)
  - `itpok-circuit-macos-x64.tar.xz` (macOS, Intel)
  - `itpok-circuit-linux-x64.tar.xz` (Linux x86-64, glibc)
  - `itpok-circuit-linux-arm64.tar.xz` (Linux arm64, glibc)
  - `itpok-circuit-windows-x64.zip` (Windows x64)
- `bin/SHA256SUMS.txt` with the sha256 of each archive and of each executable inside it.
- `USAGE.md`: per-OS instructions, the `info` and `run` commands, checksum verification, the notes on unsigned executables (macOS Gatekeeper, Windows SmartScreen), and the Node.js fallback.
- This `CHANGELOG.md`.

### Changed

- `README.md`: short usage section linking to `USAGE.md`, and the new files in the contents table.
- `SHA256SUMS`: entries for the new files and the updated README.

### Notes

- Built with Bun 1.4.4 (`bun build --compile`) from `payload/itpok-circuit.mjs`, unchanged.
- The Linux x64 and macOS arm64 executables were run and reproduce `evidence/info.log.txt`, `info-json.log.txt`, `run.log.txt`, `pass.log.txt`, `replay.log.txt` and `wrong.log.txt` byte for byte. The macOS x64, Linux arm64 and Windows x64 executables were built the same way but not run on their platforms.
- Each executable is 85 to 110 MB by design, since it carries the full reference circuit and catalog with a bundled runtime. They are stored as compressed archives because GitHub accepts files of at most 100 MB. Lighter profiles are possible as separate builds.
- The executables are not signed or notarized. They embed the same public synthetic secrets as the `.mjs` file and protect nothing.

## v1.0 (2026-11-30): demonstration circuit and white paper

Initial publication (commit `ef2efda`), followed by README and white-paper revisions.

- `payload/itpok-circuit.mjs`: the ITPOK-UTF8-70F-64L-V1 demonstration circuit, a Node.js harness with built-in modules only, embedding a digest-pinned WebAssembly module (`wasm32-wasip1`, sha256 `fc3a54940de6f2a00a9a79cdc96da7de2144ad3046f13f6eb54be2cc47bde5f8`). Parameters `H = 70` fibers, `L = 64` turns, catalog `N = 50,050`.
- `payload/MANIFEST.json`: public build facts.
- `evidence/`: the build-time run logs (`info`, `run`, `pass`, `replay`, `wrong`), TAP test results and timings, `PROOF.md` and the circuit sha256.
- `whitepaper/`: "Information-Theoretic Proof of Knowledge by Dynamic Fiber Projection", Markdown and PDF with figures. Published on Zenodo, DOI [10.5281/zenodo.24693000](https://doi.org/10.5281/zenodo.24693000).
- `README.md` and `SHA256SUMS`.
