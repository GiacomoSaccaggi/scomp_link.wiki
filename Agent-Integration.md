# Agent Integration

scomp-link integrates with AI agents in three ways: **Remote MCP** (zero install), **Local MCP** (structured tools), and **Agent Skill** (documentation-based).

---

## 1. Remote MCP Server (zero install)

Connect to the hosted MCP server — no local installation required.

**🔗 Live endpoint:** `https://Euribor512-scomp-link.hf.space/sse`

**🌐 Space:** [huggingface.co/spaces/Euribor512/scomp-link](https://huggingface.co/spaces/Euribor512/scomp-link)

**📦 Smithery:** [smithery.ai/servers/giacomosaccaggi/scomp-link](https://smithery.ai/servers/giacomosaccaggi/scomp-link)

### Claude Desktop / Kiro / Cursor

```json
{
  "mcpServers": {
    "scomp-link": {
      "url": "https://Euribor512-scomp-link.hf.space/sse"
    }
  }
}
```

### VS Code Copilot

Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "scomp-link": {
      "url": "https://Euribor512-scomp-link.hf.space/sse"
    }
  }
}
```

> **Note:** Free tier, shared resources. For heavy workloads use the local MCP server.

---

## 2. Local MCP Server (Structured Tool Calls)

The MCP server exposes **15 tools**, **3 resources**, and **4 prompts** via the Model Context Protocol.

### Install & Start

```bash
pip install scomp-link[mcp]
scomp-link mcp
```

### Claude Desktop

Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:
```json
{
  "mcpServers": {
    "scomp-link": {
      "command": "scomp-link",
      "args": ["mcp"]
    }
  }
}
```

### Kiro

Add to `.kiro/mcp.json`:
```json
{
  "mcpServers": {
    "scomp-link": {
      "command": "scomp-link",
      "args": ["mcp"],
      "env": {}
    }
  }
}
```

### Cursor

Add to Cursor Settings → MCP Servers:
```json
{
  "scomp-link": {
    "command": "scomp-link",
    "args": ["mcp"]
  }
}
```

### VS Code Copilot

Add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "scomp-link": {
      "command": "scomp-link",
      "args": ["mcp"]
    }
  }
}
```

### Docker

```bash
docker run -i jack15121/scomp-link mcp
```

### Available Tools

| Tool | What it does |
|------|-------------|
| `describe_data` | Profile a dataset (columns, types, stats) |
| `train_model` | Train with optional feature engineering + tuning |
| `predict` | Predictions from .scomp artifact |
| `validate_model` | Metrics + HTML report on test data |
| `detect_drift` | PSI + KS test between datasets |
| `detect_anomalies` | IForest + LOF + TabNet + Transformer |
| `check_fairness` | Demographic parity, disparate impact |
| `forecast_series` | ARIMA / Exp. Smoothing |
| `engineer_features` | Interactions, log, target encoding |
| `cluster_data` | KMeans / MeanShift |
| `generate_report` | Interactive HTML report |
| `create_visualization` | Any of 39 chart types |
| `compare_models` | Side-by-side artifact comparison |
| `export_model` | pickle / joblib / ONNX |
| `tune_model` | Hyperparameter optimization |

### Available Resources

| URI | Description |
|-----|-------------|
| `scomp://artifact/{path}` | Inspect a .scomp artifact (model type, metrics, schema) |
| `scomp://data/{path}` | Get schema + sample rows from a dataset |
| `scomp://models` | List all available model types |

### Available Prompts

| Prompt | Use When |
|--------|----------|
| `ml_workflow` | Starting a new ML project |
| `debug_model` | Model has poor performance |
| `monitor_production` | Setting up production monitoring |
| `create_dashboard` | Building an analytical HTML dashboard |

---

## 3. Agent Skill (SKILL.md)

A documentation-based approach — the agent reads the SKILL.md and uses the CLI/API directly. Zero dependencies, works immediately.

### Setup

```bash
# Kiro
cp -r skills/scomp-link ~/.kiro/skills/

# Claude Code
mkdir -p .claude/skills && cp -r skills/scomp-link .claude/skills/

# Cursor
mkdir -p .cursor/skills && cp -r skills/scomp-link .cursor/skills/

# VS Code Copilot
mkdir -p .github/copilot/skills && cp -r skills/scomp-link .github/copilot/skills/
```

### What's Included

```
skills/scomp-link/
├── SKILL.md                    # Main instructions (decision tree, workflows, chart guide)
├── references/
│   ├── cli-reference.md        # All 25 commands with full args
│   ├── visualization-guide.md  # 39 chart types with signatures
│   ├── api-reference.md        # Python API reference
│   └── workflow-patterns.md    # Common patterns + troubleshooting
└── assets/
    ├── pipeline-template.yaml  # YAML config template
    └── mcp-config.json         # MCP config snippet
```

### HuggingFace Skill

Also available as a HuggingFace dataset for direct download:

```bash
# Download the skill
huggingface-cli download Euribor512/scomp-link-skill --repo-type dataset --local-dir ./skills/scomp-link
```

---

## Which to Use?

| | Remote MCP | Local MCP | Cursor Plugin | Skill (SKILL.md) |
|-|------------|-----------|---------------|-------------------|
| Install needed | ❌ None | `pip install scomp-link[mcp]` | One-click | Copy folder |
| Dependencies | Internet | `mcp` package | Cursor | None |
| How it works | Agent calls remote API | Agent calls local functions | Bundled MCP + skill | Agent reads docs, calls CLI |
| Best for | Quick start, demos | Production, reliability | Cursor users | Flexibility, any agent |

**Recommendation**: Use the Cursor Plugin if you use Cursor. Otherwise, start with Remote MCP for zero-effort setup. Switch to Local MCP for production. Add SKILL.md for extra context.

---

## 4. Server Discovery

scomp-link supports the `.well-known/mcp/server-card.json` standard (SEP-1649) for automatic discovery:

```
GET https://Euribor512-scomp-link.hf.space/.well-known/mcp/server-card.json
```

AI clients can probe this endpoint to auto-detect all 15 tools, transport type, and connection URL without manual configuration.

---

## 5. Cursor Marketplace Plugin

Install scomp-link in one click from the Cursor Marketplace:

👉 [cursor.com/marketplace/scomp-link](https://cursor.com/marketplace/scomp-link)

This bundles:
- MCP server (15 tools)
- Agent skill (SKILL.md with CLI reference + visualization guide)

---

## Available On

| Platform | Link |
|----------|------|
| 📦 PyPI | [pypi.org/project/scomp-link](https://pypi.org/project/scomp-link/) |
| 🐙 GitHub | [github.com/GiacomoSaccaggi/scomp_link](https://github.com/GiacomoSaccaggi/scomp_link) |
| 🐳 Docker Hub | [hub.docker.com/r/jack15121/scomp-link](https://hub.docker.com/r/jack15121/scomp-link) |
| 🤗 HF Space | [huggingface.co/spaces/Euribor512/scomp-link](https://huggingface.co/spaces/Euribor512/scomp-link) |
| 🔧 Smithery | [smithery.ai/servers/giacomosaccaggi/scomp-link](https://smithery.ai/servers/giacomosaccaggi/scomp-link) |
| 🖱️ Cursor | [cursor.com/marketplace/scomp-link](https://cursor.com/marketplace/scomp-link) |
