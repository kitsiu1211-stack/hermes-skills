---
name: deepseek-api
description: DeepSeek 模型/定价/版本管理与 Hermes 路由控成本。Use when 问涨价/价格/切模型。
category: mlops
---

# DeepSeek API 模型与定价

用户（袁鑫杰）的 Hermes 跑在 DeepSeek 上，且高度关注成本和模型版本。涉及 DeepSeek 模型名、涨价、价格、V4、Flash/Pro、缓存命中、是否切模型的提问，用本技能快速给出有来源的结论，不靠记忆猜。

## 模型命名

- 旗舰：`deepseek-v4-pro`，底层版本 `DeepSeek-V4-Pro-0813`
- 轻量：`deepseek-flash`，底层版本 `DeepSeek-V4.1-Flash-1017`。**这才是当前该写的名字**
- 旧名 `deepseek-v4-flash`、`deepseek-v4-flash-vision-exp` 已退役，接口仍接受，但请求由 V4.1-Flash 提供服务、按 Flash 价计费。别再往配置或代码里写旧名，否则版本标签会停在旧代码线（`hermes --version` 会显示过期的 2026.9.24 之类标签）
- Flash 原生支持图片，不再需要单独指定视觉模型；Pro 不支持图片
- 两模型均支持 thinking/non-thinking、JSON Output、Tool Calls、Responses API、Anthropic API，上下文 1M，max output 384K

## 定价结构（峰谷计费，长期结构）

DeepSeek 已从单一价改为**峰谷计费**，谷价 = 峰价的一半（2026-08 起生效）。

- 峰值时段（UTC）01:00–04:00 与 06:00–10:00 → **北京时间 9–12 点、14–18 点**（用户的白天工作时间基本都在峰价）。
- 其余时段半价。夜间跑的 cron/后台任务天然走谷价。

每 100 万 token 的价签形状（2026-11 官方页口径，**数字会变，引用前先复核官方页**）：

| 档位 | 输入(缓存命中) | 输入(未命中) | 输出 |
|---|---|---|---|
| Pro 峰值 | $0.044 | $1.32 | $3.96 |
| Flash 峰值 | $0.006 | $0.3 | $1.2 |

Flash 三条线基本是 Pro 的约 1/3 价格。

## 如何查当前价格（验证优先，不背数字）

1. **价格表**：`browser_navigate https://api-docs.deepseek.com/quick_start/pricing`。该页 JS 渲染，`curl -L | grep` 拿不到价格数字（返回空），必须走浏览器 snapshot，表格会完整吐出来。
2. **模型名/版本**：任意 API docs 页用 `curl -sL` 就能看到模型名和底层版本号，不需要浏览器。
3. 用户画像要求「结论需官方来源验证」——涉及价格、模型能力，先查官方 docs 再下结论，别引用二手公众号数字当事实。

## 视觉（已并入 deepseek-flash）

**`deepseek-flash` 原生多模态，直接传图即可**，`deepseek-v4-pro` 不支持图片。旧名 `deepseek-v4-flash-vision-exp` 退役，仍被接受但由 V4.1-Flash 提供服务。

`auxiliary.vision` 的 model 写 `deepseek-flash`（provider=deepseek、base_url 不变、api_key 留空）。以下是原 exp 模型文档里的参数，V4.1 未逐项复测，按需核对官方 vision 页：
- 能力：描述图片、识别截图文字、分析图表
- 格式：JPEG/PNG/GIF/WebP（按实际内容判断，不看扩展名）
- 调用：OpenAI 兼容格式 `content` 为 block 数组（`image_url` 或 `file_data`）；Responses API 用 `input_image`
- 三种传图：Base64 内联 / 外部 URL / Files API（>32MiB 或重复引用用 Files API）
- **Token 计费**：图片自动缩放至约 800×800（<384×384 放大），**每张图 token 上限 384**——2000×2000 和 5000×5000 的图消耗相同；`detail=low` 缩到 512×512 更快更省
- 限制：图片只能在 user 消息（system/assistant 带图报 400）；请求体 48MiB；单图 base64/URL 32MiB、Files API 64MiB；最多 600 张/请求；单边最长 8192px（≥15 张降为 4096px）

**实测对比（2026-08-21，销售柱状图：OCR 数字 + 增长率验算 + 质疑数据矛盾）**：
- 视觉理解与 MiniMax `abab6.5s-chat` 打平（OCR/验算/质疑都过）
- DeepSeek 快 40%（5.3s vs 8.7s）、token 少 8 倍（950 vs 4371，含 reasoning 280 token）
- MiniMax 视觉走 `abab6.5s-chat` 模型（OpenAI 兼容，`https://api.minimax.chat/v1/text/chatcompletion_v2`）

**Hermes 接入**：`auxiliary.vision` 配为 `deepseek-flash` + base_url https://api.deepseek.com/v1 + api_key 留空（自动读 DEEPSEEK_API_KEY）。`agent.image_input_mode: auto` 下，图片走 auxiliary.vision 描述后再交主模型。
- ⚠️ 坑：`auxiliary.vision.api_key` 写成 `env:DEEPSEEK_API_KEY` 会 401（不解析），必须留空字符串让系统自动读环境变量
- ⚠️ 时间线：8/24 前拿 2 个合规认证（互联网智能体治理 + OpenClaw 基准测试）

## 涨价/切模型的判断口径（本用户场景）

- 别只看「缓存命中涨 N 倍」这种标题党数字。命中价基数极小（$0.0036→$0.044），涨 12 倍绝对值仍可忽略。
- 真正花钱的大头是**输出价**和**未命中输入价**。
- 用户量低（销售，非 7x24 写代码），峰值 Pro 一个月也就几刀。深度推理活（文章分析 Rank-Learn-Plain、会议纪要合成、多 Agent 编排）用 Flash 会掉质量。
- ⚠️ **路由方案 2026-08-16 已反转**：此前是「Pro 兜底 + 简单消息自动走 Flash」；用户当天明确表态「pro 太费钱、日常没什么任务需要 pro」，拍板改成**默认 Flash、整切 Flash、routing 关闭**，仅明确要求时才切回 Pro。别再推荐「调路由阈值 / Pro 兜底」的旧方案——那已被否掉。真遇到深度任务质量下降，也只对**那一个**任务（如每周深读推荐、每日认知对话）单独切回 Pro，其余保持 Flash。

## Hermes 模型路由（成本控制主杠杆）

`model.routing` 段是 Hermes 自带的「简单消息自动走便宜模型」功能，bundled hermes-agent skill 里没写，这里补上：

```yaml
model:
  default: deepseek-v4-pro
  routing:
    enabled: true
    cheap_model:
      provider: deepseek
      model: deepseek-v4-flash
    max_simple_chars: 500   # 短消息自动降级到 flash
    max_simple_words: 80
```

- 改阈值：`hermes config set model.routing.max_simple_chars 500`（同理 `max_simple_words`）。注意 key 前缀是 `model.routing.*`，不是顶层 `routing.*`。
- 改动需重启 gateway 才生效，当前会话不受影响。
- 阈值是「简单」判据：字符数/词数低于阈值 → 走 cheap_model。中文消息主要看 `max_simple_chars`。
- 关掉路由 / 换默认模型：`hermes config set model.routing.enabled false` + `hermes config set model.default deepseek-flash`。

## 切默认模型必做：同步 cron 任务（否则定时任务会 fail closed）

`hermes config set model.default ...` 成功后，若 cron 里有任务存的 `model`/`model_snapshot` 跟新全局默认不一致，Hermes 会警告：**unpinned（`model: null` 但有 `model_snapshot`）的任务下次运行会 fail closed 静默挂掉**；显式 `model: xxx` 的任务则继续用旧模型（不会跟默认，也浪费钱）。所以切默认模型后必须扫一遍所有 cron 任务并显式改模型：

```bash
# 1. 列出所有任务，逐个看 model / model_snapshot 字段
hermes cron list   # 或直接读 ~/.hermes/cron/jobs.json

# 2. 逐个改模型（正确命令，走 CLI）
hermes cron edit <job_id> --model deepseek-flash --provider deepseek
```

⚠️ **坑**：`cronjob` 工具的 `action=update` **没有** `model` / `provider` 参数，传了会报 `No updates provided.`。warning 里那行 `cronjob action=update job_id=... provider=... model=...` 提示是误导，别照做——正解是上面的 `hermes cron edit`。

## 语音与工具 API（2026-11-13 全家桶发布，已实测）

官方文档路径 `/guides/asr`、`/guides/tts`、`/guides/search`、`/guides/ocr`。

- **ASR** `POST https://api.deepseek.com/v1/tools/asr`，multipart 的 `file` 字段；16-bit PCM WAV 或 Ogg Opus，��次 ≤120 秒、≤8MiB、上传 10 分钟内完成；20 种语言含粤语，按音频自动判语种；不支持流式；返回 `request_id`/`text`/`duration_ms`。价 $0.116/小时，限时 $0.058
- **TTS** `POST https://api.deepseek.com/v1/tools/tts`，JSON body；`voice_id` 只有 `stella`（女，默认）和 `tide`（男）；`format` 取 wav 或 pcm；单次 ≤1 万计费字符、body ≤64KiB；WebSocket `wss://api.deepseek.com/v1/tools/tts` 可流式；**不能调速、不能断点续传**。价 $0.45/万字，限时 $0.225
- 联网搜索、网页抓取各 $0.75/千次；OCR 与文件解析 $0.225/千页
- 实测（用现成 `DEEPSEEK_API_KEY`）：ASR 转写 5.08 秒中文音频全对；TTS 返回 218KB WAV（4.56 秒音频），短句延迟 1.47 秒
- 选型口径（2026-11 用户拍板，语音全走 DeepSeek）
  - ASR 单次卡 120 秒，脚本按 110 秒切片即可吃整场会议；**实时字幕/双工对话仍只能豆包**，DeepSeek 不支持流式
  - TTS 只有 stella/tide 两个音色、不能调速，做提醒播报、内部口播够用；客户能听见的正式口播（品牌片、对外培训）再谈豆包
  - 豆包同一把尺（火山引擎官方计费页口径）：语音合成 2.0 版 3 元/万字符（套餐最低 2.1）、声音复刻 2.8 元/万字符起、流式识别 2.0 1 元/小时、录音文件识别 2.3 元/小时（闲时 1.2）。DeepSeek 折 contract 约 3.2 元/万字符（限时 1.6）、ASR 约 0.8 元/小时（限时 0.4），便宜一半左右，能力差一档（音色数量、复刻、流式、热词）
  - fish-audio 已下线：接口从本机连不上（HTTP 000），用户明确说不要了。配置里 `tts.providers.fish-audio` 已删，脚本挪到 `~/.hermes/scripts/_archive/`，别再把它写回默认通道
  - **不配 fallback（2026-11-16 用户拍板）**：语音场景权重低，只用来测试和快速迭代，单点风险接受。不要再提议加 MiniMax/豆包备用通道或双 provider 切换，也不要为了容错把配置搞复杂——怎么简单怎么来

## 改 DeepSeek 相关配置的正确姿势

- `~/.hermes/config.yaml` 是安全敏感文件，`patch`/`write_file` 会被直接拒（`Refusing to write to Hermes config file`），必须走 CLI：`hermes config set model.default deepseek-flash`。改完用 `hermes config get <key>` 复核
- 换模型名要一次改全：`model.default`、`model.routing.cheap_model.model`、`auxiliary.vision.model` 三处，漏一处就留一个退役名在跑
- 删掉一个自定义 provider：`hermes config unset tts.providers.<name>`。**unset 没有 `--force`**（传了报 `unrecognized arguments: --force`），删完用 `python3 -c "import yaml,os;print(list(yaml.safe_load(open(os.path.expanduser('~/.hermes/config.yaml')))['tts']['providers']))"` 复核剩下的键
- 配置改完不重启不生效。在 gateway 里直接 `launchctl kickstart` 会掐掉当前回复，必须用脱离进程组的后台脚本：`subprocess.Popen([...], start_new_session=True)`，脚本里先 sleep 60–90 秒再 kickstart，等 40 秒后用 `lark-cli im +messages-send --idempotency-key` 把复核结果发回对话

### 把 DeepSeek 语音接成 Hermes 默认 TTS/STT（command provider，已实测）

Hermes 没有内置 deepseek 语音后端，用 `type: command` 的自定义 provider 接，配置写进 `tts.providers.<name>` / `stt.providers.<name>`。

脚本（已放在 `~/.hermes/scripts/`）：`deepseek_tts.sh <text_file> <out.mp3> [voice]`、`deepseek_asr.sh <audio> <out.txt>`。脚本内自己做两件 API 不做的事：TTS 按句切到 9000 字符以下再 ffmpeg 拼接（API 单次上限 1 万计费字符）；ASR 先 ffmpeg 转 16k 单声道 PCM，再按 110 秒切片逐段送（API 单次上限 120 秒/8MiB）。

注册命令（`tts.providers.*` 不在配置 schema 里，**不加 `--force` 会被拒**）：

```bash
hermes config set --force tts.providers.deepseek.type command
hermes config set --force tts.providers.deepseek.command "bash /Users/bytedance/.hermes/scripts/deepseek_tts.sh {input_path} {output_path}"
hermes config set --force tts.providers.deepseek.format mp3
hermes config set --force tts.providers.deepseek.voice_compatible true
hermes config set --force tts.provider deepseek
hermes config set --force stt.providers.deepseek.type command
hermes config set --force stt.providers.deepseek.command "bash /Users/bytedance/.hermes/scripts/deepseek_asr.sh {input_path} {output_path}"
hermes config set --force stt.provider deepseek
```

- 占位符：TTS 支持 `{input_path}`/`{text_path}`/`{output_path}`/`{format}`/`{voice}`/`{model}`/`{speed}`；STT 支持 `{input_path}`/`{output_path}`/`{output_dir}`/`{format}`/`{language}`/`{model}`，STT 脚本把转写结果写进 `{output_path}` 文件即可
- ⚠️ 报 `'tts.providers.deepseek.type' is not a recognized config key` 时，`--force` 能写进去；提示里的 `Did you mean: providers.deepseek.command` 是路径比对噪音，别真改成顶层 `providers.*`
- ⚠️ 自定义 provider 名不要撞内置名（edge/openai/elevenlabs/xai/mistral/neutts/piper），内置名优先级最高，撞了自定义配置直接失效
- 验证顺序：先单独跑脚本做往返（TTS 出 mp3 → ASR 转回文字，能对得上），再重启 gateway 让 Hermes 读新配置；直接改完就测会拿到旧 provider 的结果

## 缓存命中 vs 未命中（给用户/客户讲价用白话）

- **缓存命中**：这次输入里跟上次重复、能复用缓存的部分（系统提示词、记忆、技能、历史对话前缀），几乎免费。
- **缓存未命中**：输入里新冒出来、缓存没有、必须从头算的部分，贵。
- 类比：每天走同一条上班路，前 80% 闭眼都认识（命中，免费），最后 20% 新路才要认真看（未命中，全价）。
- 账单上真正花钱的是「未命中输入 + 输出」，命中价再涨也是零头。
