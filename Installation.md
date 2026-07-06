# Installation

## Standard Install

```bash
pip install scomp-link
```

Requires Python 3.10+. All dependencies (numpy, pandas, scikit-learn, torch, transformers, etc.) are included.

## Optional Extras

```bash
# MCP server for AI agent integration
pip install scomp-link[mcp]

# Flask for REST API serving
pip install scomp-link[serve]

# Development (pytest + coverage)
pip install scomp-link[dev]
```

## From Source

```bash
git clone https://github.com/GiacomoSaccaggi/scomp-link.git
cd scomp_link
pip install -e ".[dev]"
```

## Verify Installation

```bash
scomp-link --version
scomp-link check-deps
```

## Supported Python Versions

| Python | Status |
|--------|--------|
| 3.10 | ✅ Supported |
| 3.11 | ✅ Supported |
| 3.12 | ✅ Supported |
| 3.13 | ✅ Supported |
| 3.14 | ⚠️ Experimental (no TensorFlow) |
