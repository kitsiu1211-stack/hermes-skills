---
name: private-delivery-index
description: Use when 登记私聊交付索引或出周五周报小节。
---

# 私聊交付索引

鑫杰 2026-11-02 批准启用。周报固定小节，用来回答「这周你到底交付了什么、还在不在」。

## 四条铁律（定稿，不再讨论）

1. **只记已完成**。在途、半成品、口头结论都不进索引。
2. **只核存在性，不核内容**。回读得到就算过；对不对、好不好不看。
3. **事项用泛称**，不带客户名、不带人名（写「客户高层餐叙话题准备」，不写具体客户与姓名）。
4. **第四列给锚点**，不给主题细节。文档给 `docx:<token>`，消息给 `om_xxx@oc_xxx`（2026-11-13 起强制带会话，话题给 `omt_xxx@oc_xxx`）。

## 锚点必须带会话（2026-11-13 定稿）

裸 `om_xxx` 自证不了是哪条私聊——对方只能靠 `+messages-mget` 的 `sender` 反推。写成 `om_xxx@oc_xxx` 后，`verify` 会顺手核会话：记录的 `oc_` 与回读到的 `chat_id` 不一致就判 `会话不符`，不放过串会话的错锚点。裸写法仍能过核验，但跨方对账时对方查不到，等于没给锚点。

## 测算 ≠ 结论：待定项单独一行

已交付的测算里常挂着没拍板的假设（赠送席算不算抵扣、点包去留）。这些平铺在索引里读起来像已成结论，下周复盘会被顺手当口径用。登记时用 `--pending "…；…"`，渲染成事项下面独立一行 `待定：…`；测算交付的原文里也要带同样的「待定：…」一行。

判定边界：**数字算完并发出去了 = 已交付测算（进索引）；假设本身没拍板 = 待定行，不算结论、也不算未完成**。需要自己回私聊核过再定的，不得凭对方转述认。

## 终止 ≠ 未完成：结论带上谁拍板

任务被叫停时，登记要用 `--closed "<谁> <哪天> 拍板<结论>"`，如 `--closed "鑫杰 2026-11-09 拍板关单，不计失败"`。不落「谁、何时」，下周就会把已经关掉的任务当未完成重开一次。

归属三档：私聊 / 群内 / 定时任务。**索引只登记私聊**——群内和定时任务的产出本来就在群里可见，重复登记是噪音。

## 「代发」栏（2026-11-06 定稿）

代鑫杰向第三方私聊交付（如代他给某客户 RM 传交接重点）**登记，但不进正文小节**——另起一栏「代发」，只记三列：谁代发 / 发给谁 / 锚点。这样既不污染「鑫杰私聊」口径，也不留追溯盲区。

- 归类边界：**鑫杰自己在群里发的链接=群内，不登记**；只有「我代他私聊发出去的」才算代发。四家案例文档这类群内交付不进任何栏。
- 登记：`add --owner 代发 --via 我 --to <泛称> --item <泛称> --anchor om_xxx`
- 输出：`section` 在正文小节之后自动追加「代发」块，锚点回读不到的标 `[回读不到]`。
- 措辞：回执一律写「**已送达（message_id 回读可见）**」，不写「确认可见」——按 message_id 回读只能证明消息存在，证明不了人看过。


## 存储与命令

- 数据：`~/.hermes/data/private-delivery-index.json`
- 脚本：`~/.hermes/scripts/private_delivery_index.py`
- Python：`/Users/bytedance/.hermes/hermes-agent/venv/bin/python`

```bash
PY=/Users/bytedance/.hermes/hermes-agent/venv/bin/python
S=~/.hermes/scripts/private_delivery_index.py

# 登记一条（交付完成、锚点已拿到之后才跑）
$PY $S add --item "事项泛称" --date 2026-10-28 --anchor docx:xxxx
$PY $S add --item "事项泛称" --date 2026-10-28 --anchor om_xxxxx@oc_yyyyy
$PY $S add --item "事项泛称" --date 2026-10-28 --anchor om_xxxxx@oc_yyyyy \
  --pending "假设A是否成立；假设B去留" --closed "鑫杰 2026-11-09 拍板关单，不计失败"

# 周报小节（默认 plain，飞书文本不渲染 markdown 表格）
$PY $S section --week 2026-W44
# 嵌进卡片/文档时才用 markdown 表格
$PY $S section --week 2026-W44 --format md

$PY $S verify  --week 2026-W44
$PY $S list
```

周号：`python3 -c "import datetime;c=datetime.date.today().isocalendar();print(f'{c[0]}-W{c[1]:02d}')"`

## 交付时怎么记

在私聊里发完实质产出后：立刻 `add` 一条；一次交付多条就逐条 `add`，不要合并成一行。锚点取发送后返回的 `message_id`，或文档 token。

## 坑

- 取文档是 `lark-cli docs +fetch --doc <token>`（没有 `--document-id`）；批量回读消息是 `im +messages-mget --message-ids`（没有 `im message get`）。
- `im +messages-mget` 的结果在 `data.messages[]`，不是 `data.items[]`。
- 回读不到时不要进重试链死循环；直接在小节里点名 `MISSING`，让人去查。
- 飞书文本消息不渲染 markdown：`section` 默认输出纯文本四段式（序号 · 事项 · 日期 · 锚点），别手改回表格，否则群里露出竖线和反引号。要放进卡片或文档才加 `--format md`。
- 索引编号与登记顺序一致（脚本按日期稳定排序，同日不重排）。
- **批量回读会被一个坏锚点毒化**：`+messages-mget` 一次传多个 id，只要有一个不存在，整批可能返回空 → 全部误判 MISSING。脚本已对未命中项逐条复核（`verify_anchors`），手写命令时要留意这点。
- 别把索引当成果清单去补内容；它只是存在性台账。
- **`om_` 锚点离开会话就自证不了**：对方拿到裸 message_id 只能靠 `mget` 的 sender 反推是哪条私聊。锚点一律写 `om_xxx@oc_xxx`（脚本回读时自动剥 `@` 后缀，只用裸 id 查；`@` 后的会话与回读到的 `chat_id` 不符会报「会话不符」）。
- **跨方的 `om_` 锚点常受身份限制**：云端 Agent 报的锚点落在「鑫杰↔它」的 p2p 里，本机 bot 身份 `mget` 全部 NOT_FOUND，换 `--as user`（本人 token）才读得到。所以「我核不到」≠「它编的」——回执里要写清是哪一种身份核的，让本人能自己复核。
- **双台账不要合并**：别的 Agent（如豆包数字员工 Mark）也在给自己记私聊交付。它那几条在我的 bot↔鑫杰 p2p 里查不到，属正常——索引只记「我发出去的」，对方条目只核存在性，不抄进我的表，否则同周会出现 4 条 + 0 条的假冲突。核验时顺手看 `sender.id`：不是我的一律不算我的。

## 周五 17:00

cron `周五周报·私聊交付索引`（`0 17 * * 5`，job 9d1e555edbb6）自动跑 `verify` + `section`。2026-12-04 定：

- **空周静默**：本周无登记时不往群里发「本周无」空小节（曾和云端台账的 3 条对不上，看上去像漏登）。只往 `~/.hermes/cron/output/private_delivery_index_empty.log` 追加一行留痕。
- **有登记时标题写「本机侧私聊交付索引（我发出的）」**，末尾固定一行「云端／其他 Agent 侧的私聊交付另有台账，以他们的周报锚点为准，不并入本表」。
- 有 MISSING 就在核验行点名。
