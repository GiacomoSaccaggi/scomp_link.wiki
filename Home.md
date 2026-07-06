# scomp-link Wiki

Welcome to the **scomp-link** wiki — the end-to-end ML toolkit with 25 CLI commands, 39 chart types, and native AI agent integration.

## Navigation

- [[Getting Started]]
- [[CLI Reference]]
- [[Python API]]
- [[Visualization Guide]]
- [[Agent Integration]]
- [[Examples]]
- [[FAQ & Troubleshooting]]

## Quick Install

```bash
pip install scomp-link
```

## What's New (v1.2.0)

- **25 CLI commands** (was 13): added `text`, `cluster`, `tune`, `validate`, `monitor`, `serve`, `export`, `pipeline`, `describe`, `list-models`, `check-deps`, `mcp`
- **MCP Server** for AI agent integration (Claude, Kiro, Cursor, VS Code)
- **Agent Skill** (SKILL.md) for zero-dependency agent usage
- **`--format` flag** on run/validate/tune for json/csv/table output
- **`--plot` flag** on forecast/drift/anomaly/cluster/compare
- **YAML pipeline** — run entire workflows from config
- **REST API** — `scomp-link serve` deploys a model instantly
- **Model export** — pickle, joblib, ONNX
- **81% test coverage** with 279 tests + 34 examples
