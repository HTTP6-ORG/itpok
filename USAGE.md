# Using the ITPOK demonstration circuit

The circuit can be run in two ways:

1. **Standalone executable** from `bin/`. No Node.js is needed.
2. **Node.js** with `payload/itpok-circuit.mjs` (the fallback, described at the end).

This repository is the **maximal reference demonstration** of ITPOK: the full 50,050-entry catalog, 70 fibers and L = T = 64 turns per event, with the whole catalog and enrolment embedded in every build. Lighter profiles (smaller catalogs or fewer turns) are possible as separate builds.

The security model and its coverage are set out in the README under [Threat Model](README.md#threat-model).

Both forms run the same circuit, `ITPOK-UTF8-70F-64L-V1`, Circuit_ID `768c30c23bda486b`, and produce the same output.

> **Demo-secrets warning.** Every form of the circuit, including each executable in `bin/`, embeds the synthetic enrolment (credential, fiber permutation, catalog, commitment opening and DRBG keys). These values are public. The circuit demonstrates the mechanism and protects nothing. Never use it to authenticate a real person, account or transaction.

## 1. Pick the archive for your system

| System | Archive in `bin/` | Executable inside |
|---|---|---|
| macOS, Apple silicon (M1 and later) | `itpok-circuit-macos-arm64.tar.xz` | `itpok-circuit-macos-arm64` |
| macOS, Intel | `itpok-circuit-macos-x64.tar.xz` | `itpok-circuit-macos-x64` |
| Linux x86-64 (glibc) | `itpok-circuit-linux-x64.tar.xz` | `itpok-circuit-linux-x64` |
| Linux arm64 (glibc) | `itpok-circuit-linux-arm64.tar.xz` | `itpok-circuit-linux-arm64` |
| Windows x64 | `itpok-circuit-windows-x64.zip` | `itpok-circuit-windows-x64.exe` |

Each executable is 85 to 110 MB. That size is intended: each one carries the full reference circuit, its complete catalog and a bundled JavaScript runtime. They are stored as compressed archives because GitHub accepts files of at most 100 MB.

To download a single archive without cloning, use the raw URL, for example:

```
curl -LO https://github.com/HTTP6-ORG/itpok/raw/main/bin/itpok-circuit-macos-arm64.tar.xz
curl -LO https://github.com/HTTP6-ORG/itpok/raw/main/bin/SHA256SUMS.txt
```

## 2. Verify the checksum

Check the archive before you extract it, and the executable after.

macOS:

```
cd bin
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

Linux:

```
cd bin
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Windows (PowerShell):

```
cd bin
Get-FileHash .\itpok-circuit-windows-x64.zip -Algorithm SHA256
```

Compare the printed hash with the line for that file in `SHA256SUMS.txt`. Every line must match. Run the same check again after extracting, so that the executable is checked as well.

## 3. Extract and run

### macOS

```
tar -xJf itpok-circuit-macos-arm64.tar.xz        # or itpok-circuit-macos-x64.tar.xz
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
./itpok-circuit-macos-arm64 info
./itpok-circuit-macos-arm64 run --seed 21 --clock 1700000000
```

The executables are **not signed or notarized** by Apple. If the archive was downloaded with a browser, Gatekeeper blocks the first run ("cannot be opened because the developer cannot be verified"). After you have checked the sha256, either remove the quarantine attribute:

```
xattr -d com.apple.quarantine ./itpok-circuit-macos-arm64
```

or, in Finder, Control-click (right-click) the file, choose **Open**, and confirm. A file fetched with `curl` or `git` is normally not quarantined and runs directly.

### Linux

```
tar -xJf itpok-circuit-linux-x64.tar.xz          # or itpok-circuit-linux-arm64.tar.xz
sha256sum -c SHA256SUMS.txt --ignore-missing
./itpok-circuit-linux-x64 info
./itpok-circuit-linux-x64 run --seed 21 --clock 1700000000
```

The Linux executables are linked against glibc. They do not run on musl systems such as Alpine; use the Node fallback there.

### Windows

In File Explorer, right-click `itpok-circuit-windows-x64.zip` and choose **Extract All**, or in PowerShell:

```
Expand-Archive .\itpok-circuit-windows-x64.zip -DestinationPath .
Get-FileHash .\itpok-circuit-windows-x64.exe -Algorithm SHA256
.\itpok-circuit-windows-x64.exe info
.\itpok-circuit-windows-x64.exe run --seed 21 --clock 1700000000
```

The executable is **not code-signed**. Microsoft Defender SmartScreen may show "Windows protected your PC". After you have checked the sha256, choose **More info**, then **Run anyway**. Run it from a terminal (PowerShell or Command Prompt); it is a console program and prints its result there.

## 4. Commands

Replace `itpok` below with the executable for your system (for example `./itpok-circuit-linux-x64`), or with `node payload/itpok-circuit.mjs`.

```
itpok info                                         # public parameters and key-space figures
itpok info --json
itpok run    --seed 21 --clock 1700000000          # the full scenario
itpok pass   --seed 21 --clock 1700000000          # holder proves:      ALLOWED / circuit_accepted_and_burned
itpok replay --seed 21 --clock 1700000000          # same witness again: REPLAY / spent_record
itpok wrong  --seed 21 --clock 1700000000          # blind and one-symbol-off guesses: DENIED / ceremony_rejected
```

Add `--json` to any run command for JSON lines. Exit code 0 means that every check in the scenario passed. Output is deterministic for a given seed and clock. With `--seed 21 --clock 1700000000`, the output reproduces the logs in `evidence/` byte for byte:

| Command | Expected output |
|---|---|
| `info` | `evidence/info.log.txt` |
| `info --json` | `evidence/info-json.log.txt` |
| `run --seed 21 --clock 1700000000` | `evidence/run.log.txt` |
| `pass --seed 21 --clock 1700000000` | `evidence/pass.log.txt` |
| `replay --seed 21 --clock 1700000000` | `evidence/replay.log.txt` |
| `wrong --seed 21 --clock 1700000000` | `evidence/wrong.log.txt` |

To compare on macOS or Linux, from the repository root:

```
./bin/itpok-circuit-linux-x64 run --seed 21 --clock 1700000000 | cmp - evidence/run.log.txt && echo identical
```

Every line of the `run` output carries `"circuit_id":"768c30c23bda486b"`.

## 5. Node.js fallback

If no executable fits your system, or you prefer to run the published source file directly, use Node.js 18 or later (the logs were recorded with Node v24.22.1). The circuit uses no network and no npm packages.

```
shasum -a 256 -c SHA256SUMS            # or: sha256sum -c SHA256SUMS
node payload/itpok-circuit.mjs info
node payload/itpok-circuit.mjs run --seed 21 --clock 1700000000
```

`payload/itpok-circuit.mjs` has sha256 `13af2f1eb38a6a0b1f10ce9ee334a29452dadd366a8287ab7e8b303636e45345`.

## How the executables were built

Each executable was built from `payload/itpok-circuit.mjs`, unchanged (sha256 above), with Bun 1.4.4:

```
bun build --compile --target=bun-<os>-<arch> payload/itpok-circuit.mjs --outfile itpok-circuit-<os>-<arch>
```

with targets `bun-darwin-arm64`, `bun-darwin-x64`, `bun-linux-x64`, `bun-linux-arm64` and `bun-windows-x64`. Bun cross-compiles all five targets from one Linux host. The bundle embeds the circuit's WebAssembly module unchanged, and the harness still checks that module's pinned sha256 (`fc3a5494…de5f8`) before it runs.

Verified before publication:

- `itpok-circuit-linux-x64`, on Linux x86-64: `info`, `info --json`, `run`, `pass`, `replay` and `wrong` identical byte for byte to `evidence/`; Circuit_ID `768c30c23bda486b`; exit code 0.
- `itpok-circuit-macos-arm64`, on macOS (Apple silicon): the same six comparisons identical byte for byte; Circuit_ID `768c30c23bda486b`; exit code 0.
- `itpok-circuit-macos-x64`, `itpok-circuit-linux-arm64` and `itpok-circuit-windows-x64.exe` were built the same way but have not been run on their own platforms.
