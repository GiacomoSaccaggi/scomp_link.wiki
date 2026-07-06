# FAQ & Troubleshooting

## Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ValueError: could not convert string to float` | Categorical columns in numeric model | Use `--engineer` flag or engineer features first |
| `FileNotFoundError: artifact not found` | Wrong .scomp path | Use absolute paths |
| `ImportError: torch required` | Missing NLP deps | Already included in pip install |
| `ArrowInvalid: 1-dimensional array` | Image arrays in preprocessing | Fixed in v1.2.0 |
| `WeasyPrint: cannot load gobject` | System libs for PDF | Use `save_pdf()` (Playwright) |
| `ModuleNotFoundError: click` | spaCy transitive dep | `pip install click` |

## FAQ

**Q: How do I choose between `run` and `tune`?**
- `run` — quick training with auto-selected model and default params
- `tune` — Bayesian optimization for best hyperparameters (slower but better)

**Q: What's the difference between `quality` and `describe`?**
- `describe` — fast, text output (1 row per column)
- `quality` — full HTML report with missing analysis, duplicates, correlations

**Q: Can I use scomp-link without the CLI?**
Yes, everything is available as Python API. See the Python API page.

**Q: How do I serve a model in production?**
```bash
scomp-link serve --artifact model.scomp --port 8080
```
This starts a Flask server. For production, put it behind gunicorn/nginx.

**Q: What chart types are available?**
39 total across 3 engines. See Visualization Guide.

**Q: Does it work with AI agents?**
Yes — via MCP server (15 tools) or Agent Skill (SKILL.md). See Agent Integration.
