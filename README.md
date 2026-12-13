# lean-hash-verifier

> Lightweight Python CLI utility (a04cd7) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/laurabauer-stack/lean-hash-verifier.git
cd lean-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "bravo| nord| beacon"
hash-verifier --verbose
```

## Highlights

- Build `0.1.7` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 laurabauer-stack.
