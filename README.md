# flow-hash-verifier

> Lightweight Python CLI utility (b9eece) for hash verifier with clean stdout formatting.

## Installation

```bash
git clone https://github.com/moritz-schaefer-eng/flow-hash-verifier.git
cd flow-hash-verifier
pip install .
```

## Usage

```bash
hash-verifier --input "prism; vertex; pulse"
hash-verifier --verbose
```

## Highlights

- Build `0.2.8` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 moritz-schaefer-eng.
