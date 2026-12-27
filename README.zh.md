# MCP Station

[![npm](https://img.shields.io/npm/v/dsh-mcp-station)](https://www.npmjs.com/package/dsh-mcp-station)
[![license](https://img.shields.io/npm/l/dsh-mcp-station)](LICENSE)
[![CI](https://github.com/WilShi/dsh-mcp-station/actions/workflows/ci.yml/badge.svg)](https://github.com/WilShi/dsh-mcp-station/actions/workflows/ci.yml)

> DSH 的 MCP 应用商店：精选目录、一键安装、连通性检测、浏览器自动化预设。

![应用商店](docs/screenshots/store.png)

MCP Station 是 DeepSeek Harness（DSH）的 MCP 管理插件。它解决三个具体问题：

1. **找不到、配不对**：市面上的 MCP 管理器大多只做 CRUD，安装 Playwright 这类服务器仍要手写 JSON、自己踩浏览器版本坑。MCP Station 内置精选目录，一键写配置、连上、跑通冒烟测试。
2. **市场太慢**：官方插件市场的索引走 jsDelivr，国内经常 15-25 秒甚至超时。MCP Station 的目录随插件打包，离线可用，不依赖任何远程索引。
3. **装完不知道好不好**：每一项都能「测试连接」，列出工具数量、延迟和错误原因；Playwright 预设会自动检测本机 Chrome 并补上 --browser chrome。

## 0.4.0 新增

- **支持 DSH 0.4.0-rc.1**：新增 `engines.dsh: ">=0.2.1-rc.5 <0.5.0-0"`，0.4 下无需豁免即可通过兼容门禁。在隔离的 0.4.0-rc.1 web profile（`desktop040`）实测：`pluginManager/listPlugins` 中 `dsh-mcp-station`、`mcp-station-playwright`、`mcp-station-tavily` 三行均为 enabled + active；`pluginManager/listVersionExemptions` 无豁免条目；启动日志没有本插件的 skip/disable 行。
- **0.4 实测**：带登录 cookie 的 `/mcp-station/api/{status,catalog,servers,doctor,sources,settings}` 均返回 200（无 cookie 401）；应用商店 / 已安装 / 设置抽屉与 设置 → MCP Station 嵌入页正常渲染，console 无错误；用本地 stdio MCP 服务器跑通 安装 → 测试连接 → 停用 → 更新 → 删除 全链路，受管 `@deepseek-ai/dsh-mcp-client` 行热重载后保持 active。
- **无需改运行时 API**：0.4 仍保留 `webServer.register` 前缀路由、`sidebar.footer.action` 与 `settings.section` 两个 slot、locale 服务，以及 mcp-client 行的 `serverName`/`transport`/`command`/`args`/`env`/`url`/`headers` 字段。dev 类型依赖升到 `0.4.0-rc.1`。

## 0.3.0 新增

- **支持 DSH 0.3.0-rc.2**（同时保持 0.2.2-rc.5 兼容）：新增 `engines.dsh: ">=0.2.1-rc.5 <0.4.0-0"`，0.3 下无需豁免即可通过兼容门禁。在隔离的 0.3.0-rc.2 web profile 实测：bundle 在 `pluginManager/listPlugins` 中 active；带登录 cookie 的 `/mcp-station/api/servers` 返回 200（无 cookie 401，符合 0.3 默认鉴权）；两条受管 `@deepseek-ai/dsh-mcp-client` 行 active；应用商店 / 已安装 / 设置 UI 正常渲染，console 无错误。
- **受管 MCP 客户端版本**：两条 patch 行使用 `@deepseek-ai/dsh-mcp-client`。DSH 0.3.0-rc.2 请搭配 `0.3.0-rc.2`（`0.2.2-rc.5` 会被 0.3 兼容门禁判为不兼容并禁用该行）；行配置其余字段不变。

## 0.2.1 修复

- 从官方 MCP 注册表安装条目时，按注册表原始 name 查找预设。

## 0.2.0 新增

- **市场聚合**：商店直接浏览所有已配置市场源（精选 + MCP 官方注册表 + 自定义源），搜索、来源筛选、加载更多、一键安装，不用再去别处查 MCP。
- **默认目录扩容**：26 个热门精选预设（浏览器、搜索、开发、数据、记忆、效率），并接入官方 MCP 注册表实时检索。
- **自定义市场源**：URL + 名称/语言/headers，支持启停、刷新、删除；单个源失败不影响其它源。
- **显示语言**：跟随 DSH / 中文 / English，目录文案缺失自动回退。

## 0.1.1 新增

- **自定义 MCP 服务器**：stdio（command/args/env）或 HTTP（url/headers），带表单校验与测试。
- **从 JSON 导入**：粘贴 Claude / Cursor 的 mcpServers 配置或 servers 数组，一次导入；非法/重名项逐条跳过并给原因。
- **安装后自动测试**：装完立即 initialize + tools/list，状态、工具数、错误直接显示；设置页可关闭。

## 功能
## 界面截图

| 市场 | 已安装 | 设置 |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/store.png" width="420" alt="聚合式 MCP 市场" /> | <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/installed.png" width="420" alt="已安装服务器" /> | <img src="https://raw.githubusercontent.com/WilShi/dsh-mcp-station/main/docs/screenshots/settings.png" width="420" alt="市场源与显示语言设置" /> |

*市场：26 个精选预设 + 官方 MCP 注册表 + 自定义源；已安装：逐服务器测试与工具数；设置：显示语言与市场源管理。*


- **精选应用商店**：浏览器、搜索、开发、数据、记忆、效率分类；中英文说明与风险标签。
- **一键安装**：自动写入当前 profile 的 cordis.patch.yml 受管块，DSH HMR 热加载，几秒内工具可用。
- **连通性检测**：initialize + tools/list，显示工具数、延迟、错误；Playwright 首次测试会自动下载服务器（npm 缓存指向 DSH Home）。
- **浏览器预设**：自动检测 Chrome/Chromium，自动加 --browser chrome，避开 Playwright 自带 Chromium 版本缺失。
- **安全管理**：风险分级、密钥脱敏、env 引用不落盘；受管块之外的 MCP 行只读，绝不改动；写入前 YAML 校验 + 原子替换 + 3 份备份。
- **环境体检**：profile、patch 路径、DSH 版本、Chrome、Playwright 缓存一页看清。

## 安装

桌面端：设置 → 插件 → Add plugin / 添加插件 → 输入 dsh-mcp-station → 安装 → 重启/刷新。

命令行：

    dsh plugin --profile web add dsh-mcp-station

装好后左侧栏出现「MCP Station」入口，设置页也有同名分区。

## 使用

1. 打开 MCP Station → 应用商店。
2. 选 Playwright 浏览器 → 安装（默认已带入 --browser chrome）。
3. 在「已安装」里点「测试连接」。首次会下载 @playwright/mcp，约 30 秒；之后看到 Connected 与 25 个工具。
4. 回到会话，让 Agent 打开一个网页试试。

![已安装](docs/screenshots/installed.png)

## 预设（26 个，均已实测；下表为最常用的 9 个）

| 预设 | 传输 | 说明 |
| --- | --- | --- |
| Playwright 浏览器 | stdio | Microsoft 官方 Playwright MCP，真实浏览器操作 |
| Chrome DevTools | stdio | 前端调试、网络、控制台、性能 Trace |
| 文件系统 | stdio | MCP 官方 Filesystem，按目录授权 |
| 知识图谱记忆 | stdio | MCP 官方 Memory，本地 JSONL |
| GitHub | stdio | 需要环境变量 GITHUB_PERSONAL_ACCESS_TOKEN |
| Context7 文档 | stdio | 最新库文档，无需 key |
| Tavily 搜索 | streamable-http | 需要 Tavily API key |
| 顺序思考 | stdio | sequential-thinking，拆解复杂问题 |
| Everything 参考服 | stdio | MCP 官方 everything，用来自检客户端能力 |

新增：Notion、Slack、Linear、GitLab、Postgres、SQLite、Kubernetes、Sentry、Git、MongoDB、Supabase、Excel、Brave Search、Exa、Firecrawl、DuckDuckGo、Apify。目录随插件打包在 data/catalog.json；逐项验证证据见 docs/presets.md；官方注册表条目由市场页实时检索。

## 安全

- 浏览器类 MCP 会继承你已登录的网页状态；敏感站点请用独立浏览器 profile。
- 桌面自动化类能力请只给可信 Agent；MCP Station 会标注风险级别与原因。
- env 值写 env:NAME 时只写入 !!js process.env.NAME，密钥不落盘；secret 输入不回显。
- 受管块之外的 MCP 配置只读展示，不会被修改。

## 更新日志

- **0.4.0**：适配 DSH 0.4.0-rc.1（`engines.dsh: ">=0.2.1-rc.5 <0.5.0-0"`、0.4 隔离环境实测）；保持 0.3 / 0.2.2 兼容；dev 类型依赖升至 0.4.0-rc.1。
- **0.3.0**：适配 DSH 0.3.0-rc.2（`engines.dsh` 声明、0.3 隔离环境实测）；保持 0.2.2-rc.5 兼容；补充受管 mcp-client 版本搭配说明。
- **0.2.1**：修复从官方注册表安装条目时按注册表原名查找失败的问题。
- **0.2.0**：市场源聚合与搜索、MCP 官方注册表、26 个精选预设、自定义市场源、显示语言选择、版本号修复。


- **0.1.1**：自定义服务器（stdio/HTTP + headers）、Claude/Cursor JSON 导入、安装后自动测试。
- **0.1.0**：首个 MVP，9 个精选预设、一键安装、连通性检测、Playwright 预设、环境体检。

## 兼容性

- DSH 0.4.0-rc.1（实测）以及 0.3.0-rc.2 / 0.2.2-rc.5（此前版本验证，web / desktop profile）。本包声明 `engines.dsh: ">=0.2.1-rc.5 <0.5.0-0"`。
- 受管 `@deepseek-ai/dsh-mcp-client` 行：与宿主同一 DSH 版本线（DSH 0.4.0-rc.1 搭 0.4.0-rc.1，0.3.0-rc.2 搭 0.3.0-rc.2，0.2.2-rc.5 搭 0.2.2-rc.5）。残留其他版本线副本会被兼容门禁判为不兼容并禁用该行。
- Node.js 22.19+ 或 24+（DSH 0.4.0-rc.1 本身需要 Node 24.22.3+）。
- macOS / Windows / Linux；Chrome 检测覆盖常见安装路径。

## 开发

    npm install
    npm run typecheck
    npm test
    npm run build

构建产物：lib/index.js（宿主）、lib/client.js（浏览器客户端）、data/catalog.json（目录）。E2E：bash e2e/run.sh。

## License

MIT © 2026 WilShi
