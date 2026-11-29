# 飞书侧核稿命令（chat / thread / 单条全文）

先用身份解析出 chat_id，再逐层取消息。所有命令加 `--as bot`。

```bash
# 1) 群名 → chat_id
lark-cli im +chat-search --query "<群名>" --as bot            # data.chats[].chat_id

# 2) 主聊天最近消息（全量入口，优先看这个）
lark-cli im +chat-messages-list --chat-id oc_xxx --as bot --order desc

# 3) 话题内消息（话题里有没有别的回复）
lark-cli im +threads-messages-list --thread-id om_xxx --as bot --page-all --order desc

# 4) 单条取全文 + sender + mentions
lark-cli im +messages-mget --message-ids om_xxx,om_yyy --as bot
```

## 解析坑

- **JSON 前可能有一行 warning**：`warning: reactions_partial_failed: ...` 直接打到 stdout，`json.load` 会炸。先切：`raw[raw.find('{'):]` 再 `json.loads`。
- **返回键不统一**：`+chat-search` → `data.chats`；`+chat-messages-list` / `+messages-mget` → `data.messages`；`+threads-messages-list` → 另用 `data.items`。兜底写法：`d['data'].get('messages') or d['data'].get('items') or []`。
- **正文里的换行会让严格解析炸**：`+messages-mget` / `+chat-messages-list` 的 `content` 带原始控制字符，普通 `json.load` 报 `Invalid control character at line N`（报错位置在正文中间，不是 JSON 结构坏了）。用 `json.loads(raw, strict=False)`，不要因为报错就以为返回是空的、更不要重发。
- **不要在 shell 里直接 `python3 -c` 串 `json.load`**：报错信息被 traceback 吃掉，看不出是 warning 行还是真的空。先 `2>/dev/null` 只留 stdout，再切首个 `{`。
- **主聊天才是全量**：话题回复有时不出现在 `+threads-messages-list` 里，判断「有没有新稿」以 `+chat-messages-list` 为准。

## 判断「谁在说」

两个 agent 可能同名（云端数字员工和本机 bot 都叫 Mark）。看 `sender.open_bot_id` / `sender.id`，不看 `sender.name`：

```json
"sender": {"id": "cli_a964...", "name": "Mark 42", "open_bot_id": "ou_9b18..."}
```

## 数字数 / 剥 @ 标签

```python
import re
body = re.sub(r'<at[^>]*>.*?</at>', '', content)   # <at user_id="ou_x">名</at> 先剥掉
cjk  = len(re.findall(r'[\u4e00-\u9fff]', body))    # 这才是「字」
```

一篇 1200 字的中文稿大约 1400–1700 字符；某条正文的 CJK 数只有声明字数的一半以上才说明确实是完整稿。

## 核 source 行里的内部文档（方法论、内部复盘）

稿子的 `source:` 常指向飞书内部文档（「内部方法论《XXX》（作者）」）。这是可核的，不要当自述放过：

```bash
lark-cli docs +search --query "<文档名关键词>" --as user --json   # 取 data.results[].result_meta.token
lark-cli docs +fetch  --doc <token> --as user                      # 正文 HTML，<title> 就是篇名
```

- **`docs +search` 不返回标题**：`result_meta.title` 是 `None`，只有 `token` / `doc_types` / `create_time_iso` / `edit_user_name`。篇名必须靠 `+fetch` 的 `<title>` 确认，别拿 `None` 当「没搜到」。命中靠 `token` 相同来判断（换关键词会反复命中同一个 token，正常）。
- **用原文里的关键词命中数验真伪**，比读摘要可靠：`re.sub('<[^>]+>','',content)` 去标签后，数一下稿中的关键提法在原文档里各出现几次（如「换挡」「筛选」「华润」「生态伙伴」「信创」）。稿里有的提法在原文中出现 0 次 → 是出稿方加的，要退回问出处。
- 核对成文时间：`create_time_iso` 要能对上稿子写的「XX 年成文」；对不上就在回执里点出来。
- `docs +fetch` 需要 `--as user`（bot 身份读不了内部文档）；拿不到时说明「这条来源在出稿方，我没核到」，不替对方背书。
