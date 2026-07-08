# scomp-link Wiki

Welcome to the **scomp-link** wiki — the end-to-end ML toolkit with 25 CLI commands, 39 chart types, and native AI agent integration.

## Navigation

- [[Installation]]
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

## Use as AI Tool (zero install)

Connect any MCP-compatible agent (Claude, Kiro, Cursor, VS Code) to the hosted server:
```json
{"mcpServers": {"scomp-link": {"url": "https://Euribor512-scomp-link.hf.space/sse"}}}
```

## Links

| | |
|-|-|
| 📦 PyPI | [pypi.org/project/scomp-link](https://pypi.org/project/scomp-link/) |
| 🐙 GitHub | [github.com/GiacomoSaccaggi/scomp_link](https://github.com/GiacomoSaccaggi/scomp_link) |
| 🐳 Docker Hub | [hub.docker.com/r/jack15121/scomp-link](https://hub.docker.com/r/jack15121/scomp-link) |
| 🤗 HF Space | [huggingface.co/spaces/Euribor512/scomp-link](https://huggingface.co/spaces/Euribor512/scomp-link) |
| 🔧 Smithery | [smithery.ai/servers/giacomosaccaggi/scomp-link](https://smithery.ai/servers/giacomosaccaggi/scomp-link) |
| 📖 Docs | [giacomosaccaggi.github.io/scomp_link](https://giacomosaccaggi.github.io/scomp_link/) |

## What's New (v1.2.10)

- **🤗 Hugging Face Space** — Remote MCP server (zero install)
- **🔧 Smithery** — Listed on the MCP registry
- **🐳 Docker Hub** — `docker pull jack15121/scomp-link`
- **Unified CI/CD** — Single workflow for all publishing
- **25 CLI commands** with `--format` and `--plot` flags
- **MCP Server** — 15 tools, 3 resources, 4 prompts
- **Agent Skill** — SKILL.md for Claude/Kiro/Cursor/VS Code
