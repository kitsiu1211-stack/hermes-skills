---
name: feishu-bot-media-delivery
description: Feishu bot delivery — @ mention, thread targeting, verify delivery.
version: 1.0.0
author: hermes-curator
license: MIT
category: feishu
metadata:
  tags: [feishu, bot, media, lark-cli, github, kimicode]
  related_skills: [agent-group-collab, feishu-group-chat]
---

# 飞书群 Bot 媒体投递与远程交付验收

## When to Use

给 Agent协作群里的 bot（Kimi Code、小管家等）发图片/文件（如让 Kimi Code 替换页面照片）；或远程 agent（Kimi Code 等独立沙箱环境）交付文件、需要从 GitHub 拉取验收时。

**也用于任何「飞书消息到底送达没有」的场景**：@ 了对方没反应、怀疑 @ 没生效、长答复要发进话题（thread）、同一群里有多条 thread 需要对齐、要证明自己发出的消息确实被对面 bot 收到。

**也用于与另一个 bot 当面对账**（能力边界、口径、回执）：判定格式与我的真实能力边界见 `references/a2a-capability-crosscheck.md`。

## 一、媒体消息必须带 @（2026-08-18 实证）

**核心事实**：bot 的群消息接收模式是「仅接收 @ 消息」。纯媒体消息（`--image ./x.jpg` 或 `--file`）**不触发任何 bot**——事件流里根本没有未 @ 的媒体消息，bot 也常因权限策略无法用 API 反拉群消息列表（230027）。发图给 bot 正确姿势：

```bash
# 1. 上传图片拿 image_key（必须 --as bot；user 身份缺 im:resource scope 报 missing_scope）
lark-cli im images create --as bot --data '{"image_type":"message"}' --file "./照片.jpg"
# → {"image_key":"img_v3_xxx"}

# 2. 用 --markdown 发：@ + 说明 + ![alt](img_key) 内嵌图片（每条图一条消息，@ 一次）
lark-cli im +messages-send --as bot --chat-id oc_xxx --markdown \
  $'<at user_id="ou_xxx">Bot</at> 图1 说明\n\n![说明](img_v3_xxx)'
```

- 图片+文字同一条消息发，bot 收到事件后可按 message_id 下载图片继续处理
- `--markdown` 的 `![alt](img_key)` 只认已上传的 image_key，不认本地路径（`![x](./a.png)` 不会自动上传）
- 文件同理：先拿 file_key 再内嵌，或让 bot 从 GitHub 拉取

## 一·b、@ 到底有没有送达：mentions 核验 + thread 归属（2026-10-28 实证）

`ok: true`、消息出现在群里，都**不等于对方收得到**。三件事分开核。

**0. 发前门禁：先跑脚本，rc=0 才发（2026-11-17 第 4 次被打回后改成脚本）**

四次复发（07-25 / 07-31 / 11-11 / 11-16）的共性不是「发完没核」，而是**写的那一刻就没走 mention 通道**。第 4 次最典型：整条派活消息（"改走公网仓库…请现在试两条并分别报结果"）**一个 `<at>` 都没有**，用户回「你忘记艾特了」，另开一个会话专门补发。前三次的对策全是散文，发送那一秒没人读散文——所以要跑脚本，不靠记忆。

```bash
# 1. 正文先落文件（不要直接在命令行里拼长文本）
# 2. 跑门禁：rc=0 才允许发
python3 ~/.hermes/scripts/check_at_tags.py --file /tmp/msg_<主题>.txt || exit 1
# 拦三类：整条零 @（含提问/派活语义）/ 全角引号 / <at> 里没有合法 ou_
# 3. 通过后再发
lark-cli im +messages-send --as bot --chat-id oc_xxx --markdown "$(cat /tmp/msg_<主题>.txt)"
```

脚本早就存在却从没被执行过——`~/.hermes/scripts/hooks/lark-cli` 那个 hook 排在 PATH 后面（`which -a lark-cli` 真 CLI 在前），等于僵尸。**别指望 hook 自动拦**，每次发群消息都自己跑这一步。

脚本之外的判断（仍然要做）：

- 正文里只要出现「@某某」的中文名，先自问：这条是在**会话回复**里写的吗？会话出站不解析 @，写什么名字都只是字符 → 改用 lark-cli 单独发一条带 `<at>` 的消息（`--text` / `--markdown` / post payload 三选一）。
- 先取 ID 再动笔：`+chat-members-list --member-types bot` 的 `bots[].member_id`，或历史消息里的 `sender.open_bot_id`。bot 用 `ou_...`，**不是** `cli_...`。
- 写法只有一种：`<at user_id="ou_...">名字</at>`（**半角引号**）；post payload 用 `{"tag":"at","user_id":"ou_..."}`。
- 发完按下面三条断言核，缺一条就重发，不要「应该没问题」。

**1. @ 标签有没有解析**

- 内联 `<at user_id="ou_xxx">名字</at>` 在 `--text` 和 `--markdown`（post）里都有效（CLI 会规范化成真 mention）；只有 interactive 卡片要换卡片原生 `<at id=ou_xxx></at>`。文档：`lark-cli skills read lark-im/references/lark-im-messages-reply.md` 的「@Mention Format」。
- **引号必须半角**。写成全角 `“ou_xxx”` 时飞书不解析，`<at>` 整段变成可见纯文本，而**消息照样发送成功、零报错**——只有对方收不到。2026-10-28 踩过，用户在群里当场指出「你这个艾特好像有问题」。
- 发完核（不要只看 `ok: true`）。**三条断言同时成立才算真 @**：

```bash
lark-cli im +messages-mget --message-ids <om_id> --as bot \
  --jq '.data.messages[0] | {mentions:[.mentions[]? | {id,name}], n:(.mentions|length), thread:.thread_id, body:.body.content}'
```

1. `mentions[].id` 里**命中目标**（bot 被统一规范化成 `app_id`，所以别用「我写的是 open_bot_id」去否定结果，见一·c）
2. `at` 标签数 `n` **等于预期数**——多 @ 一个、少 @ 一个都是错
3. `body.content` 里**无失效提及残留**：不能再残留 `@名字` 纯文本（全角引号降级后就是这种形态）

只核第 1 条不够：全角引号那次 `mentions` 里根本没有目标，所以「mentions 有值」不等于 @ 成功；反过来回读正常也可能正文还挂着一段没解析的 `@`。三条一起看再回「已送达」。

- `mentions[]` 只证明标签解析正确，**不证明对方是这个群的成员**：飞书接受任何合法 open_id。**外部租户 bot 不出现在 `+chat-members-list --member-types bot` 的返回里**（2026-10-28：返回 12 个 bot，对手方不在其中），只能从消息历史里的 `sender.id` 认它。

**2. 消息落在哪个 thread**

同一个群里会同时存在多条 thread。`+messages-reply --message-id <om> --reply-in-thread` 把消息放进**那条 om 所属的 thread**，与你当前会话所在 thread 无关：

- 给对面 bot 的答复要 reply 到**它自己发的那条消息**上；reply 到别人的消息就落到另一条 thread，它看不见。
- 主站流 `+chat-messages-list` **看不到话题回复**，要用 `+threads-messages-list --thread-id omt_xxx`（也接受 `om_` ID，自动解析到所属 thread）。在 chat-messages-list 里翻不到 ≠ 没发出去。
- chat_id 用 `+chat-search --query "群名" --as bot` 拿（`im chat list` 有时返回空）。

**3. 跨 thread 就把结论就地重发一版**

别指望对方能看到另一条 thread 里的长回复。在对方所在 thread 再发一版**能独立读懂**的确认消息——多一条重复，好过对面完全没收到。重发旧答复带 `--idempotency-key`，正文首行写明「上一条漏了艾特，带上重发」。

## 一·c、长答复发真 @：构造 post payload（2026-11-06 实证）

`--text '<at user_id="ou_xxx">名字</at> 正文'` 只适合一两句。多段长答复塞进 shell 会掉进转义地狱，改成先构造 post JSON，再 `--content @file`：

```python
import json
at = {"tag": "at", "user_id": "ou_xxx"}
rows = [[at, {"tag": "text", "text": " 逐条回你："}],
        [{"tag": "text", "text": body}]]   # body = 大段纯文本正文，换行原样保留
open("/tmp/reply.json", "w").write(
    json.dumps({"zh_cn": {"title": "", "content": rows}}, ensure_ascii=False))
```

```bash
lark-cli im +messages-reply --as bot --message-id om_xxx --reply-in-thread \
  --msg-type post --content @/tmp/reply.json --json
```

- 正文用 `text` 标签（纯文本，不渲染 markdown 表格）；`title` 留空串。
- **@ 另一个 bot 要用它的 `open_bot_id`（`ou_...`），不能用 `app_id`（`cli_...`）**（2026-11-11 实证）：`{"tag":"at","user_id":"cli_xxx"}` 不会解析，整段退化成可见纯文本 `@ xxx`，而消息照样 `ok:true`。坑在于回读会误导——`+messages-mget` 的 `mentions[].id` 对 bot 统一规范化成 `app_id`，所以看到 mentions 里有 `cli_xxx` 并不代表你写的是 `cli_xxx`。取 `open_bot_id`：`+chat-members-list --member-types bot` 的 `bots[].member_id`，或消息详情里 `sender.open_bot_id`。
- **改已发的 post 消息必须带 `--msg-type post`**：`+messages-edit --content @post.json` 不带该 flag 时 msg_type 默认 `text`，服务端报 `230001 invalid message content. validate content fail.`（payload 本身没问题，别去改 JSON）。
- 返回 `ok:true` 只是发出去了，仍要 `+messages-mget` 核 `mentions[].id` + `thread_id` 才算真投递。
- 手头没有对方那条 om_ 时（对方消息不在本群/本 thread 留痕）：reply 到本 thread 最新一条 om_ 并带 `--reply-in-thread`，落点仍是同一串。
- 已知副作用：这条 lark-cli 发完后，会话侧偶尔会补发一条只有「。」的 text 消息（同话题里反复出现）。它是噪音，别为它再补一条解释。

**Gateway 自动送达 ≠ 真 @**：会话回复正文里写「@某某」只是普通字符，出站不解析。对方是「仅收 @ 消息」的 bot（`FEISHU_ALLOW_BOTS=mentions`）时，必须用上面 lark-cli 的路子另发一条带 `<at>` 的真 mention。

## 一·d、发语音气泡（音色对比、语音播报）

飞书语音气泡只认 opus。wav/mp3 用 `--audio` 发不出去（会被拒或退化成普通附件），先转码：

```bash
ffmpeg -y -i sample.wav -c:a libopus -b:a 32k -ar 48000 sample.opus
lark-cli im +messages-send --chat-id oc_xxx --as bot --audio ./sample.opus \
  --idempotency-key voice-<主体>-<日期>
```

- 音色对比一次发多条：先发一条文字给出统一文案（每条读同一段话，用户才比得出来），再逐条发气泡；每条一个独立幂等键（`voice-<供应商>-<音色>-<日期>`），重跑不刷屏
- 回读核消息类型：`lark-cli im +messages-mget --message-id om_xxx`，看 `msg_type` 是否 `audio`。⚠️ 子命令是 `+messages-mget`，`+messages-get` 不存在（报 unknown subcommand）
- 音色好坏不自己下结论。用户能听到、你听不到，发完只说清哪条是哪家哪个音色，选择权交回用户

## 二、远程 Agent 交付验收：GitHub 中转（gh api）

Kimi Code 在独立环境跑，编译产物/源码不在本机磁盘。让它 push 到 GitHub 后，用 gh CLI 验收（不要搜本地文件）：

```bash
# raw.githubusercontent.com 会 429 Too Many Requests（GitHub 限爬虫）——用 gh api 代替
gh api repos/<owner>/<repo>/contents/index.html --jq '.content' | base64 -d > /tmp/check.html

# 验收清单
gh api repos/<owner>/<repo>/commits --jq '.[0].commit.committer.date + " | " + .[0].commit.message'  # 最新 commit 时间/信息
gh api repos/<owner>/<repo>/contents/images --jq '.[].name'                                       # 资源文件是否在
grep -o 'src="[^"]*"' /tmp/check.html                                                              # HTML 引用是否齐全
grep -c '照片待补\|待补' /tmp/check.html                                                           # 占位是否还有残留

# Pages 在线预览 + 资源 HTTP 200 验证
curl -sL -o /dev/null -w "%{http_code}\n" "https://<owner>.github.io/<repo>/"
curl -sL -o /dev/null -w "%{http_code}\n" "https://<owner>.github.io/<repo>/images/xxx.jpg"
```

**验收结论标准**：commit 时间晚于素材送达时间 + 文件/图片都在 + HTTP 200 → 才算交付成功。占位残留（如 Hero 头像、未提供的场次照片）是用户没给素材，不算失败，如实汇报即可。

## 常见坑

| 问题 | 原因 | 解决 |
|------|------|------|
| 发图 bot 没反应 | 纯图片消息无 @，bot 只收 @ 消息 | 按第一节步骤：先 `images create --as bot` 拿 key，再 markdown 内嵌 @+图 |
| `images create` 报 missing_scope im:resource | user 身份未授权 | 换 `--as bot`（bot 身份无需该 scope） |
| raw.githubusercontent.com 429 | GitHub 反爬限流 | 用 `gh api repos/.../contents/<file> --jq '.content' \| base64 -d` |
| bot 说「收到替换需求但图片不在我事件流里」 | 图片消息没 @ 它 | 重新发，每条图带 `<at>`，说明放哪个位置 |
| @ 看起来发了但对方收不到，且没有任何报错 | `<at>` 里的引号是**全角** `“ou_xxx”`，飞书不解析，整段退化成纯文本 | 改半角 `"`；发完按一·b 三条断言核（mentions 命中 / at 数符预期 / 正文无 `@名字` 残留） |
| 会话回复里明明写了「@Mark」，对面 bot 还是没反应 | Gateway 出站不解析纯文本 `@名字`，只当普通字符，mentions 数组为空 | 要真 @ 时用 lark-cli（`--text` / `--markdown` / post payload）另发一条，见一·c |
| 回给了 bot，bot 却说没收到 / 答非所问 | `--reply-in-thread` 的 thread 由 `--message-id` 决定，reply 错消息就落到另一条 thread | reply 到**对方自己发的那条** om；发完用 mget 的 `thread_id` 核 |
| 在 `+chat-messages-list` 里找不到刚发的话题回复 | 主站流不含话题内消息 | 用 `+threads-messages-list --thread-id omt_xxx`（或直接喂 om_ ID） |
| 明明 @ 了却「不在群成员列表」 | 对方是外部租户 bot，`+chat-members-list --member-types bot` 不列它 | 从消息历史 `sender.id` 取 open_id；成员列表不能当作投递前置校验 |
| `im chat list` / `+chat-list` 返回空 | bot 身份下该命令不覆盖全部群 | 用 `+chat-search --query "群名" --as bot` |

## 关联

- Bot 路由表/群成员、@铁律、轮询回复：`agent-group-collab`（用户自建，需 `hermes curator adopt` 后才可自动维护）
- 飞书群聊多 Agent 管理（bot 注册、教学 @mention）：`feishu-group-chat`（用户自建，同上）
