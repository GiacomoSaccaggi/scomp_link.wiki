# Agent Integration

scomp-link integrates with AI agents in two complementary ways.

## 1. MCP Server (Structured Tool Calls)

The MCP server exposes **15 tools**, **3 resources**, and **4 prompts** via the Model Context Protocol — the standard for connecting AI agents to external tools.

### Install & Start

```bash
pip install scomp-link[mcp]
scomp-link mcp
```

### Configure Your Agent

**Claude Desktop** — `~/Library/Application Support/Claude/claude_desktop_config.json`:
```json
{"mcpServers": {"scomp-link": {"command": "scomp-link", "args": ["mcp"]}}}
```

**Kiro** — `.kiro/mcp.json`:
```json
{"mcpServers": {"scomp-link": {"command": "scomp-link", "args": ["mcp"]}}}
```

**Cursor** — Settings → MCP Servers:
```json
{"scomp-link": {"command": "scomp-link", "args": ["mcp"]}}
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

### Available Prompts

| Prompt | Use When |
|--------|----------|
| `ml_workflow` | Starting a new ML project |
| `debug_model` | Model has poor performance |
| `monitor_production` | Setting up production monitoring |
| `create_dashboard` | Building an analytical HTML dashboard |

---

## 2. Agent Skill (SKILL.md)

A documentation-based approach — the agent reads the SKILL.md and uses the CLI/API directly. Zero dependencies, works immediately.

### Setup

```bash
# Kiro
cp -r skills/scomp-link ~/.kiro/skills/

# Claude Code
cp -r skills/scomp-link .claude/skills/

# Cursor
cp -r skills/scomp-link .cursor/skills/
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

---

## Which to Use?

| | SKILL.md | MCP Server |
|-|----------|------------|
| Setup | Copy folder | pip install + config |
| Dependencies | None | `mcp` package |
| How it works | Agent reads docs, calls CLI | Agent calls typed functions |
| Best for | Quick start, flexibility | Production, determinism |

**Recommendation**: Use both. SKILL.md for context/documentation, MCP for reliable execution.
