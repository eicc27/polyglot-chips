# polyglot-chips

Community & first-party **hot-swappable YAML Web Chip plugin suites** for [Polyglot](https://github.com/eicc27/polyglot).

Transform noisy cloud console URLs, observability links, database dashboards, and documentation links in your AI agent chats into **compact, color-coded inline Web Chips** and **interactive cards with domain-specific quick actions** — loaded and unloaded in batch with zero restart.

![Aliyun Showcase Suite in Polyglot](./assets/aliyun-showcase.png)

---

## Showcase Suites

| Suite | Services | Highlights |
| :--- | :--- | :--- |
| **[Alibaba Cloud (`aliyun`)](./suites/aliyun/README.md)** | **12 plugins** (`SLS`, `ARMS`, `RocketMQ`, `PolarDB`, `RDS`, `Tair/Redis`, `ECS`, `OSS`, `ACK`, `FC`, `Aliyun Docs`, `General Console`) | Service-specific pure & gradient cards, SPA hash-route & query extraction (`region`, `project`, `logstore`, `clusterId`, `instanceId`), and one-click Agent troubleshooting & CLI copy actions |

---

## Quick Install into Polyglot

### Option 1: One-Click Batch Import in Settings (Recommended)
1. Clone or download this repo:
   ```bash
   git clone https://github.com/eicc27/polyglot-chips.git
   ```
2. Open Polyglot → **Settings → Web Chips → Hot-Swappable Style Plugins**.
3. Click **Import Suite** and select `polyglot-chips/suites/aliyun` (or select `polyglot-chips/suites` to import all suites at once).
4. The entire suite hot-loads immediately as a single collapsible group (`Alibaba Cloud (Aliyun)`) that you can batch-toggle on/off or inspect per service.

### Option 2: Direct Copy / Symlink into Polyglot's Plugins Directory
Copy any suite folder straight into Polyglot's watched `web_chip_plugins/` folder:
- **Windows:** `%APPDATA%\Polyglot\web_chip_plugins\`
- **macOS:** `~/Library/Application Support/Polyglot/web_chip_plugins/`
- **Linux:** `~/.config/polyglot/web_chip_plugins/`

Polyglot watches `web_chip_plugins/` recursively and hot-reloads changes automatically.

---

## YAML Plugin Schema Quick Reference

Every plugin is a standalone `.yaml` file. Files sharing a `suite:` ID (or placed inside the same subfolder) are automatically grouped for batch enable/disable/delete in Polyglot Settings.

```yaml
id: aliyun-sls
name: Aliyun SLS (Simple Log Service)
suite: aliyun
suiteName: Alibaba Cloud (Aliyun)
enabled: true
priority: 96
extends: none

match:
  domains: [sls.console.aliyun.com, sls4service.console.aliyun.com]
  pathRegex: "^/lognext/project/([^/]+)/logsearch/([^/?#]+)"
  # Optional: pathPrefix, fragmentRegex (for SPA #/... routes), urlRegex, schemes

chip:
  siteName: Aliyun SLS
  badge: SLS
  labelTemplate: "{g1}/{g2} · {q:region}"
  style: gradient         # pure | gradient | tinted | outlined
  gradient:
    colors: ["#0284C7", "#0EA5E9", "#06B6D4"]
    angle: 135
  textColor: "#FFFFFF"
  borderRadius: 6
  paddingX: 8
  paddingY: 2.5

card:
  borderRadius: 12
  borderWidth: 1.25
  headerGradient:
    colors: ["#0369A1", "#0284C7"]
    angle: 120
  headerText: "#FFFFFF"
  accentShape: topBar     # none | topBar | leftRail
  buttonRadius: 7
  openButtonLabel: Open SLS

replaceBuiltInButtons: true
buttons:
  - id: sls_ask_errors
    label: Analyze Logs
    icon: sparkle
    action: askAgent      # openUrl | copyText | askAgent
    prompt: "Help me write an SLS query to diagnose errors in project {g1} / logstore {g2} ({url})."
    style: gradient
    gradient: ["#0284C7", "#06B6D4"]
```

### Supported Template Tokens
- **URL parts:** `{url}`, `{origin}`, `{scheme}`, `{host}`, `{path}`, `{query}`, `{fragment}`, `{site}`, `{title}`, `{slug}`, `{last}`
- **Path segments:** `{seg1}` .. `{seg5}`
- **SPA hash-route segments (`#/a/b/c`):** `{fseg1}` .. `{fseg5}`
- **Query parameters (URI or `#fragment?k=v`):** `{q:region}`, `{q:regionId}`, `{q:instanceId}`, etc.
- **Regex capture groups (`pathRegex` / `fragmentRegex` / `urlRegex`):** `{g1}` .. `{g5}`

---

## Contributing a New Suite
1. Create a folder under `suites/<suite-id>/` with a `README.md` and one `.yaml` plugin per service/domain.
2. Give every plugin in the suite the same `suite: <suite-id>` and `suiteName: <Display Name>`.
3. Set specific service cards to `priority: 95..98` and any wildcard suite fallback (like `*.console.<cloud>.com`) to `priority: 80..85`.
4. Open a Pull Request!
