# 豆包工作伙伴（Mark / Tag 数字员工）接入本机与内网

厂商侧有三种官方通道，按「任务在哪执行」区分。权威文档（飞书内部，用 `lark-cli docs +fetch --doc <url> --doc-format markdown` 读；注意 flag 是 `--doc` 不是 `--url`）：

| 文档 | 链接 |
|---|---|
| 新版豆包工作伙伴使用材料（总入口） | https://bytedance.larkoffice.com/wiki/SRIHw3NoIiCeXakbLHFc31znnZc |
| 连接本地 Agent 指南 | https://bytedance.larkoffice.com/wiki/GZdew8MAyirxzrk1k3WcwINPnNh |
| 企业内网接入指南（内测） | https://bytedance.larkoffice.com/docx/AFQVdIYcAonnQYxkrnbcFzTJnTf |
| CLI 安装使用指南 | `DeoldAu0No46QKxcCoxcZUCPnVf` |
| 企业自定义插件配置说明（MCP） | `CLTTdJN3vos34hxTbx3cDeIdnjB` |
| 企业身份认证接入指南 | `GRmfd7HgHoE18axvoDAcfP4PnFh` |

## 1. 内网设备 / 本地 Agent（同一个 CLI：axontag）

axontag 是「豆包工作伙伴 ↔ 本地设备 / 本地 Coding Agent」的连接器。

```bash
# macOS / Linux
curl -fsSL https://ai.feishu.cn/client/install/axontag.sh | bash
# Windows PowerShell
irm 'https://ai.feishu.cn/client/install/axontag.ps1' | iex

axontag start | stop | restart | status | logs
axontag update          # 装完自检版本，脚本会自报「已是最新」
axontag prevent-sleep on|off   # 防休眠（仅 macOS/Win，默认关）
```

- 装完自动起服务并跳浏览器授权；**授权必须设备所有者本人点**，装的时候就已经是系统服务（开机自启）。
- 本地 Agent 方式只认 Claude Code / Codex（能 `claude` / `codex` 正常启动即可）。若先装连接器后装编码工具，会「检测不到」，`axontag restart` 后再连。
- 内网设备方式的定位：**云端规划任务，CLI 在指定机器上执行命令、读写文件**，用的是这台机器已有的账号与内网连通性。
- 平台支持：macOS（Intel / Apple Silicon）、Linux 仅 x86_64、Windows 仅 x64。

### 诊断「装好了对方却看不到设备」

`axontag status` 只证明长连接在线（`长连接: 在线`），不证明对方看得见。要拿设备身份和授权面，读 `axontag logs` 里那条 `device_register` 载荷：

| 字段 | 用途 |
|---|---|
| `device_name`（如 `DXK7JRX7DK (CLI)`） | 下任务时点名用的设备名，只在这里出现，`status` 不打印 |
| `authorized_paths`（如 `["/Users/<user>"]`） | 这台机允许被访问的范围 |
| `multi_user_enabled` | `false` = 仅设备主本人可用，别人看不到 |
| `supported_acp_agents` / `acp_adapter_versions` | 本地能接哪几个编码 Agent（claude / codex） |

设备分三类：公共沙箱（默认，所有人在云端）、**共享的内部设备**（设备主主动共享后所有人可用）、**私有设备**（仅设备主本人，别人看不到）。

共享入口两个，都要设备主本人操作：
1. `https://ai.feishu.cn` 左下角头像 → 设置 → 我的设备 → 选中该设备开启共享；
2. 直接在飞书对话里对 agent 说「把这台设备共享给 X」——文档明确支持非管理员共享、可按人指定。

**未验证**：文档写的共享对象是团队成员，把设备共享给「智能体员工」（数字员工，非人类账号）能不能选到，没实测过。对方回「设备列表是空的」时先补共享，再谈其它。

## 2. 网络代理 + MCP 插件（粒度可控，需 IT）

- 企业 IT 在 AnyCross 控制台建「本地代理服务」集群，授权给本企业的豆包工作伙伴，并在能出网的内网服务器上部署代理。
- 伙伴管理员后台「能力 → 更多 → 访问企业内网」配置：选代理集群 + 填内网域名（支持 `*.example.com`）或 IPv4 CIDR 网段。**只放所需范围，不要放开整段。**
- 插件创建时网络要求选「仅内网可用」；规则未命中或代理不可用 → 直接失败，**不回退公网**。
- 规则要覆盖插件实际访问的完整地址（`https://mcp.crm.example.com/mcp` → 规则里要有该域名）。
- 一个伙伴当前只能绑一个代理集群。

## 3. Webhook / 技能市场

外部系统可经「任务专属 HTTPS 地址」推 JSON 触发自动化任务；插件/技能市场用于装现成能力。这两条是「别人推给我」，不是「访问我的机器」，别混进来当接入方案。

## 4. 公网仓库直读（零授权通道，实测）

内容只要已经在公开 git 仓里，对方不需要任何授权：

- 单文件：`raw.githubusercontent.com/<owner>/<repo>/main/<path>`（实测 200 / 0.39s / 取到的字节数与文件一致）
- 列目录：`api.github.com/repos/<owner>/<repo>/contents/<dir>`（实测 3s 级拿到单目录 38 个文件名；未认证限 60 次/小时）
- 对方走的是本机 https 请求（curl / urllib），没开浏览器也没占云电脑，不需要设备在线。

代价：读的是 push 过的那一版快照；未提交/未推送的改动读不到。给出去之前先盘暴露面（`gh repo view --json visibility` + `contents` 根目录），并把读法约定写成仓库内普通文档（`docs/外部Agent读法.md`），不要用 `AGENTS.md` 这个受保护文件名。
