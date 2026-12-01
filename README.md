# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.332` → `2.1.333`**（**268 条改动**）
> 本包只含 Claude Code 本体；模型配置直接写 `~/.claude/settings.json`（见第五节）

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.333-linux-x86_64.tar.gz` | 完整离线包（**186 MB**，解包后 405 MB） |
| `claude-offline-2.1.333-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含完整更新说明**） |

```
sha256 = 9d31107f3e9d35779db9227e05389fb9697078f4a02c5f9941b43af21d684067
```

---

# 第一部分：更新说明（2.1.332 → 2.1.333）

## 改动规模

| 指标 | 数值 |
|---|---|
| 二进制 | 402,325,736 → **414,204,472 B**（**+11.3 MB**） |
| changelog | **271 行 / 268 条** |

## ⭐⭐⭐ 与你（网关 + 内网 + headless）最相关的 8 条

| # | 变更 | 说明 |
|---|---|---|
| 1 | **修「流式响应在某些代理后面以解压错误结束」** | **直接命中你的网关** —— 之前隧道式代理切坏压缩流会整轮失败 |
| 2 | **修「首个提示 / 子代理 / `-p` 在 `git status` 极慢或卡住时等 10 分钟」** | **NFS 场景**：现在 30 秒后继续 |
| 3 | **修「读较大文件、大 MCP 结果、`@` 提及、`/context` 在 token 计数请求无响应时挂 10 分钟以上」** | **内网 + 大文件** |
| 4 | **修「Linux 上构建等命令大量创建/删除文件时，内存涨到数 GB 且 CPU 100%」** | 大仓库 / NFS |
| 5 | **修「mTLS 客户端证书续期/新增后没传到模型请求」**（服务器返回 HTTP 400 证书页时）；证书错误现在会说该查什么 | **内网 mTLS 双向认证** |
| 6 | **修「规则/技能/命令/agents 用 Windows 换行时，头部含未加引号的冒号或通配符会被忽略」** | 在 Windows 上编辑过的配置传到 Linux 会被静默失效 |
| 7 | **修「网关的 400 错误（关于图片/PDF）把整个请求回显导致冻结」** | 网关 |
| 8 | **修「无 GET 流的 HTTP MCP 服务器在服务端/代理关闭响应流后挂 5 分钟」** | 网关 + MCP |

## ⚠️ 重要行为变更

| # | 变更 |
|---|---|
| 1 | **压缩后不再重新附加「上传的文件、下载内容、已保存的工具结果」** —— Claude 需要时会自己再读 |
| 2 | **`--allowedTools` / `--tools` 传多个值时，部分列表会导致启动中止** → 请用单个值：`--allowedTools "Read,Edit,Write"` |
| 3 | **SDK 会话在宿主消失且无子代理运行时会结束后台命令/监视/唤醒**（`CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS=0` 可关闭该行为） |
| 4 | `asyncRewake` 钩子连续快速退出会无限唤醒 → 现在连续 8 次后停止（`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` 可调） |
| 5 | 内置插件化：`/stickers`、`/radio`、spinner 提示与动词、示例提示、标签页忙碌标记现在**依赖内置插件运行**（`/plugin` 可关；`spinnerTipsOverride`/`spinnerVerbs` 仍生效） |
| 6 | Code Mode 现在在开启 OpenTelemetry **tracing** 时也可用（每次工具调用有自己的 span） |

## 一、稳定性 / 内存 / CPU（这批修得很实）

- 修「`claude -p` 在 macOS/Linux 上，管道读取方滞后时丢失成功运行输出的结尾」→ 现在最多等 30 秒并告警
- 修「`!` 命令在云/headless 会话里读取 stdin 时挂 10 分钟」
- 修「钩子（`-p`）、MCP 服务器或语言服务器不停打印大量输出时内存无界增长」
- 修「开启 OTel content logging 的长会话内存涨到数 GB」（收集器慢或宕机时更严重）
- 修「空闲会话文件监视导致高 CPU」（含 `FileChanged` 钩子在启动后才创建的目录上）
- 修「语言服务器在空闲或长命令运行时重发诊断 → 内存增长并在下一轮冻结」
- 修「Ctrl+O 打开 transcript 时，含数千条 IDE 诊断的文件导致冻结与高内存」
- 修「Code Mode 大量大 MCP 结果/命令输出时的内存」
- 修「工作流脚本在紧循环里打日志吃掉数 GB 内存」
- 修「`/nix/store` 或 home-manager 等超大忙碌目录被设置文件链接时，空闲会话高 CPU」
- 修「启动文件里卡住的 shell 在 Claude Code 退出后残留，常占满一个核」
- 修「被已完成任务唤醒的空闲后台会话永不回收，进程跑好几天」
- 修「`claude remote-control` 每秒把整个状态块写进日志/journal」
- 修「多张超大图片同时读取时的高内存」
- 修「Grep 匹配大量文件且设了 Read deny 规则时冻结」

## 二、其他重要修复

- 修「`/model` 与 SDK 模型切换在 API 第一次返回 `overloaded` 时就失败」→ 现在重试最多 2.5 秒
- 修「`CLAUDE_CODE_RESUME_INTERRUPTED_TURN` 在无存储提示/回复的会话里发出无人请求的请求」
- 修「`awsAuthRefresh`/`gcpAuthRefresh` 登录在超时、取消或退出时被当作已完成」
- 修「后台会话在 `/background` 或唤醒后因模型错误失败」（`--model default` 或受阻的 `--model sonnet` 解析到账号没有的模型时）
- 修「插件语言服务器启动中退出或静默导致整轮挂住」→ 退出立即失败，静默默认 60 秒放弃
- 修「一个插件的 MCP 服务器拿到同名另一个服务器的工具描述」
- 修「`/rewind` 在编辑失败后被放回的文件上删文件」
- 修「排队消息在按 Esc 中断工具时被发出且不带该工具结果」
- 修「两个会话同时下载插件市场导致失败或装了一半」
- 修「WSL/Windows 上剪贴板无响应时提示停在 `Pasting…` 且忽略回车」
- 修「`Edit` 静默丢掉奇数字节 UTF-16LE 文件最后一个字节」→ 现在拒绝该文件
- 修「被删除的任务在批量删除关联任务时复活」
- 修「`sendMessage` 对 agent teams 给出误导」（忙碌 teammate 在其回合结束时才读）
- 修「云/Remote Control 会话在短暂服务暂停时消息失败」→ 现在最多等 1 分钟重试
- 修「Claude Desktop 只读侧聊（如 WSL 会话）忽略语言设置」
- 修「Windows 上某些安全软件导致崩溃」
- 修「Google Agent Platform 上凭据可执行文件缺失/被杀时请求挂住」
- 新增：`/code-review` 支持 `REVIEW.md`；工作流可停止单个 agent；网关 429 加 `error.details.error_code: spend_limit_reached`
- 新增：`CLAUDE_CODE_DISABLE_POWERSHELL_PARSER_OVERLAP=1`（Windows，避免两个 PowerShell 解析器并行）

## 三、模组（mods）API 大幅扩展

新增约 40 项 mod 能力（`$.fs.remove`/`rename`/`copy`、`$.store` 比较并交换、`$.session.load`、`$.session.waitUntil`、`$.model.stream`、`$.http.stream`、`ui.key` 事件、`session.state` 事件、`CommandRow`/`Placeholder`/`Ask` 渲染点等）。**如果你不写插件，这部分可忽略。**

---

# 第二部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.333（原生二进制，395.0 MB） | 官方 CDN 产物，sha256 `d8b4eb85…967b` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = d8b4eb85b7df544a72d690779048ec5eff60c1475f00cdd4f73d0c473634967b
            size   = 414,204,472 bytes
```

> **下载方式**：国内镜像获取（首次成功），再**按官方 manifest 逐字节校验通过**，
> 并随包附带官方 `manifest.json`（2,101 B）。

## 二、目标机要求

| 项 | 要求 |
|---|---|
| 架构 / 系统 | **Linux x86_64** |
| **glibc** | **无要求** —— 跑在自带运行时上（内核 ≥ 2.6.32） |
| **图形界面** | **不需要** —— 纯 CLI |
| 系统 Node | **不需要** |
| 必备命令 | 安装：`bash`、`tar`、`gzip`、`sha256sum`；运行：任意 `/bin/sh` |
| root | **不需要** |
| 网络 | 安装**不需要**；运行时需要能访问你配置的模型端点 |

> 已实测：用 tmpfs 一次性盖住系统 `/usr/lib/x86_64-linux-gnu` 与 `/usr/lib64`
> （掩蔽后两处条目数均为 0，系统 ELF 全部无法启动 —— `/usr/bin/true` 退出码 127）后，
> Claude Code 靠随身运行时里的 loader 仍能正常运行。
> 启动器 shebang 是 `#!/bin/sh`（实测 `dash` 可跑，目标机不必装 bash）。

## 三、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.333-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.333-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.333 (Claude Code)
```

## 四、常用参数

```bash
bash install-offline.sh --link           # 省 395MB（符号链接，但离线包不能删）
bash install-offline.sh --system-glibc   # 用目标机 glibc（需 ≥2.26）
bash install-offline.sh --force          # 覆盖已安装（会先备份）
bash install-offline.sh --no-path        # 不改 shell rc
```

## 五、配置模型端点

```bash
mkdir -p ~/.claude
cat > ~/.claude/settings.json <<'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://内网网关地址:端口",
    "ANTHROPIC_AUTH_TOKEN": "你的密钥",
    "ANTHROPIC_MODEL": "模型名"
  }
}
EOF
chmod 600 ~/.claude/settings.json      # 内含密钥，收紧权限
```

- `ANTHROPIC_BASE_URL` 必须**内网可达**。
- 若网关用 API Key，键名换成 `ANTHROPIC_API_KEY`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`，
  或精确设定 `"CLAUDE_CODE_MAX_CONTEXT_TOKENS": "<数值>"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 若用沙箱且想免提示：加 `"sandbox": {"autoAllowBashIfSandboxed": true}`。
- 内网链路慢：可设 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS": "600000"`。

> **离线安装 ≠ 离线调用模型**。

## 六、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.333   # 二进制 395.0 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**401 MB**（含 5.9 MB 运行时）。

## 七、卸载

```bash
rm -rf ~/.local/share/claude ~/.local/bin/claude ~/.claude.json
# 想连模型配置一起清：rm -rf ~/.claude
# 再删掉 ~/.bashrc 里 "# >>> claude-code >>>" ~ "# <<< claude-code <<<" 之间的行
```

## 八、注意事项

1. `claude` 首次交互运行会尝试登录 Anthropic 官方账号；内网请改用 API Key + 自建 `BASE_URL`。
2. 随身运行时只解决 **glibc 版本**问题，不改变架构与内核要求（x86_64、内核 ≥ 2.6.32）。
3. 已自动写入 `DISABLE_AUTOUPDATER=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`。
4. **升级**：`bash install-offline.sh --force`（先备份旧目录），`~/.claude/settings.json` 会沿用。
5. **本版修了代理后解压错误、NFS 慢导致 10 分钟等待、mTLS 证书续期、Windows 换行配置文件**等问题，建议升级。
6. 升级后留意：**压缩后不再自动重附文件**；若脚本依赖旧行为需调整。

## 九、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.333-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.333-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.333-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
