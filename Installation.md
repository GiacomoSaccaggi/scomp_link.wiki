# Installation

## From PyPI

```bash
pip install scomp-link
```

## From Source

```bash
git clone https://github.com/GiacomoSaccaggi/scomp_link.git
cd scomp_link
pip install -e ".[dev]"
```

## Requirements

- Python 3.10, 3.11, 3.12, or 3.13
- All dependencies are installed automatically

## Verify Installation

```bash
scomp-link --version
# scomp-link 1.1.1

python -c "import scomp_link; print(scomp_link.__version__)"
# 1.1.1
```

## Optional: Pre-commit Hooks

```bash
pip install pre-commit
pre-commit install
```

This enables automatic code formatting (ruff) on every commit.
