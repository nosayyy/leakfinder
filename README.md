<h1 align="center">LeakFinder</h1>

<p align="center">
  <strong>Lightweight static analysis for finding secrets in source code</strong>
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.10+-3776ab"/>
  <img alt="PyYAML" src="https://img.shields.io/badge/PyYAML-6.0+-c93c37"/>
  <img alt="License" src="https://img.shields.io/badge/license-MIT-green"/>
</p>

---

## About

LeakFinder recursively scans directories for hardcoded secrets, API keys,
tokens, passwords, and private-key headers. It uses regular-expression rules
and reports each finding with a file path, line number, severity, and masked
secret value.

The scanner respects `.gitignore` files and skips common generated directories,
binary file extensions, and files larger than 5 MB.

## Features

- Detects AWS access keys, GitHub tokens, JWTs, private keys, API keys, and passwords
- Uses severity levels: critical, high, medium, and low
- Supports custom regex rules through a YAML file
- Respects `.gitignore` rules
- Skips common build, dependency, and virtual-environment directories
- Masks detected secrets in console and report output
- Supports exporting a report to a file

## Requirements

- Python 3.10 or newer
- PyYAML
- pathspec

Install from PyPI:

```bash
pip install leakfinder-cli
```

## Build from source

```bash
git clone https://github.com/nosayyy/leakfinder.git
cd leakfinder

python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

For a plain runtime installation without development dependencies:

```bash
python -m pip install .
```

## Usage

Scan a directory:

```bash
leakfinder ./my-project
```

Save the report to a file:

```bash
leakfinder ./my-project --output report.txt
```

Use a custom rules file:

```bash
leakfinder ./my-project --rules ./custom-rules.yaml
```

Example output:

```text
[HIGH] /path/to/project/config.py:12
  GitHub Personal Access Token
  ghp_******************************wd12

Total: 1 finding(s)
```

The process exits with:

- `0` when no secrets are found
- `1` when findings are found
- `2` when the supplied path is not a directory

## Custom rules

Create a YAML file with a `rules` list:

```yaml
rules:
  - id: aws-access-key
    description: AWS Access Key ID
    regex: 'AKIA[0-9A-Z]{16}'
    severity: high

  - id: github-token
    description: GitHub Personal Access Token
    regex: 'ghp_[A-Za-z0-9]{36}'
    severity: high

  - id: private-key
    description: Private key header
    regex: '-----BEGIN (RSA |EC |DSA |OPENSSH )?PRIVATE KEY-----'
    severity: critical
```

Supported severity values are `critical`, `high`, `medium`, and `low`.
Findings are sorted by severity, then path, then line number.

Pass the file with `--rules`:

```bash
leakfinder ./my-project --rules custom-rules.yaml
```

## Built-in rules

LeakFinder includes rules for:

| Rule | Severity | Description |
|---|---|---|
| `aws-access-key` | High | AWS access key ID |
| `github-token` | High | GitHub personal access token |
| `private-key` | Critical | Private key header |
| `jwt` | Medium | JSON Web Token |
| `generic-api-key` | Medium | Hardcoded API key |
| `generic-password` | Medium | Hardcoded password |

## Scan behavior

The walker skips these directories:

```text
.git
node_modules
venv
.venv
__pycache__
dist
build
.idea
.vscode
```

It also skips common binary and media extensions, including images, archives,
executables, libraries, audio, video, and compiled Python/Java files. Files
larger than 5 MB are ignored.

The root `.gitignore` is loaded when present. Path matching follows
`gitwildmatch` rules through `pathspec`.

## Testing

Run the test suite with `pytest`:

```bash
python -m pip install -e ".[dev]"
pytest
```

## Project structure

```text
.
├── pyproject.toml
├── requirements.txt
├── LICENSE.md
├── src
│   └── leakfinder_cli
│       ├── cli.py       — argument parsing and exit codes
│       ├── scanner.py   — file scanning and finding creation
│       ├── walker.py    — recursive walking and exclusions
│       ├── rules.py     — YAML rule loading
│       ├── report.py    — console/report formatting
│       └── data
│           └── rules.yaml — built-in detection rules
└── tests
    ├── test_rules.py
    └── test_scanner.py
```

## Limitations

- Detection is regex-based and can produce false positives
- It can miss secrets that do not match a built-in or custom rule
- It scans UTF-8-compatible text with invalid bytes ignored
- It does not inspect files larger than 5 MB
- It does not scan several directories and file types listed above

## License

LeakFinder is distributed under the MIT License.
See [LICENSE.md](LICENSE.md) for details.
