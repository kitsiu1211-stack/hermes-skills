# 飞书素材池取法（妙记 / 日历 / 群消息）

目的是给每篇笔记的 `source` 字段找到可指认的一手出处：会议名＋日期、文档、群名＋时间段。

## 妙记

```bash
lark-cli minutes +search --owner-ids me --start 2026-09-01 --end 2026-11-17 --page-size 30
```

- `--page-size` 上限是 30，传 50 会直接 validation 报错。要更多就翻 `--page-token`。
- 返回 `data.items[]`，每项只有三块：`token`（obcn…）、`meta_data.app_link`、`display_info`。**没有** `title` / `start_time` 字段——标题、关键词、所有者、开始时间、时长全塞在 `display_info` 一个字符串里，需要按换行 split 后解析，且含 HTML 实体 `&lt;b&gt;`，先 replace 掉再打印。
- 只取元数据用 +search；要摘要／待办／章节／逐字稿时用 `lark-cli minutes +detail --minute-token <token>` 分项取，不要整份拉进上下文。

## 日历

```bash
lark-cli calendar +agenda --start 2026-09-01 --end 2026-11-17
```

- `data` 是**数组**不是对象（`data.items` 不存在），直接遍历。
- 近三个月约 280 条，混有 12306 车次、酒店入住、全天假期／休假、社团活动、直播宣贯。当会议素材前按 summary 关键词过滤：`列车|酒店|入住|检票|全天|休假|假期|社团`。
- 时间在 `start_time.datetime`；全天事件只有 `start_time.date`。
- 事件标题本身就是最好的 source：「与某客户董事长餐叙」这类条目说明只有日程、没有内容，正文只能写「有这次约」。

## 群消息

```bash
lark-cli im +chat-search --query <群名关键词>          # 找 chat_id
lark-cli im +chat-messages-list --chat-id <oc_…> --order desc --page-limit 1
```

- `sender.name` 直接给显示名（用户和机器人都给），不需要通讯录权限。
- 只能读自己在的群。撤群、撤回消息拿不到——拿不到的就进「需要补充」，不要用推测补。
- 大批量拉取时按时间段分段写入工作区文件再聚合，别一次塞进上下文。

## source 字段怎么落

一项来源对一条事实，别合并成「根据若干会议」。写法示例：

- `妙记《<会议名>》<月-日>`
- `日历 <月-日> HH:MM <日程名>`
- `<群名> <起止时间段>`
- 文档：直接给链接
