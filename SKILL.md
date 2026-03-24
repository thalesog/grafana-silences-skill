---
name: grafana-silences
description: Managing Grafana AlertManager silences and listing active alerts. Use this skill whenever the user wants to: list active or silenced alerts, create/update/expire silences, check what's firing, silence a noisy alert or group of alerts, adjust silence matchers, or ask questions like "o que tá disparando?", "silencia isso", "quais alertas estão ativos?", "remove o silêncio de X". Trigger proactively when the user mentions alertas, silêncio, alarmes, firing, AlertManager, or any alert management task.
---

## Setup

Credentials are in `.env` at the project root:
```
GRAFANA_URL=https://...
GRAFANA_TOKEN=...
```

Load with `source .env` before any `curl` call.
Use **Bun** for any scripting (`bun -e "..."`).

API base paths:
```
ALERTS:   $GRAFANA_URL/api/alertmanager/grafana/api/v2/alerts
SILENCES: $GRAFANA_URL/api/alertmanager/grafana/api/v2/silences
```

---

## Listing active alerts

```bash
source .env && curl -s "$GRAFANA_URL/api/alertmanager/grafana/api/v2/alerts\
?filter=alertname%21~%22devec2%7Chmg%7CLogs%22\
&active=true&silenced=false" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" | \
  bun -e "const d = await Bun.stdin.json();
  console.log(JSON.stringify(
    d.map(a => ({
      alertname: a.labels.alertname,
      customer:  a.labels.customer,
      group:     a.labels.group,
      severity:  a.labels.severity,
      startsAt:  a.startsAt,
    })), null, 2))"
```

The filters `alertname!~"devec2|hmg|Logs"` remove known noise alerts. Add
`&filter=group%3D%22ec2%22` or other label filters as needed.

---

## Listing active silences

```bash
source .env && curl -s "$GRAFANA_URL/api/alertmanager/grafana/api/v2/silences" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" | \
  bun -e "const d = await Bun.stdin.json();
  const active = d.filter(s => s.status.state === 'active');
  console.log(JSON.stringify(active.map(s => ({
    id:       s.id,
    matchers: s.matchers,
    comment:  s.comment,
    endsAt:   s.endsAt,
    createdBy: s.createdBy,
  })), null, 2))"
```

---

## Creating a silence

Always ask for **duration** and **reason** if not provided by the user.

```bash
source .env && curl -s -X POST \
  "$GRAFANA_URL/api/alertmanager/grafana/api/v2/silences" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "matchers": [
      { "name": "group",    "value": "ec2",      "isRegex": false, "isEqual": true },
      { "name": "severity", "value": "warning",  "isRegex": false, "isEqual": true },
      { "name": "customer", "value": "Tycoon",   "isRegex": false, "isEqual": true }
    ],
    "startsAt":  "<ISO timestamp now>",
    "endsAt":    "<ISO timestamp>",
    "createdBy": "claude-code",
    "comment":   "<reason>"
  }'
```

### Matcher strategy — most important rule

Think about the **right level of specificity** before creating a silence. The goal is to silence what the user actually wants silenced, nothing more, nothing less:

| Situation | Matchers to use |
|-----------|----------------|
| Noisy category of alerts for one customer | `group=X` + `severity=Y` + `customer=Z` |
| Specific known alert rule (very targeted) | `alertname=X` + `customer=Z` |
| Generic alertname (e.g. DatasourceNoData) | `alertname=X` + `group=Y` + `customer=Z` — always scope with group to avoid silencing unrelated alerts that share the same generic name |
| All warnings for a group across customers | `group=X` + `severity=warning` — only if user explicitly wants this |

**Always include `customer`** unless the user explicitly wants cross-customer silencing. A silence without a customer matcher can accidentally suppress alerts for every client.

**Prefer group+severity over alertname** when dealing with a class of alerts (e.g. all EC2 resource alerts for a customer). This way future alert rules in the same group are covered automatically.

**One silence per customer per group** — avoid creating separate silences for each alertname when they all belong to the same group and customer.

---

## Expiring a silence

```bash
source .env && curl -s -o /dev/null -w "%{http_code}" \
  -X DELETE "$GRAFANA_URL/api/alertmanager/grafana/api/v2/silence/<ID>" \
  -H "Authorization: Bearer $GRAFANA_TOKEN"
```

HTTP 200 = expired successfully.

---

## Updating silences (change matchers or duration)

AlertManager doesn't support PATCH — you must expire and recreate:

1. Fetch current silences, find the ones to change
2. DELETE each old silence
3. POST new silence with updated matchers/endsAt

Always expire first, then create — never leave duplicates active.

---

## Bulk operations

When expiring + recreating multiple silences at once, use Bun inline script to pipeline:

```bash
source .env && curl -s "$GRAFANA_URL/api/alertmanager/grafana/api/v2/silences" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" | \
  bun -e "
const d = await Bun.stdin.json()
const targets = d.filter(s =>
  s.status.state === 'active' &&
  s.createdBy === 'claude-code' &&
  s.matchers.some(m => m.name === 'group' && m.value === 'ec2')
)

// expire
for (const s of targets) {
  await fetch(\`\${process.env.GRAFANA_URL}/api/alertmanager/grafana/api/v2/silence/\${s.id}\`, {
    method: 'DELETE', headers: { Authorization: \`Bearer \${process.env.GRAFANA_TOKEN}\` },
  })
}
console.log(\`Expirados: \${targets.length}\`)
"
```

---

## Known gotchas

- **Array index syntax**: the Infinity datasource uses gjson — write `status.silencedBy.0`, NOT `status.silencedBy[0]`. The bracket notation returns nothing silently.
- **DatasourceNoData / DatasourceError are generic names** — always add `group` matcher, otherwise the silence will match unrelated alerts from different groups that happen to share the name.
- **`silencedBy` field**: on a silenced alert, `status.silencedBy` is an array of silence IDs. Use `status.silencedBy.0` to get the first (and usually only) ID when joining alert data with silence data in Grafana dashboards.
- **Regex matchers**: set `isRegex: true` and use RE2 syntax if you need pattern matching (e.g. `value: "ec2|alb"` with `isRegex: true`).
