# polyglot-chips

Community & first-party **hot-swappable YAML Web Chip plugin suites** for [Polyglot](https://github.com/polyglot-acp/polyglot-client).

Transform noisy cloud console URLs, observability links, database dashboards, and documentation links in your AI agent chats into **clean inline Web Chips** and **interactive cards with domain-specific quick actions** — loaded and unloaded in batch with zero restart.

![Aliyun Showcase Suite in Polyglot](./assets/aliyun-showcase.png)

> **Icon policy:** Suites in this repository do not bundle proprietary third-party brand SVGs. By default, Polyglot fetches each matched website's **live favicon** at runtime (with automatic parent-domain fallback for subdomains). Users can still attach their own local SVGs via `chip.iconFile` in personal configurations.

---

## Showcase Suites

| Suite | Services | Highlights |
| :--- | :--- | :--- |
| **[Alibaba Cloud (`aliyun`)](./suites/aliyun/README.md)** | **27 plugins** (`PolarDB`, `PolarDB-X`, `DMS`, `DAS`, `DTS`, `RDS`, `Tair/Redis`, `SLS`, `ARMS`, `RocketMQ`, `RocketMQ 5.0 (rmqnext)`, `RabbitMQ`, `Kafka`, `ECS`, `ACK`, `ACR`, `FC`, `MSE`, `OSS`, `SLB/ALB/NLB`, `VPC`, `CDN/ESA`, `RAM`, `Model Studio / Bailian`, `DataWorks / MaxCompute`, `Aliyun Docs`, `Generic Aliyun Fallback`) | Live website favicon resolution (zero bundled proprietary SVGs), clean console & `help.aliyun.com` card styling (Dark + Light), universal `*.aliyun.com` / `*.alibabacloud.com` fallback, SPA hash-route & query extraction, and one-click Agent triage & CLI copy actions |

---

## Quick Install into Polyglot

### Option 1: One-Click Batch Import in Settings (Recommended)
1. Clone or download this repo:
   ```bash
   git clone https://github.com/polyglot-acp/polyglot-chips.git
   ```
2. Open Polyglot → **Settings → Web Chips → Hot-Swappable Style Plugins**.
3. Click **Import Suite** and select `polyglot-chips/suites/aliyun` (or select `polyglot-chips/suites` to import all suites at once).
4. Polyglot imports the `.yaml` plugins automatically into a single collapsible group (`Alibaba Cloud (Aliyun)`) that you can batch-toggle on/off or inspect per service.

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
id: aliyun-polardbx
name: Alibaba Cloud PolarDB-X
suite: aliyun
suiteName: Alibaba Cloud (Aliyun)
enabled: true
priority: 96
extends: none

match:
  domains: [polardbx.console.aliyun.com, drds.console.aliyun.com]
  # Optional: pathPrefix, pathRegex, fragmentRegex (for SPA #/... routes), urlRegex, schemes

chip:
  siteName: Alibaba Cloud PolarDB-X
  badge: PolarDB-X
  # Icons default to the matched website's live favicon (with parent-domain fallback).
  # Optional overrides:
  # faviconHost: aliyun.com         # Fetch live favicon from an explicit host
  # iconFile: icons/custom.svg      # User-supplied local .svg (do not commit proprietary third-party icons)
  # preserveIconColors: false       # Set true for multicolor SVGs
  labelTemplate: "{fseg3} · {q:region}"
  style: outlined                   # pure | gradient | tinted | outlined
  borderRadius: 4
  paddingX: 7
  paddingY: 2.5
  light:
    background: "#FFFFFF"
    textColor: "#181818"
    borderColor: "#D7D8D9"
    iconColor: "#FF6A00"
  dark:
    background: "#1B1F27"
    textColor: "#F2F4F7"
    borderColor: "#313745"
    iconColor: "#FF6A00"

card:
  borderRadius: 6
  borderWidth: 1
  accentShape: topBar               # none | topBar | leftRail
  accentColors: ["#FF6A00"]
  accentThickness: 2
  primaryButtonBackground: "#1366EC"
  primaryButtonText: "#FFFFFF"
  buttonRadius: 3
  openButtonLabel: Open PolarDB-X

replaceBuiltInButtons: true
buttons:
  - id: polardbx_dms
    label: DMS SQL
    icon: code
    action: openUrl                 # openUrl | copyText | askAgent
    url: "https://dms.aliyun.com/"
    style: secondary
  - id: polardbx_sharding_audit
    label: Analyze Sharding
    icon: sparkle
    action: askAgent
    prompt: "Analyze sharding keys and CN/DN hotspots for {url} ({fseg3})."
    style: tonal
```

### Supported Template Tokens
- **URL parts:** `{url}`, `{origin}`, `{scheme}`, `{host}`, `{path}`, `{query}`, `{fragment}`, `{site}`, `{title}`, `{slug}`, `{last}`
- **Path segments:** `{seg1}` .. `{seg5}`
- **SPA hash-route segments (`#/a/b/c`):** `{fseg1}` .. `{fseg5}`
- **Query parameters (URI or `#fragment?k=v`):** `{q:region}`, `{q:regionId}`, `{q:instanceId}`, `{q:ticketId}`, etc.
- **Regex capture groups (`pathRegex` / `fragmentRegex` / `urlRegex`):** `{g1}` .. `{g5}`

---

## Contributing a New Suite
1. Create a folder under `suites/<suite-id>/` with a `README.md` and one `.yaml` plugin per service/domain.
2. Give every plugin in the suite the same `suite: <suite-id>` and `suiteName: <Display Name>`.
3. Set specific service cards to `priority: 95..98` and any wildcard suite fallback (like `*.console.<cloud>.com`) to `priority: 80..85`.
4. **Do not commit copyrighted third-party brand logos or proprietary product icon files.** Rely on Polyglot's built-in live website favicon fetching (`faviconHost` is optional), or use original/MIT-licensed generic iconography.
5. Open a Pull Request!

---

## License & Trademarks

- The YAML plugin suites and documentation in this repository are licensed under the [MIT License](LICENSE).
- All third-party product names, service names, and trademarks (including Alibaba Cloud and Aliyun) belong to their respective owners and are used solely for nominative identification of target web URLs. This repository is an independent community project with no affiliation with or endorsement by Alibaba Cloud or any other referenced vendor.
