# MCP Station

[![npm](https://img.shields.io/npm/v/dsh-mcp-station)](https://www.npmjs.com/package/dsh-mcp-station)
[![license](https://img.shields.io/npm/l/dsh-mcp-station)](LICENSE)
[![CI](https://github.com/WilShi/dsh-mcp-station/actions/workflows/ci.yml/badge.svg)](https://github.com/WilShi/dsh-mcp-station/actions/workflows/ci.yml)

> The MCP app store for DeepSeek Harness: curated catalog, one-click install, health checks and browser presets.

![Store](docs/screenshots/store.png)

MCP Station solves three concrete problems for DSH users:

1. **Find it and configure it**: most MCP managers are CRUD panels; installing Playwright still means hand-writing JSON and fighting Chromium revisions. MCP Station ships a curated catalog, writes the config, connects, and runs a smoke check.
2. **Slow markets**: the default market index goes through jsDelivr and often takes 15-25s or times out in mainland China. The MCP Station catalog is bundled with the plugin and works offline.
3. **Did it actually work?**: every entry can be tested (initialize + tools/list) with tool count, latency and error details. The Playwright preset detects local Chrome and adds --browser chrome for you.

## What's new in 0.4.0

- **DSH 0.4.0-rc.1 support**: the package declares `engines.dsh: ">=0.2.1-rc.5 <0.5.0-0"`, so 0.4 accepts the bundle without an exemption. In an isolated 0.4.0-rc.1 web profile (`desktop040`), `pluginManager/listPlugins` reports all three rows enabled and active: `dsh-mcp-station`, `mcp-station-playwright` and `mcp-station-tavily`; `pluginManager/listVersionExemptions` lists no exemptions; and the startup log has no skip/disable lines for this plugin.
- **Verified on 0.4**: `/mcp-station/api/{status,catalog,servers,doctor,sources,settings}` return 200 with the session cookie (401 without); the Store / Installed / Settings drawer and the Settings → MCP Station section render with zero console errors; and a live install → test → toggle → update → delete cycle against a local stdio MCP server hot-reloads the managed `@deepseek-ai/dsh-mcp-client` row and keeps it active.
- **No runtime API changes needed**: 0.4 keeps the `webServer.register` prefix route, the `sidebar.footer.action` and `settings.section` slots, the locale service, and the mcp-client row fields (`serverName`, `transport`, `command`, `args`, `env`, `url`, `headers`). Dev type dependencies now track `0.4.0-rc.1`.

## What's new in 0.3.0

- **DSH 0.3.0-rc.2 support** (0.2.2-rc.5 is still compatible): the package now declares `engines.dsh: ">=0.2.1-rc.5 <0.4.0-0"`, so 0.3 accepts the bundle without an exemption. On an isolated 0.3.0-rc.2 web profile the bundle is active in `pluginManager/listPlugins`; `/mcp-station/api/servers` returns 200 with the session cookie (401 without, as 0.3 requires); the managed `@deepseek-ai/dsh-mcp-client` rows are active; and the Store / Installed / Settings UI renders with zero console errors.
- **Managed MCP client version**: the two patch rows use `@deepseek-ai/dsh-mcp-client`. Use `0.3.0-rc.2` with DSH 0.3.0-rc.2 (`0.2.2-rc.5` is rejected by the 0.3 compatibility gate and its rows are disabled). The row configuration is otherwise unchanged.

## What's new in 0.2.1

- Fix install from the official MCP Registry: presets are resolved with the original registry name.

## What's new in 0.2.0

- **Aggregated market**: browse every configured market source (picks, the official MCP Registry, and custom sources) with search, source filters, load-more and one-click install.
- **Bigger default catalog**: 26 popular curated presets plus live official-registry search.
- **Custom market sources**: add a JSON source URL with optional name/language/headers; enable, refresh, delete; one bad source never blocks the others.
- **Display language**: follow DSH, Chinese, or English, with automatic fallback.

## What's new in 0.1.1

- **Custom MCP servers**: stdio (command/args/env) or HTTP (url/headers), with validation and a test button.
- **Import JSON**: paste Claude / Cursor mcpServers configs or a servers array; invalid or duplicate entries are skipped with reasons.
- **Auto-test after install**: initialize + tools/list immediately, showing status, tool count and errors; can be disabled in Settings.

## Features
## Screenshots

| Market | Installed | Settings |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/store.png" width="420" alt="Aggregated MCP market" /> | <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/installed.png" width="420" alt="Installed servers" /> | <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/settings.png" width="420" alt="Market sources and language settings" /> |

*Market: 26 curated presets + the official MCP Registry + custom sources. Installed: per-server test and tool counts. Settings: display language and market sources.*


- Curated store: browser, search, dev, data, memory and productivity categories, bilingual copy and risk labels.
- One-click install: writes a managed block into the active profile cordis.patch.yml; DSH HMR loads it in seconds.
- Connectivity test with tool count, latency and errors; Playwright’s first test downloads the server into the npm cache under DSH Home.
- Browser preset that detects Chrome/Chromium and avoids missing bundled Chromium revisions.
- Safety: risk levels, secret redaction, env references that never persist secrets, read-only external rows, YAML validation + atomic replace + 3 backups.
- Environment doctor: profile, patch path, DSH version, Chrome, Playwright cache.

## Install

Desktop: Settings → Plugins → Add plugin → enter dsh-mcp-station → Install → restart/refresh.

CLI:

    dsh plugin --profile web add dsh-mcp-station

## Usage

1. Open MCP Station → Store.
2. Pick Playwright Browser → Install (already carries --browser chrome).
3. In Installed, click Test connection. The first run downloads @playwright/mcp (~30s); then you should see Connected and 25 tools.
4. Go back to the conversation and ask the agent to open a page.

![Installed](docs/screenshots/installed.png)

## Presets (26, verified; the table below lists the nine most used)

Playwright Browser, Chrome DevTools, Filesystem, Memory, GitHub (needs GITHUB_PERSONAL_ACCESS_TOKEN), Context7, Tavily (needs API key), Sequential Thinking, Everything.

Also included: Notion, Slack, Linear, GitLab, Postgres, SQLite, Kubernetes, Sentry, Git, MongoDB, Supabase, Excel, Brave Search, Exa, Firecrawl, DuckDuckGo and Apify. See data/catalog.json and docs/presets.md for verification evidence; official-registry entries are searched live from the Market tab.

## Compatibility

- DSH 0.4.0-rc.1 (verified) plus 0.3.0-rc.2 and 0.2.2-rc.5 (earlier releases; web / desktop profiles). The bundle declares `engines.dsh: ">=0.2.1-rc.5 <0.5.0-0"`.
- Managed `@deepseek-ai/dsh-mcp-client` rows: use the same DSH line (0.4.0-rc.1 for DSH 0.4.0-rc.1, 0.3.0-rc.2 for 0.3.0-rc.2, 0.2.2-rc.5 for 0.2.2-rc.5). A leftover copy from another DSH line is rejected by the compatibility gate and its rows are disabled.
- Node.js 22.19+ or 24+ for this package; DSH 0.4.0-rc.1 itself needs Node 24.22.3+.
- macOS / Windows / Linux.

## Development

    npm install
    npm run typecheck
    npm test
    npm run build

E2E: bash e2e/run.sh.

## License

MIT © 2026 WilShi
