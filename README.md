# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.353` → `2.1.355`**（AOT 构建，**2.1.354 为实质版本（约 160 条）**；2.1.355 仅 "Bug fixes and reliability improvements"）
> ⚠️ 本版引入了**新默认模型 Opus 5.6 / Sonnet 5.6** 及多条行为变更，请先看第二节。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.355-linux-x86_64.tar.gz` | 完整离线包（**162 MB**，解包后 321 MB） |
| `claude-offline-2.1.355-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = 57737161369921752d2439fb839f22cf682ca953fd4fdf06ddd1c307dbbded72
```

---

# 第一部分：兼容性与环境要求（部署前必读）

## 一、硬性要求（逐项实测）

| 项 | 要求 | 依据 / 实测 |
|---|---|---|
| 架构 | **x86-64** | ELF `Machine: x86-64` |
| **CPU 指令集** | **SSE4.1 及以上**（Penryn/Nehalem，2008+）；**不需要 AVX/AVX2** | 反汇编采样 |
| **内核** | **≥ 3.2.0** | ELF ABI tag |
| glibc | 最高只需 `GLIBC_2.26`（随身运行时 2.31 足够） | `readelf -V` |
| libstdc++ | 二进制**不依赖** | `readelf -d` |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~355 均复检） |
| 内存 | `--version` ≈ 28 MB；`--help` ≈ 92 MB | `/usr/bin/time -v` |
| **`vm.overcommit_memory`** | **不能是 2** | 官方 changelog；本机为 0，未实测 |
| **seccomp** | 需允许 `personality` 系统调用 | 2.1.347 已修拦截时崩溃 |

## 二、安全加固环境：比旧版更友好 ✅

`GNU_STACK=RW`（无需可执行栈）、有 `GNU_RELRO`、**AOT 去掉 JIT 故不需要 W^X**、未使用 `io_uring`。

## 三、前后版本兼容（实测全部通过）✅

新版写配置 → 旧版读（降级）✅；旧版写配置 → 新版读（升级）✅；两版本并存共用 runtime ✅。

## 四、⚠️ 服务器部署的风险点

| # | 风险 | 应对 |
|---|---|---|
| 1 | **NFS 家目录会变慢** | 本地盘更快（`--help` 87→32 ms）；网络盘明显变慢（9p 上 `--version` 34→221 ms）。**建议装到本地盘** |
| 2 | **栈限制** | 部署前查 `ulimit -s`，必要时 `ulimit -s 8192` |
| 3 | **`vm.overcommit_memory=2`** | 部署前 `sysctl vm.overcommit_memory`（应 0 或 1） |
| 4 | **无 JIT → 重计算变慢** | 插件大量计算时明显 |
| 5 | **内部 CA 证书（2.1.347 起更严）** | 根/中间证书须标记为 CA 且用途不限 |
| 6 | **代理规则要匹配 `/v1/messages` 前缀** | 2.1.352 起部分请求走 `/v1/messages/` 子路径 |
| 7 | **本版默认模型变为 5.6** | 若你的网关/云平台没有 5.6，需显式固定模型（见第二节第 1 条） |

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.355-linux-x64 --version
# 期望: 2.1.355 (Claude Code)
```

---

# 第二部分：更新说明（2.1.353 → 2.1.355，161 条）

## ⭐⭐⭐ 最需要注意：新默认模型 Opus 5.6 / Sonnet 5.6（2.1.354）

| 变更 | 说明 |
|---|---|
| **新增 Claude Opus 5.6（`claude-opus-5-6`）** | 大多数套餐/提供商上的**默认 Opus 模型**；1M 上下文，$4/$20 per Mtok |
| **新增 Claude Sonnet 5.6（`claude-sonnet-5-6`）** | 大多数套餐/提供商上的**默认 Sonnet 模型**；1M 上下文，$2/$10 per Mtok |
| 已保存的 Opus 5.5 / Sonnet 5.5 选择 | **自动迁移到 5.6**（Enterprise 需管理员允许）；settings 里的模型 ID 不变。想回退用 `/model claude-opus-5-5` |
| **effort 默认从 medium 开始**（5.6） | 为 5.5 保存的 effort 档位或 auto-compact 窗口**不会带过来**，需用 `/effort` 或 `/autocompact` 重设 |
| **Enterprise 上 5.6 默认关闭** | 管理员可开启；默认仍是 Opus 5.5 |
| **Claude apps gateway 仍停在 5.5 模型** | `auto_include_builtin_models` 不含 5.6；**管理员在 `models` 里列出前会被拒绝** —— **经网关的用户请留意** |
| **默认 Opus 改为需要数据保留的模型** | 除非组织已确认零数据保留（ZDR）；要留在 Opus 5.5 设 `ANTHROPIC_DEFAULT_OPUS_MODEL` |
| **Bedrock / Vertex / Foundry 默认模型切换** | 若账号没有新模型配额：请求可能**失败或挂起**，需设 `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL`；Bedrock EU/JP/AU 暂留旧模型，`ANTHROPIC_BEDROCK_REGION_PREFIX=global` 可切全局 profile |
| **Microsoft Foundry 默认改为 Sonnet 5.6** | 需部署 `claude-sonnet-5-6`，或用 `ANTHROPIC_DEFAULT_SONNET_MODEL` 指向已部署模型 |
| **fast 模式** | 终端与 VS Code 中新会话若开了 fast 且 5.6 不能跑 fast，会留在 Opus 5.5；在模型菜单手动选 5.6 可切换 |

## ⚠️ 其他行为变更 / 破坏性变更

| # | 变更 |
|---|---|
| 1 | **`sonnet`（Sonnet 5.6）在 `CLAUDE_CODE_EXTRA_BODY` 把 thinking 设为 `disabled` 或 `between_tools` 时报错**；去掉该设置或固定 Sonnet 5.5 |
| 2 | **MCP 登录恢复为由浏览器完成**，不再有 2.1.353 加的第二问 |
| 3 | **`mcp_tool` 钩子在服务器重启/连接断开时改为重试**（可能执行两次），失败才阻断；`"onFailure": "block"` 可保持阻断 |
| 4 | **托管 `PostToolUse` 钩子**：失败的工具调用被改写输出后**仍保持错误**，不能变成成功 |
| 5 | **Bedrock 在关闭 beta 或流失败后改为最多等 15 分钟、减少重试**（除非设 `CLAUDE_CODE_RETRY_WATCHDOG`）；`CLAUDE_STREAM_IDLE_TIMEOUT_MS=300000` 可还原 |
| 6 | **从 npm 安装的插件需要 npm 7+**；包装 `npm` 的脚本须透传 `NODE_OPTIONS` 且工作目录不变 |
| 7 | **`forceLoginOrgUUID` + `forceRemoteSettingsRefresh`**：部分来自其他组织的登录不再能启动；需 `claude auth logout` 再 `claude auth login` |
| 8 | **`/rewind` 保留当前权限模式**（恢复或 `/branch` 之前的提示）；plan 模式的提示仍会打开 plan 模式 |
| 9 | **`@` 提及不再包含指向项目外的部分符号链接**；要附上需给目标文件加 `Read` 允许规则 |
| 10 | **移除输入框上方的 "Sandbox blocked" 行**：被拦站点显示在被拦命令下方，后台命令结束的提示给出数量 |
| 11 | **`SubagentStop` 钩子**：回退 2.1.353 允许其阻断/读取结构化输出的改动；改用 `StructuredOutput` 的 `PreToolUse` 钩子 |

## ⭐⭐ 与你（网关 / NFS / Linux / 关遥测）最相关的 10 条修复

| # | 修复 |
|---|---|
| 1 | **修「经 sshfs 保存时，服务器无法存入新内容会清空或损坏文件」→ 现在保存失败并保留旧文件** —— **NFS/网络盘直接命中** |
| 2 | **修「某些网关后，命令输出 NUL 字节（如 `find -print0`）导致之后每条消息都失败」** —— **网关** |
| 3 | **修「`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 设置或流失败后，Bedrock 的长回答永远不到、或 5 分钟后放弃并重发」** |
| 4 | **修「auto 模式在跟踪分支很多的仓库里，每次工具调用都涨内存」** —— NFS/大仓库 |
| 5 | **修「`claude -p` 与 Agent SDK 会话重启后 prompt cache miss」**（系统提示里图表提示时有时无导致） |
| 6 | **修「没有 `~/.bashrc`/`~/.zshrc` 的账号上，Bash 命令里找不到 `module`、`ml`、`spack`」** —— Linux 服务器/HPC |
| 7 | **修「配置目录只读时 `SessionStart`、`Setup`、`CwdChanged`、`FileChanged` 钩子被跳过」** —— 沙箱/只读环境 |
| 8 | **修「Linux 上多会话同时运行时，沙箱命令有时无法启动」** |
| 9 | **修「网关后 auto 模式误把大写 `END_TURN` 的 stop reason 当异常而阻断安全动作」** |
| 10 | **修「`/usage` 统计的 token 总量是实际 2~3 倍」**（现在每个响应只计一次；磁盘上仍有 transcript 的日期会修正） |

## 一、其他重要修复

- 修「`claude -p --json-schema` 与工作流 agent 在内容过滤器拦截回复时仍报成功」（2.1.353 回归）
- 修「npm 更新在 Linux/macOS 上家目录路径含反斜杠时失败」（2.1.353 回归）
- 修「`/code-review --base <branch>` 经常审查该分支而非你自己的改动」（2.1.349 回归）
- 修「auto 模式下只限 Read/Grep/Glob 的子代理会收到你最近的消息」（2.1.347 回归）
- 修「删除后台会话时连带删掉另一已停会话在其内启动的 worktree 与未提交改动」
- 修「使用独立 worktree 的后台子代理在未改动任何内容、又在用量上限或轮次上限后恢复时，编辑了主 checkout」
- 修「多个 agent 同时结束时，已完成 agent 的 worktree 与分支有时残留」
- 修「`~/.claude/projects` 里坏链接或文件导致对话无法保存时，终端警告来迟或不出现」
- 修「排队斜杠命令（如 `/clear`）后再输入消息，按 Up 把两者合并导致消息未发送」
- 修「`claude -p` 在后台子代理回报前有时提前退出」
- 修「`claude -p` 在调度唤醒仍保持运行时，10 分钟后停掉后台子代理与工作流」
- 修「`claude -p` 后台工作已结束后仍保持打开」
- 修「`claude -p` 等待后台工作时被 SIGTERM/Ctrl+C 停止却不打印回复」
- 修「`claude -p` 在用量上限更新到达后以 `No messages returned from query` 退出 1」
- 修「`claude -p --json-schema` 在 `--agent` 指定带 `tools` 列表的 agent 时不返回结构化输出」
- 修「云会话中超过 2 分钟的子代理丢失自身子代理的结果」
- 修「云会话在回复中途被关闭后 Claude 盲目重复工具调用」
- 修「请求的子代理超过并发上限时 Claude 停下来问怎么办」→ 现在等有空位再启动
- 修「Ctrl+X Ctrl+K 停掉所有 agent 后 Claude 有时立刻又启动下一批」
- 修「桌面/VS Code/云会话里，你发后续消息后子代理的 web 搜索限额未重置」
- 修「`claude stop`/`attach`/`logs`/`respawn`/`rm` 不接受 `/status` 显示的完整 session ID」
- 修「`claude agents` 回复框在列表重排时关闭，把剩余回复发给别的会话」
- 修「会话在两个窗口打开时提醒与 `/loop` 跑两次」
- 修「`/goal` 进行中时 Claude 有时自行重启」（按 Esc 后 1 分钟内，或关闭自动继续后用量重置的检查点）
- 修「云/Remote Control 会话中带文件发送 `/goal` 不设置目标或丢失文件」
- 修「`claude --model default` 在默认模型未启用时于 Bedrock/Agent Platform/Foundry 失败」
- 修「模型别名与 `--fallback-model`/`fallbackModel` 全部不可用时回合失败」→ 现在用旧版本模型
- 修「`model: opus`/`sonnet` 的技能与命令在 `availableModels` 只允许旧版本时用了会话模型」
- 修「Bedrock/Vertex 上提示可升级模型时，选 Yes 可能把固定模型移到其他区域」
- 修「`/model` 在第三方提供商上按 Enter 会把保存的别名（`sonnet`、`opus[1m]`）替换成固定 ID」
- 修「Foundry/Bedrock Mantle 上在 `/model` 选 Sonnet 后新会话因最新 Sonnet 不可用而失败」
- 修「网关只在提供商 ID 下列出模型（如 `eu.anthropic.claude-opus-5-5`）时请求失败」
- 修「登录中途过期并用 `/login` 续期后，默认模型会话有时切换模型」
- 修「把会话移到后台或用 `--continue`/`--resume` 后，会话停留在技能/命令的 `model` 上」
- 修「关闭 fast 模式后回合剩余部分和子代理仍在用 fast」
- 修「Foundry/Vertex 上长回复在服务器仍发 keep-alive 时 5 分钟后被截断」
- 修「有图像到达不支持图像的模型后，每条消息和 `/compact` 都报 `does not support image input`」
- 修「读取/粘贴损坏 PNG 时报 API 错误，且旁边的好图被从对话丢弃」
- 修「某些 MCP 服务器用 Microsoft Entra ID 登录失败（Claude Code 多加了斜杠）」
- 修「无终端（CI 或 `ssh` 无 `-t`）运行 `claude mcp login` 会把 MCP 服务器登出」
- 修「`/mcp` 与 `claude mcp list/get/login` 在服务器返回错误页时显示原始 HTML」
- 修「`mcp_tool` 钩子在服务器会话刚过期时被跳过（主要在 `-p` 与 SDK）」
- 修「`SessionStart`、`Setup`、`CwdChanged`、`FileChanged` 钩子在配置目录只读时被跳过」
- 修「网关不提供默认模型时提示钩子无判定」
- 修「服务器托管设置新启用的插件在 VS Code/桌面 App 缓存旧设置时仍关闭」
- 修「带 `C:/` 路径且无参数名的 MCP deny/ask 规则缺少警告」
- 修「auto 模式在网关后 `END_TURN` 大写时阻断安全动作」
- 修「auto 模式对仅通过符号链接读取工作目录外文件的 `cp`/`sed -n` 询问权限」
- 修「auto 模式在多个并行子代理操作不同站点时让 Claude 重复 Chrome 操作」
- 修「auto 模式在跟踪分支很多的仓库里每次工具调用都涨内存」
- 修「Bedrock/Vertex/Foundry 与网关下不必要的 Bash 权限提示」
- 修「`/permissions` 有时不显示项目已保存的规则」
- 修「会话启动在 git 仓库外时，批准进入 worktree 后报 `Cannot enter an existing worktree`」
- 修「git 响应慢（如繁忙 Windows）时健康 worktree 被拒并建议删 `.git` 条目」
- 修「Bash 工具里 `grep` 在 `grep -vE '(^#|^\s*$)'` 等过滤下隐藏行或保留空行」
- 修「没有 `~/.bashrc`/`~/.zshrc` 的账号上 `module`/`ml`/`spack` 找不到」
- 修「macOS 上 `~/.zshrc` 配了 fnm 时 Claude Desktop Code tab 里 `fnm use` 无效」
- 修「长输出无法保存时未告知 Claude 被截断；Grep/Glob 结果被 Send now 打断时未说明是部分结果」
- 修「Linux 多会话并发时沙箱命令启动失败；macOS 上 Claude Code 被杀/崩溃后沙箱命令继续运行」
- 修「闲置会话在睡眠笔记本短暂唤醒时续期登录导致意外登出」
- 修「遗留的 `.oauth_refresh.lock` 文件夹里有文件时，登录过期后每条提示都 401」
- 修「登录时短暂服务器/网络错误后订阅计划未保存，导致默认模型变成 Sonnet」
- 修「`/usage` 统计 token 总量高 2~3 倍」→ 现在每个响应只计一次
- 修「`/usage` Stats 漏掉工作流 agent 和 transcript 超 100 MB 的会话开头」
- 修「`/feedback` 保存文件而非发送报告；无 API key 的 Console 登录下 VS Code 不显示会话调查」
- 修「`NODE_OPTIONS=--use-system-ca` 在 Mac 上连接失败」→ 现在保留内置证书，除非 `CLAUDE_CODE_CERT_STORE=system`
- 修「`/config` 推送通知开关跨设备互相覆盖、登录过期后不保存」
- 修「排队消息拿走了你在 IDE 里为下一条消息选中的行」
- 修「CLAUDE.md 经链接指向项目外文件时被静默忽略」
- 修「`--no-session-persistence` 或 `CLAUDE_CODE_SKIP_PROMPT_HISTORY` 正常退出后后台命令/监视输出留在临时目录」
- 修「全屏模式任务列表下方长提示末尾被截断」
- 修「桌面 Code tab 在你附加文件时 Claude 正在工作却要权限读取」
- 修「桌面 Code tab 对 Bash 的 `PostToolUse` 钩子导致 shell 编辑文件无 diff」
- 修「第三方提供商 token 过期后桌面 App 模型切换失败、auto 模式阻断命令」
- **Linux：修「Wayland 上装了 `wl-copy` 时，证书、Perl 代码等复制文本在其他 App 粘贴不上」**
- Remote Control：修「启动失败删掉返回会话的 worktree 与未推送提交」等
- Windows：修「Bash >30,000 字符、PowerShell >32,000 字符长命令被拒或无法启动」；修「2.1.348 回归：数百 worktree 仓库里 auto 模式 `EMFILE`」；修「相对 `Read` 拒绝规则下 Grep/Glob 报 `Refusing to search`」；修「回复短暂消失或延迟显示」

## 二、新增

| 项 | 说明 |
|---|---|
| **`sandbox.filesystem.ask`** | 沙箱命令无法打开、直到你在提示中允许的路径 |
| **Shift+Up/Down 设置 effort** | Apple Terminal 用 `Ctrl+X` 再按 `=`/`-`；仅云上最新模型，网关或关遥测的 Claude API 除外 |
| **全屏横向滚动**（鼠标） | 宽表格/代码块；`CLAUDE_CODE_HORIZONTAL_SCROLL=0` 改为折行；第三方提供商除外 |
| **iTerm2 3.7.9+ 全屏图片缩略图** | tmux 与第三方提供商除外 |
| **自动记忆 `MEMORY.md` 超限警告** | 超过 200 行或 25KB 时启动警告 + `/status` 行 |
| **终端/VS Code/桌面 App：向支持连接器发送本地文件** | 首次会询问；Team/Enterprise 需 owner 打开 File transfers；`-p` 不支持 |
| **保存连接器提供的文件** | 存到 `~/.claude/projects/connector-downloads` |
| **恢复会话时若它仍在桌面 App/其他终端打开，会提示** | 两者看不到对方的工作 |
| **改进 `/goal`** | 上限 8,000 字符（原 4,000）；达成后更早停止；说明是哪个限制结束了目标 |
| **改进 `/doctor prompt-audit`** | 检查已保存记忆，找出让 Claude 写作变差的规则 |
| **改进 `/claude-api` 技能** | 针对 Opus 5.6 / Sonnet 5.6 的迁移与提示指南；Linux/WSL/macOS 一行安装 `ant` CLI |
| **改进沙箱权限提示（全屏）** | 可点击选项，也可按键 |
| **改进子代理** | 拒绝其工具调用后更少另找办法；用量上限后恢复时被告知文件可能已变 |
| VSCode | 约 15 项修复/改进（系统通知、prompt caching 警告、权限提示数字键、侧栏未发送提示丢失、Rewind 等） |

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.355（原生二进制，**311.2 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `74c5538d…8eb2` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = 74c5538dddbdbacc701f55ada9b49f5b28790929678fcefe7e2e0c0331e48eb2
            size   = 326,361,776 bytes
```

> **下载方式**：从国内镜像下载（首次成功），再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,123 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.355-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.355-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.355 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 311MB（符号链接，但离线包不能删）
bash install-offline.sh --system-glibc   # 用目标机 glibc（需 ≥2.26）
bash install-offline.sh --force          # 覆盖已安装（会先备份）
bash install-offline.sh --no-path        # 不改 shell rc
```

## 四、配置模型端点

```bash
mkdir -p ~/.claude
cat > ~/.claude/settings.json <<'EOF'
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://内网网关地址:端口",
    "ANTHROPIC_AUTH_TOKEN": "你的密钥",
    "ANTHROPIC_MODEL": "模型名",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5"
  }
}
EOF
chmod 600 ~/.claude/settings.json      # 内含密钥，收紧权限
```

- **本版重要**：默认模型变成 **Opus 5.6 / Sonnet 5.6**。若你的网关或云平台还没有 5.6（例如 Claude apps gateway 默认只放行 5.5），**请显式设 `ANTHROPIC_DEFAULT_OPUS_MODEL` / `ANTHROPIC_DEFAULT_SONNET_MODEL` 固定到 5.5**，否则可能被拒或挂起。
- 网关需要短期令牌时可用 `customHeadersHelper`（2.1.341 起）。
- **网关拒收新增 beta 头（403）**：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`。
- 首次响应等待固定 5 分钟；要更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。
- **代理规则请写成匹配 `/v1/messages` 前缀**（2.1.352 起部分请求走 `/v1/messages/` 子路径）。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.355   # 二进制 311.2 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**318 MB**（含 5.9 MB 运行时）。

## 六、卸载

```bash
rm -rf ~/.local/share/claude ~/.local/bin/claude ~/.claude.json
# 想连模型配置一起清：rm -rf ~/.claude
# 再删掉 ~/.bashrc 里 "# >>> claude-code >>>" ~ "# <<< claude-code <<<" 之间的行
```

## 七、注意事项

1. `claude` 首次交互运行会尝试登录 Anthropic 官方账号；内网请改用 API Key + 自建 `BASE_URL`。
2. 随身运行时只解决 **glibc 版本**问题，不改变架构与内核要求（x86_64、**内核 ≥ 3.2**）。
3. 已自动写入 `DISABLE_AUTOUPDATER=1` 与 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`。
4. **升级**：`bash install-offline.sh --force`（先备份旧目录），`~/.claude/settings.json` 会沿用。
5. **本版是 AOT 构建**：注意**栈 ≥540 KB**、**`vm.overcommit_memory` ≠ 2**、**NFS 家目录会变慢**。
6. **本版默认模型变为 Opus/Sonnet 5.6**：升级后请确认你的网关/平台支持，必要时按第四节固定到 5.5。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.355-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.355-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.355-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
