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

## Docker

```bash
# From Docker Hub
docker pull jack15121/scomp-link:latest

# From GitHub Container Registry
docker pull ghcr.io/giacomosaccaggi/scomp-link:latest

# Run CLI commands
docker run jack15121/scomp-link describe --data /data/train.csv

# Run MCP server
docker run jack15121/scomp-link mcp

# Serve a model
docker run -p 8080:8080 -v ./models:/models jack15121/scomp-link serve --artifact /models/model.scomp --port 8080
```

## From Source

```bash
git clone https://github.com/GiacomoSaccaggi/scomp_link.git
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

## Available On

| Platform | Link |
|----------|------|
| PyPI | [pypi.org/project/scomp-link](https://pypi.org/project/scomp-link/) |
| GitHub | [github.com/GiacomoSaccaggi/scomp_link](https://github.com/GiacomoSaccaggi/scomp_link) |
| Docker Hub | [hub.docker.com/r/jack15121/scomp-link](https://hub.docker.com/r/jack15121/scomp-link) |
| GHCR | [ghcr.io/giacomosaccaggi/scomp-link](https://github.com/GiacomoSaccaggi/scomp_link/pkgs/container/scomp-link) |
| HF Space (MCP) | [huggingface.co/spaces/Euribor512/scomp-link](https://huggingface.co/spaces/Euribor512/scomp-link) |
| Smithery (MCP) | [smithery.ai/servers/giacomosaccaggi/scomp-link](https://smithery.ai/servers/giacomosaccaggi/scomp-link) |
