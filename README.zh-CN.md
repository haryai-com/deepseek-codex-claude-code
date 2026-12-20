# 在 Codex 和 Claude Code 里用 DeepSeek V4（通过 HaryAI）

[English](README.md)

在 [HaryAI](https://haryai.com/zh/deepseek-codex?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code) 用 DeepSeek V4.1 Flash 和 DeepSeek V4 Pro。可以用在 Codex、Claude Code、Claude Desktop，以及任何能填 API key 和接口地址的工具里。不用注册 DeepSeek 账号。

这个仓库放的是每个工具可以直接粘贴的配置、和 DeepSeek 官方价的对比，还有常见问题的回答。完整接口文档见 [docs/api.md](https://haryai.com/docs/api.md)。

## 模型

|   | DeepSeek V4.1 Flash 1017 | DeepSeek V4 Pro | DeepSeek V4.1 Flash 1214 |
|---|---|---|---|
| 模型名 | `deepseek-flash` | `deepseek-v4-pro` | `deepseek-v4.1-flash-1214` |
| 实际回答的模型 | `DeepSeek-V4.1-Flash-1017` | `DeepSeek-V4-Pro-0813` | `DeepSeek-V4.1-Flash-1214` |
| 上下文 | 1M | 1M | 1M |
| 最长输出 | 384K | 384K | 384K |
| 图片输入 | 支持 | 不支持 | 支持 |
| 接口格式 | OpenAI Chat Completions, OpenAI Responses, Anthropic Messages | OpenAI Chat Completions, OpenAI Responses, Anthropic Messages | OpenAI Chat Completions, OpenAI Responses, Anthropic Messages |

`deepseek-v4-flash` 已经下线，这个模型名还能用，由 DeepSeek V4.1 Flash 回答。

## Codex

一个配置文件同时管 Codex 命令行、ChatGPT 桌面版里的 Codex 和 VS Code 里的 Codex 插件。把下面的内容加进 `~/.codex/config.toml`，把 `<your HaryAI key>` 换成你的 HaryAI key：

```toml
model = "deepseek-flash"
model_provider = "haryai"
forced_login_method = "api"
model_reasoning_effort = "high"

[model_providers.haryai]
name = "HaryAI"
base_url = "https://api.haryai.com/v1"
wire_api = "responses"
experimental_bearer_token = "<your HaryAI key>"
model_catalog_url = "https://api.haryai.com/v1/models"

[features]
image_generation = false

[memories]
extract_model = "deepseek-flash"
consolidation_model = "deepseek-flash"
```

想换别的模型，就把 model 改成那个模型的 ID，每个模型的 ID 都在[价格页](https://haryai.com/zh/pricing?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)上。Codex 走的是 Responses API（`wire_api = "responses"`），接口地址是 `https://api.haryai.com/v1`。原来用 ChatGPT 账号登录 Codex 的，这样会改用 HaryAI 的 key 登录，之前的 ChatGPT 会话都还在。完全退出 Codex 再重新打开，发一条简短的消息，有回复就说明配好了。

详见 [在 Codex 里用 DeepSeek](https://haryai.com/zh/deepseek-codex?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## Claude Code

把下面这段 env 加进 `~/.claude/settings.json`（文件里已经有 `env` 的，把这些条目加进去就行），填上你的 key。Claude Code 命令行和 VS Code 插件都会生效。开一个新会话，发一条简短的消息检查一下。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.haryai.com",
    "ANTHROPIC_AUTH_TOKEN": "<your HaryAI key>",
    "ANTHROPIC_MODEL": "deepseek-v4.1-flash-1214[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4.1-flash-1214[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432",
    "CLAUDE_CODE_DISABLE_ARTIFACT": "1"
  }
}
```

每一项的作用：

| 设置 | 值 | 作用 |
|---|---|---|
| `ANTHROPIC_BASE_URL` | `https://api.haryai.com` | Claude Code 的请求发到 HaryAI，不再发给 Anthropic。 |
| `ANTHROPIC_AUTH_TOKEN` | `<your HaryAI key>` | 用你的 HaryAI key 登录，不用 Claude 账号。 |
| `ANTHROPIC_MODEL` | `deepseek-v4.1-flash-1214[1m]` | 主模型：DeepSeek V4.1 Flash 1214，用满 100 万 token 上下文。 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | `MiniMax-M4[1m]` | 选 Opus 时，由 MiniMax M4 回答。 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | `deepseek-v4.1-flash-1214[1m]` | 选 Sonnet 时，用主模型。 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `deepseek-flash` | 后台的小任务，比如给会话起名字。 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | `deepseek-flash` | 子代理也跑在 DeepSeek 上。 |
| `CLAUDE_CODE_EFFORT_LEVEL` | `max` | 每个任务都用最深的思考强度。 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | `786432` | 对话接近 768K token 时才压缩，而不是 200K 就压缩。 |
| `CLAUDE_CODE_DISABLE_ARTIFACT` | `1` | 关掉 Artifact 工具，DeepSeek 不接受它。 |

想换别的模型，把 `ANTHROPIC_MODEL`、`ANTHROPIC_DEFAULT_SONNET_MODEL` 这两条主模型设置里的 `deepseek-v4.1-flash-1214` 改成那个模型的 ID（[价格页](https://haryai.com/zh/pricing?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)上有），`[1m]` 保留。

想改回去，用备份把 `~/.claude/settings.json` 还原，或者从 env 里删掉这些条目，再开一个新会话。

详见 [在 Claude Code 里用 DeepSeek](https://haryai.com/zh/deepseek-claude-code?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## 让 AI 帮你配

把下面其中一段发给 Codex 或 Claude Code（或你平时用的 AI 助手），先把 `<your HaryAI key>` 换成你自己的 key。它会先备份配置文件再改，最后告诉你怎么改回去。

Codex：

````text
请帮我把这台电脑上的 Codex 配置成使用 HaryAI。
完整的配置说明在 https://haryai.com/zh/docs/codex，有拿不准的地方先读这一页。

1. 先备份 ~/.codex/config.toml（复制成 ~/.codex/config.toml.bak）。如果 ~/.codex/config.toml.bak 已经存在，就保留它，不要覆盖。如果 ~/.codex/config.toml 不存在，就新建一个。
2. 把下面这些设置合并进这个文件。已经有同名设置的，只改它的值。第一个方括号标题之前的那几行设置，也要放在文件里第一个方括号标题的前面。方括号标题（比如 [features]）在文件里只能出现一次：文件里已经有这个标题的，把设置加到它下面，不要再写一遍。其他设置都不要动，最后确认文件是有效的 TOML。

```toml
model = "deepseek-flash"
model_provider = "haryai"
forced_login_method = "api"
model_reasoning_effort = "high"

[model_providers.haryai]
name = "HaryAI"
base_url = "https://api.haryai.com/v1"
wire_api = "responses"
experimental_bearer_token = "<your HaryAI key>"
model_catalog_url = "https://api.haryai.com/v1/models"

[features]
image_generation = false

[memories]
extract_model = "deepseek-flash"
consolidation_model = "deepseek-flash"
```

3. 安装 HaryAI 插件，用来出图和出视频（Codex 自带的图片工具在 HaryAI 上用不了）：运行 codex plugin marketplace add haryai-com/plugins，再运行 codex plugin add haryai@haryai。如果其中一步失败（比如找不到 codex 命令，或者没有 git），就下载 https://github.com/haryai-com/plugins/archive/refs/heads/main.zip 并解压，把里面 skills 文件夹下的两个文件夹（haryai-media 和 haryai-models）复制到 ~/.codex/skills。然后新建 ~/.haryai/key 这个文件，里面只写上面配置里的 key，不带引号，存成纯文本（UTF-8）。插件会从这里读取 key。
4. 最后告诉我：完全退出 Codex 再重新打开，发一条简短的消息，看有没有回复。
5. 再告诉我怎么改回去：用备份文件恢复，运行 codex plugin remove haryai@haryai（或者从 ~/.codex/skills 删除 haryai-media 和 haryai-models），然后重新打开 Codex。如果这台电脑上没有别的 Agent 在用 HaryAI，再删除 ~/.haryai/key。
````

Claude Code：

````text
请帮我把这台电脑上的 Claude Code 配置成使用 HaryAI。
完整的配置说明在 https://haryai.com/zh/docs/claude-code，有拿不准的地方先读这一页。

1. 先备份 ~/.claude/settings.json（复制成 ~/.claude/settings.json.bak）。如果 ~/.claude/settings.json.bak 已经存在，就保留它，不要覆盖。如果 ~/.claude/settings.json 不存在，就新建一个，内容只写 {}。
2. 把下面这些条目加进文件里的 "env"。已经有同名条目的，只改它的值；其他设置都不要动，保持文件是合法的 JSON。

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://api.haryai.com",
    "ANTHROPIC_AUTH_TOKEN": "<your HaryAI key>",
    "ANTHROPIC_MODEL": "deepseek-v4.1-flash-1214[1m]",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "MiniMax-M4[1m]",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "deepseek-v4.1-flash-1214[1m]",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "deepseek-flash",
    "CLAUDE_CODE_SUBAGENT_MODEL": "deepseek-flash",
    "CLAUDE_CODE_EFFORT_LEVEL": "max",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "786432",
    "CLAUDE_CODE_DISABLE_ARTIFACT": "1"
  }
}
```

3. 最后告诉我：在 Claude Code 里开一个新会话，发一条简短的消息，看有没有回复。
4. 再告诉我怎么改回去：用备份文件恢复，然后开一个新会话。
````

## Claude Desktop

Claude Desktop 只认 Claude 的模型名，所以要靠 CC Switch 建一个对应关系，把请求转给 DeepSeek 和 MiniMax。配好后 Cowork 和 Code 默认用 DeepSeek V4.1 Flash 1214（`deepseek-v4.1-flash-1214`），模型菜单里按各自的名字列出 `deepseek-v4.1-flash-1214`、`deepseek-flash`、`MiniMax-M4`，每个对话都可以选。请求经过你电脑上的 CC Switch 转发，用 Claude Desktop 的时候 CC Switch 要一直开着。这样配不会影响 Claude Code。

详见 [在 Claude Desktop 里用 DeepSeek](https://haryai.com/zh/deepseek-claude?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## 用 CC Switch 一键导入

CC Switch 是一个免费应用，用来切换 Codex、Claude Code 和 Claude Desktop 连接的服务。从它的 GitHub 发布页下载安装。

1. 在 HaryAI 的我的账户里点 key 旁边的「显示」，再点「导入到 Codex」「导入到 Claude Code」或「导入到 Claude Desktop」。
2. CC Switch 会打开，确认后把这个工具切到 HaryAI，再重启它。

Codex 默认用 DeepSeek V4.1 Flash 1017。想用 DeepSeek V4 Pro，就在 CC Switch 里打开 Codex，点 HaryAI 卡片上的铅笔按钮，在「默认模型」里填 `deepseek-v4-pro`，点「保存」，再重新打开 Codex。Codex 自己的模型菜单显示「自定义」，不用管它：在那里选的模型会发到 OpenAI，请求会失败。

它只写入需要的设置。想改回去，在 CC Switch 里把工具切回原来的服务就行。详见 [配置指南](https://haryai.com/zh/help/setup?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## 其他工具和你自己的代码

能填 API key 和接口地址的工具都能用（Cline 等）。填上你的 HaryAI key，模型名填 `deepseek-flash` 或 `deepseek-v4-pro`。

| 格式 | 接口地址 |
|---|---|
| OpenAI（Chat Completions、Responses） | `https://api.haryai.com/v1` |
| Anthropic（Messages） | `https://api.haryai.com`（客户端会自己加上 `/v1/messages`） |

所有接口都用 `Authorization: Bearer <HARYAI_KEY>` 鉴权。

```sh
curl https://api.haryai.com/v1/chat/completions \
  -H "Authorization: Bearer $HARYAI_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek-flash","messages":[{"role":"user","content":"Hello"}]}'
```

用 OpenAI 和 Anthropic SDK 的 Python、Node 示例见 [DeepSeek API](https://haryai.com/zh/deepseek-api?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## 价格

### 按量付费

下表是每百万 token 的美元价格。北京时间周一至周五 9:00 到 12:00、14:00 到 18:00 为高峰时段，其他时间两个 Flash 版本都按半价计费。V4 Pro 全天同价。

| 模型 |   | 输入（缓存命中） | 输入（缓存未命中） | 输出 |
|---|---|---|---|---|
| DeepSeek V4.1 Flash 1017 | DeepSeek 高峰时段 | $0.006 | $0.3 | $1.2 |
|  | DeepSeek 低峰时段 | $0.003 | $0.15 | $0.6 |
|  | 标准线路，高峰时段 | $0.003 | $0.135 | $0.54 |
|  | 标准线路，其余时段 | $0.0015 | $0.0675 | $0.27 |
| DeepSeek V4 Pro | DeepSeek 高峰时段 | $0.044 | $1.32 | $3.96 |
|  | DeepSeek 低峰时段 | $0.022 | $0.66 | $1.98 |
|  | HaryAI | $0.022 | $0.594 | $1.782 |
| DeepSeek V4.1 Flash 1214 | DeepSeek 高峰时段 | $0.006 | $0.3 | $1.2 |
|  | DeepSeek 低峰时段 | $0.003 | $0.15 | $0.6 |
|  | 标准线路，高峰时段 | $0.0036 | $0.18 | $0.72 |
|  | 标准线路，其余时段 | $0.0018 | $0.09 | $0.36 |

可以充 $10 / $25 / $50 / $100 / $250，余额自购买起 6 个月内有效。价格以美元计，结账时 Stripe 会显示你所在地货币的金额。

完整价格表见 [DeepSeek API 价格](https://haryai.com/zh/deepseek-api-pricing?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)。

## 常见问题

### Claude Code 怎么接 DeepSeek V4？

在 `~/.claude/settings.json` 的 `env` 里把 `ANTHROPIC_BASE_URL` 设成 `https://api.haryai.com`，`ANTHROPIC_AUTH_TOKEN` 设成你的 HaryAI key，把 `ANTHROPIC_MODEL` 和 `ANTHROPIC_DEFAULT_SONNET_MODEL` 填成 `deepseek-v4.1-flash-1214[1m]`（想用别的模型，就填[价格页](https://haryai.com/zh/pricing?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)上那个模型的 ID），`ANTHROPIC_DEFAULT_OPUS_MODEL` 填成 `MiniMax-M4[1m]`。完整配置见上面的 [Claude Code](#claude-code) 一节。改完开一个新会话。

### Codex 怎么配置 DeepSeek？

在 `~/.codex/config.toml` 里加一个 model provider，`base_url = "https://api.haryai.com/v1"`，`wire_api = "responses"`，填上你的 HaryAI key，再设 `forced_login_method = "api"`，`model` 填 `deepseek-flash` 或 `deepseek-v4-pro`。完整配置见上面的 [Codex](#codex) 一节。改完完全退出 Codex 再打开。

### ChatGPT 里能用吗？

只能在 Codex 里用：ChatGPT 桌面版里的 Codex、Codex 命令行和 IDE 插件，用 API key 登录，不用 ChatGPT 账号。网页版 ChatGPT、ChatGPT Classic 和手机 App 不支持。

### 需要 Claude 订阅、ChatGPT 账号或 DeepSeek 账号吗？

都不需要。Claude Code 和 Codex 用你的 HaryAI key 登录，通过这个 key 调用 DeepSeek 的模型。HaryAI 是独立的服务，和 DeepSeek 没有隶属关系。

### 为什么 Claude Code 里还显示 Opus、Sonnet、Haiku？

那是 Claude Code 自带的名字。按这些设置，Sonnet 和 Haiku 由 DeepSeek 回答，Opus 由 MiniMax M4 回答。

### 原来的项目和会话还在吗？

Claude Code 里都在，只有上面那些条目会变。Codex 切换之后，之前的会话可能像是不见了，其实没有删：Codex 把 ChatGPT 登录时的会话和 API key 下的会话分开存，只显示和当前设置对应的那一份。

### Claude Desktop 不用 CC Switch 能配吗？

不能。Claude Desktop 只认 Claude 的模型名，要用 DeepSeek 或 MiniMax 的模型，得靠 CC Switch 建的对应关系。Claude Desktop 默认用 DeepSeek V4.1 Flash 1214（`deepseek-v4.1-flash-1214`）。

### DeepSeek V4 Pro 和 V4.1 Flash 选哪个？

大多数情况用 `deepseek-flash`：更便宜，也能读图。推理更难的任务用 `deepseek-v4-pro`，它只支持文字。这些模型的上下文都是 100 万 token，最长输出都是 38.4 万 token。切换只改一项设置，就是模型名。

### 在 Codex 或 Claude Code 里，DeepSeek 能看截图吗？

DeepSeek V4.1 Flash 支持图片输入，DeepSeek V4 Pro 不支持。

### DeepSeek V4 Flash 去哪了？

已经下线。旧模型名还能用，由 V4.1 Flash 按 Flash 的价格回答。

### DeepSeek V4 每百万 token 多少钱？

HaryAI 高峰价：DeepSeek V4.1 Flash 1017 输入 $0.135，输出 $0.54，输入缓存命中 $0.003；DeepSeek V4 Pro 输入 $0.594，输出 $1.782，输入缓存命中 $0.022；DeepSeek V4.1 Flash 1214 输入 $0.18，输出 $0.72，输入缓存命中 $0.0036。DeepSeek 官方价是 V4.1 Flash 输入 $0.3、输出 $1.2，V4 Pro 输入 $1.32、输出 $3.96。也就是官方价 45 折。

### 大额充值有更多折扣吗？

有。写信到 support@haryai.com，可以直充，折扣更多。

### 余额会过期吗？

充值起 6 个月内有效，需要延期可以联系 HaryAI。

### 余额用完会怎样？

请求会被拒绝，返回 403 `insufficient_user_quota`，充值后恢复。余额快用完时 HaryAI 会发邮件提醒。

### 有频率限制吗？

HaryAI 不限制每分钟请求数。预计流量很大时，请先发邮件到 support@haryai.com。

### 只有程序员能用吗？

不是。Codex 和 Claude Code 也能写文档、改表格、做幻灯片，换成 DeepSeek 一样能做。

### 报错是什么意思？

| Status | Code | Meaning | What to do |
|---|---|---|---|
| 401 | (empty) | Missing or invalid key (`Invalid token`) | Check the key on the account page |
| 400 | `model_not_found` | The model name is not available to your account | Use a model name from the table above |
| 503 | `model_not_found` | The model is available to you but can't be served right now | Retry later |
| 403 | `insufficient_user_quota` | Balance too low for this request | Top up |
| 429 | varies | The model provider is busy | Wait a few seconds and retry |
| 5xx | varies | The model provider failed | Retry |

401 是 key 缺失或无效，到我的账户里重新复制；`model_not_found` 返回 400 是模型名不对，返回 503 是暂时用不了，稍后重试；403 `insufficient_user_quota` 是余额不够，充值；429 是模型服务商繁忙，过几秒重试。错误信息结尾有 `(request id: …)`，问失败的请求时把这个 id 发到 support@haryai.com。

## 相关

- [seedance-2.5-api](https://github.com/haryai-com/seedance-2.5-api)：用同一个 HaryAI key 和余额调用 Seedance 2.5 视频模型。
- [seedance-skill](https://github.com/haryai-com/seedance-skill)：在 Claude Code 或 Codex 里直接用 Seedance 2.5 做视频。
- [nano-banana-api](https://github.com/haryai-com/nano-banana-api)：用 OpenAI 图片接口或 Gemini 原生格式调 Nano Banana 2.1 和 2。

## 链接

- [在 Codex 里用 DeepSeek](https://haryai.com/zh/deepseek-codex?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)，[在 Claude Code 里用 DeepSeek](https://haryai.com/zh/deepseek-claude-code?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)，[在 Claude Desktop 里用 DeepSeek](https://haryai.com/zh/deepseek-claude?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)，[配置指南](https://haryai.com/zh/help/setup?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)
- [DeepSeek API 价格](https://haryai.com/zh/deepseek-api-pricing?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)，[V4 Pro 和 V4.1 Flash 对比](https://haryai.com/zh/deepseek-v4-pro-vs-flash?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)
- [在你的应用里调用 DeepSeek API](https://haryai.com/zh/deepseek-api?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)，[注册](https://haryai.com/zh/signup?utm_source=github&utm_medium=readme&utm_campaign=deepseek-codex-claude-code)
- [对话接口文档](https://haryai.com/docs/api.md)，[llms.txt](https://haryai.com/llms.txt)

## 许可

MIT，见 [LICENSE](LICENSE)。

价格截至 2026-12-20。

<!-- 2026-12-20 由 HaryAI 的价格目录、配置页源码和 https://haryai.com/docs/api.md 生成，请勿手改。 -->
