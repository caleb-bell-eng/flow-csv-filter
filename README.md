# flow-csv-filter

> Lightweight Python CLI utility (dd796e) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/caleb-bell-eng/flow-csv-filter.git
cd flow-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "relay| cache| orbit"
csv-filter --verbose
```

## Highlights

- Build `0.3.3` tested on Python 3.10+ with zero external dependencies.
- Deterministic token normalization with configurable `|` separator.
- Clean exit code convention for CI/CD scripting.

## License

Apache-2.0 License. Copyright (c) 2026 caleb-bell-eng.
