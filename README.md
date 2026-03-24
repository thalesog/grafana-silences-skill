# grafana-silences

Claude Code skill for managing Grafana AlertManager silences and listing active alerts.

## Install

```bash
cp -r . ~/.claude/skills/grafana-silences
```

Or clone directly:

```bash
git clone https://github.com/thalesog/grafana-silences-skill ~/.claude/skills/grafana-silences
```

## What it does

- List active alerts (with noise filtering)
- List active silences
- Create silences with the right matcher strategy
- Expire and recreate silences in bulk
- Guides on specificity: when to use `group+severity+customer` vs `alertname+customer`

## Requirements

- `.env` file with `GRAFANA_URL` and `GRAFANA_TOKEN`
- [Bun](https://bun.sh) runtime
- Grafana with AlertManager enabled
