---
name: obsidian-vault-admin
description: Use when syncing/migrating/auditing the Obsidian dual-vault or debugging a plugin.
platforms: [macos, linux, windows]
---

# Obsidian Vault Admin

Filesystem-first administration of Obsidian vaults: syncing the dual-vault setup,
auditing drift / broken wikilinks between the two, and diagnosing community plugins.
Complements the bundled `obsidian` skill (which covers note CRUD) — use THIS one for
sync, drift audits, and plugin troubleshooting.

## When to Use

- User asks to sync the Obsidian vaults, or reports one vault is missing/out-of-date.
- Someone (user or another Agent) asks **which files differ** between the two vaults,
  whether their mirror edits survived, or how many broken links there really are.
- Another Agent wants write access to the vault and you need a coordination gate.
- A community plugin is "not working": command not found, view won't open, starry graph
  missing, or plugin settings not applying.

## Dual-vault setup

This user runs TWO vaults:

| Vault | Path | Role |
|---|---|---|
| Obsidian Vault | `~/Documents/Obsidian Vault/` | git 主库 → GitHub `obsidian-project-hub`. Primary; write here. |
| My Great Vault | `~/Documents/My Great Vault/` | cloud mirror (read by phone / other devices). |

**Every edit to the primary vault MUST be synced to the mirror.** A past session only
knew one vault and the two drifted for weeks. After writing notes, run:

```bash
rsync -a --exclude='.git' --exclude='.gitignore' --exclude='.obsidian' \
  "$HOME/Documents/Obsidian Vault/" "$HOME/Documents/My Great Vault/"
```

- `.obsidian` is intentionally excluded so the two vaults' settings/plugins don't fight.
  Consequence: **plugin config changes (e.g. Galaxy View style) do NOT auto-sync** — copy
  the specific file over manually when the user wants them matched.
- `rsync` without `--delete` preserves mirror-only files; `diff` the two trees to catch drift.
- **改名 / 撤稿（主库里是“移动”）后镜像会留旧副本**：`rsync -a` 是增量复制，移动在镜像里表现为“新增一个路径”，旧路径的文件不会消失——手机上仍然能看到已撤内容，等于撤稿没撤。处理：移进 `_dropped/` 或改名后，显式 `rm` 镜像里的旧路径（受控子目录如 `_draft/` 可跑带 `--delete` 的 rsync），再 `diff -r` 两库对应目录确认一致。实测：原 07 撤稿后镜像 `_draft/` 仍留着同名旧稿，只有 `_dropped/` 是对的。

### 同步方向单向：主库 → 镜像

镜像里写的东西一律算草稿，回迁前不进主库。原因：从主库 rsync 过去时，**共享文件里在镜像做的编辑会被静默覆盖**（不带 `--delete` 时只有「镜像独有」文件能活下来）。所以当有人说"我在镜像改了某个文件"时，先怀疑已被覆盖 —— 证据看下面审计的 `content_diff`：共享文件字节级 0 差异 + `main_only=0` ⇒ 他的改动已经没了。

### 回迁（镜像草稿 → 主库）——仅在用户明确点头后做

镜像独有文件默认当草稿。用户（不是另一个 Agent）拍板要并入后，按这个顺序，6 步都别省：

1. **先跑审计**：`content_diff` 必须是 0。0 差异才证明「镜像里改过的共享文件都已被 rsync 覆盖、回迁只是纯新增」，否则回迁就是把旧版本写回去。
2. **`cp -a` 而不是 `mv`**：保留目录结构与 mtime（`cp -a "$M/builders" "$V/"`）。镜像要留着，它还是手机/其他设备的读取副本。
3. **index.md 一起改**（SCHEMA 要求）：新增文件必须进对应分类；顺手更新 frontmatter `updated` 和头部 `Total pages: N concepts + N project + N builders + 3 meta`。补分类时按主题分组、每页写一句话描述，不要只堆 `[[文件名]]`。
4. **log.md 追加一条**：触发（谁在哪天定的）→ 清单（每个文件一句话）→ 两库数字前后对比 → 后续待办（谁负责哪一步）。决策若推翻了 Agent 的建议，明写「此前建议 X，未采纳」。
5. **只验这次新增文件的 wikilink**（`scripts/vault-integrity-check.py --files …`），别把整库历史断链算进本次账。给用户报「新增 0 断链」比「全库仍 15 条」有用。
6. **commit 后 rsync 主库→镜像**，`diff -rq` 应为空 —— 回迁后两库文件集必须一致，这是对方能独立验证的唯一证据。

commit message 要写清：**谁定的、几个文件、逐项清单、哪个版本没动、后续谁负责**。一次 commit 只做一次回迁，别把不相干的改动混进来。

**Pitfall：同一主题两版并存时**。常见形态是两个不同文件名（`主题36-AI 落地的三条路径` vs `主题36-AI 落地的三个闭环`），各带一套图。回迁时只搬用户点名的那个，另一版**一个字节不动**，在 index.md 里并列标注「待合并，合并后只留一个文件」。**不要**替它改名、合并或挪进 `_staging/` —— 另一个 Agent 正在起草合并稿，改名会直接打断它的引用。

## 双库审计（回答"到底差哪些文件"）

别手工 `ls` / 肉眼 diff，跑 `scripts/dual-vault-audit.py`：

```bash
python3 ~/.hermes/skills/note-taking/obsidian-vault-admin/scripts/dual-vault-audit.py \
  "$HOME/Documents/Obsidian Vault" "$HOME/Documents/My Great Vault"
```

写完/回迁完再跑一次 `scripts/vault-integrity-check.py <vault>`：扫 `read_file` 行号前缀污染（`--fix-corruption` 可批修，先 `--dry-run`），并用 `--files` 只验本次新增文件的 wikilink，避免把历史断链混进本次回执。

三张表就是回迁决策的全部依据：

| 指标 | 含义 | 决策含义 |
|---|---|---|
| `main_only` | 只在主库 | 镜像缺 → 一次 rsync 补上 |
| `mirror_only` | 只在镜像 | 草稿，要决定是否回迁 |
| `content_diff` | 同路径、字节不同 | 看 mtime 判谁新，冲突源头 |
| broken links | 拆「可修」/「真缺」 | 见下 |

两个必查的坑（都会让断链数虚高，报出去会被对方当场推翻）：

1. **图片嵌入不是断链**。`![[assets/blueprint/p1-overview.png]]` 指向非 md 文件，只扫 `.md` 的检查器会误判。先 `find <vault>/assets -type f` 确认图真实存在再剔除。实测：一份 19 条的"断链"清单，剔掉存在的 png 和 `[[filename]]` 这类文档示例后，真实是 15 条。
2. **必须分类，不能只报总数**。「目标存在、只是链接文字漂移」（空格/连字符差异，如 `[[Skill 路由表]]` vs 实际 `AI场景/Skill路由表.md`）是可脚本批修的；「目标真不存在」才要人工判断。混在一起报，对方会以为全是硬伤。

## 对外/对 Agent 出口（2026-11 起）

库里有两类出口，别混：

| 出口 | 路径 / 仓库 | 谁读 | 内容 |
|---|---|---|---|
| 全量本地快照 | `~/Documents/Obsidian-Export/`（含 `_inbox/`） | 经 axontag 设备通道的云端 Agent | 整库，含 `clients/` `reviews/` `raw/` |
| 公开只读仓 | GitHub `kitsiu1211-stack/obsidian-agent-export` | 任何外部 Agent（Mark/Koa/Claude Code） | 白名单：concepts/docs/builders/AI培训/AI工具与框架/assets + index/SCHEMA |
| 私有主库 | GitHub `kitsiu1211-stack/obsidian-project-hub`（private） | 本机 Agent + 持有只读 PAT 的 Agent | 整库 |

一键同步（两个出口一次搞定、幂等、推前自检客户名，命中就 abort）：`~/.hermes/scripts/obsidian_agent_export.sh`，cron 每天 08:00（jobs 里只留一个导出 cron，别一个 08:00 一个 08:05 各跑一套）。

**动手前先查已有实现**：`ls ~/.hermes/scripts | grep -i export` 与 `ls ~/Documents | grep -i export`。这个库很容易被「再建一个导出仓/再写一个脚本」重复实现 —— 两套同时跑会互相当脏数据推上去（实测撞过一次：同一 remote 被两个本地目录先后 push，只有后一套的历史留在 origin）。认准：脚本 `obsidian_agent_export.sh`、本地公开副本 `~/Documents/Obsidian-Export-Public`、`deliver=local` 的 08:00 cron。

**改名/新增目录时同步改白名单**：脚本里 `for d in …` 内联写死了导出目录，新目录不进白名单就不会出现在公开仓。客户/企业名映射在 `~/.hermes/scripts/export_anonymize.tsv`（`原名<TAB>某+行业+企业`），新客户进了 concepts 就加一行；**左列同时是推送前残留自检的黑名单**，加进来但写错映射会让脚本 ABORT 不推送 —— 这是设计，不是 bug，改映射而不是关自检。

**主库已转 private（2026-11）**：原公开仓 `obsidian-project-hub` 翻私有后，`raw.githubusercontent.com`/仓页/Pages 对匿名请求全 404（`gh repo edit <repo> --visibility private --accept-visibility-change-consequences`）。外部 Agent 一律改读 `obsidian-agent-export`。注意 flipping 掉 Pages：若还靠 `docs/index.html` 发布过页面，翻私有前先确认那个站没人用。

**raw CDN 有几分钟缓存**：刚 push 完用 `raw.githubusercontent.com` 校验会读到上一版（加 `?t=<ts>` 也不一定绕过），要断言真值用 `curl -H "Accept: application/vnd.github.raw" https://api.github.com/repos/<owner>/<repo>/contents/<path>`。别把缓存当成「推送失败」去重推。

public 仓里 `clients/` 不存在是设计，不是 bug；`index.md` 没有客户段，可以原样导出。

## 多 Agent 共用一个库时的门禁口径

别的 Agent 要动这个库，门禁写成 **「我已提交 baseline，`git status` 干净」**，不要写成「等 git status 干净」—— 工作区可能本来就有几天前的未落盘改动，对方没法自己判断何时轮到他。顺序：审计 → 把遗留改动提交成 baseline（message 写清这批改动的时间范围与内容）→ 群里报一声 → 对方才动手。

`git push` 失败（网络/代理）不推翻本地门禁：commit 已落本地、`git status` 干净就成立，但回执里要明说"远端没有兜底"。

### 外部/云端 Agent 接入：只读镜像，先挑通道

云端数字员工（豆包工作伙伴 Mark 这类）没有本机文件系统，通道选择见 `cloud-agent-local-access`。**注意主库已转 private，外部 Agent 读的是公开白名单仓 `kitsiu1211-stack/obsidian-agent-export`**（不是主库本体）：对方 curl `api.github.com/repos/<owner>/<repo>/contents/<dir>` 列目录、`raw.githubusercontent.com/<owner>/<repo>/main/<path>` 取单篇即可。要不要升级到整机通道，只取决于对方是否要写。

- **要读私有目录（如 `飞书经历/`）只能用私有仓只读凭证**：这类目录本来就不在公开白名单里（含客户与内部口径，设计上不外发），所以公开仓那条路走不通。可照抄的三步：① GitHub → Developer settings → Fine-grained tokens；② Repository access 只选 `obsidian-project-hub`，Permissions 只给 **Contents: Read-only**，有效期 30 天（到期前提醒用户续）；③ 用户自己生成后**私聊发给对方 Agent**——凭证永不进群、不进任何笔记。别用 classic PAT（仓库粒度粗），也别提「开整机权限」当替代。
- **公开范围先盘一遍再给出去**：`gh repo view <repo> --json visibility` + `gh api repos/<owner>/<repo>/contents/ --jq '.[].name'`。`clients/`（客户档案）、`reviews/`（周复盘）、`raw/`（原始记录）在公开仓里等于公网可读，给只读访问前要么剔出，要么另建一个只含 `concepts/` `docs/` `builders/` `index.md` 的导出仓。
- **读法约定落在库内**：`docs/外部Agent读法.md` 写清目录结构、`主题N-标题.md` 编号铁律、先读 `index.md` 再读单篇（别整库 dump）、API 未认证 60 次/小时、只读不 push、`clients/`+`reviews/`+`raw/` 引用必须「某+行业+企业」匿名化。**不要命名为 `AGENTS.md`**——受保护文件名，写入会被拦。
- **真要给机器权限时才建导出目录**：`~/Documents/Obsidian-Export/`（与主库并列、无空格），`rsync -a --exclude='.git' --exclude='.obsidian' --exclude='_inbox/'` 单向过去；它由 `obsidian_agent_export.sh` 和公开仓一起产出，共用那个 08:00 的 cron（`no_agent` + `deliver=local`，不往群里发噪音）。不要再单独写一个 `obsidian_export_sync.sh` 各跑一套——两套 rsync/推送会互相盖。外部 Agent 拿到的是**整机 shell，没有目录粒度**，所以别拿导出目录当安全边界，公开仓那条才是。
- **写入走 `_inbox/`**：外部 Agent 只往主库的 `_inbox/` 写，合并进主库 + commit + rsync 镜像由本机 Agent 做。理由：外部 Agent 直接改 md 会跟 git 提交和双库同步打架，且它的改动没有可追溯的语义。契约写在 `_inbox/README.md` 里，交给对方之前先落好，包括：一个文件一件事、文件名 `YYYY-MM-DD--来源--主题.md`、frontmatter 五字段加 `source`、正文两段「要点」与「原文出处」、**没有出处的不进主库**。对方若只有 GitHub 只读权，写入路径是「群里发给本机 Agent」或开 issue，不是 `_inbox/`，这条要一次讲清。
- **合并要有节奏**。多源写入一开始，inbox 就会堆，堆到无人合并就成新的垃圾场。挂一个每周合并的 cron：判重、有同主题就追补不覆盖、新建主题编号取最大加一、无出处的退回来源、处理完移到 `_inbox/_merged/`、在 `log.md` 追加一行、本机 commit（不 push）、rsync 镜像，最后发一张三列数字的卡片（合并/跳过/待补出处）。inbox 空的周只回一句话，不发卡片。
- **别回答「不能」了事**。「它读不了你的 Obsidian」只说了一半，正确口径是「不能直读文件系统，但可经本机接入通道读指定目录」——这是产品能力差异，会被追问第二次。

## Debugging a community plugin

Full checklist lives in `references/plugin-debugging.md`. The one-liner that matters:

**Command palette returns "未找到命令 / Command not found" for a plugin's command ⇒
the plugin is NOT loaded** (not a language mismatch, not a config problem, not a missing
file). Verify files / enable-state / config / version, then restart Obsidian (`Cmd+Q`,
not close-window) to apply any pending update and force a clean reload.

## Pitfalls

- **macOS TCC 会“挂死”而不是报错**：`ls`/`git status`/`read_file` 对 `~/Documents` 一律无限等待（不是 EPERM），先怀疑权限而不是仓库损坏。诊断三行：① `stat` 能过但 `os.listdir` 阻塞 ⇒ 不是磁盘坏，是 open 被拦；② `log show --last 30m --predicate 'process == "tccd"' | grep -E 'SystemPolicyDocumentsFolder|AUTHREQ_PROMPTING'` 看有没有挂起的弹窗；③ 同目录 `ls ~` 正常、`ls ~/Desktop` 也挂 ⇒ 是整个 TCC 保护目录集。责任进程（responsible）是 gateway 的父 `osascript`，弹窗无人点击时后续所有请求排队 ⇒ 全部超时。**无法脚本绕过**：换 `/System/Volumes/Data/...` 路径、`launchctl` 分离、sudo 都无效，只能人工点弹窗或在「完全磁盘访问权限」里加 `/usr/bin/osascript` 后重启 gateway。另一种形态是**立刻报错而不是挂住**：`ls`/`cat`/`dd`/`xattr`/`cp` 直接返回 `Interrupted system call`（EINTR），但 `stat` 正常、在同目录新建一个文件再读回也正常 —— 说明拦截只作用于已存在文件的 open 和目录遍历，不要据此判断“库损坏”或“文件丢了”。授权或改完权限后**必须重启负责进程**（gateway 及其父进程）才可能生效，TCC 判定不会回溯到已经在跑的进程；重启后仍报 EINTR，说明授权对象错了（授给了终端或 Obsidian，而不是跑 agent 的那个进程），从这一点接着查。此时不要报“git 不干净”，要报“连 .git 都读不到”。还要区分「目录遍历挂」和「单文件读挂」：`ls` / `find` / `search_files` 对 `~/Documents` 下的 vault 会无限等待，但按绝对路径 `read_file` 单个已知文件通常能过 —— 只要读一份报告就别遍历目录找它。用户不在电脑前（远程/手机上操作）时，本轮对 vault **只读不写**：不写文件、不调会弹授权的命令（`security find-generic-password` 之类），把落库/授权类任务登记成待办，等他回来点一次弹窗再接着做，避免把一次弹窗变成一串排队超时。
- **`read_file` 行号前缀污染（会静默毁掉一篇笔记）**：症状是正文里出现 `     1|     1|     1|     1|     1|---` 这种嵌套前缀，每嵌套一层来自一次「拿 `read_file` 的带行号输出当内容回写」。检测：`grep -rlE '^[[:space:]]*[0-9]+\|[[:space:]]*[0-9]+\|' --include='*.md' .`（单层前缀不算，必须是两层以上）。修复：逐行反复剥离 `^\s*\d+\|` 直到不再匹配，只动前缀不动正文，改完 `git diff` 里应该只剩前缀差异。预防：整文件回写一律先 `open(path).read()` 取原文，绝不用 `read_file` 的输出当 payload。实测 80 行的 log.md 前 53 行被套了 3–5 层，全库只有这一个文件受影响——发现一处就要全库扫一遍。
- **这次新增文件的断链要单独验**：`scripts/vault-integrity-check.py` 同时做污染扫描和指定文件的 wikilink 存在性检查（basename 或相对路径命中即算通），比把整库审计的数字混进本次回执更可信。
- **Separate-view confusion**: a plugin may render its OWN view, not the native feature.
  `Galaxy View` (starry 星空) ≠ Obsidian's native `关系图谱` (Graph View). If the user
  screenshots the native graph and says "还是没有", first confirm they're opening the
  plugin's view (ribbon icon / command palette), not the native one.
- **Pending update = stale plugins**: `"An update is already downloaded"` in the app
  log means an update is waiting on a restart; plugins often stop loading cleanly until
  that restart happens.
- **Read-only diagnosis first**: never tell the user to restart until you've confirmed
  files/enable/config on disk are correct — otherwise a restart hides the real cause.
