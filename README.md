# 交付说明（先读我）

内网离线安装包：**Claude Code（仅本体）**，无 root、无网络、零系统库依赖。

> **本次版本：Claude Code `2.1.348` → `2.1.351`**（AOT 构建，**2.1.349 有 89 条实质改动**；2.1.350 / 2.1.351 仅 "Bug fixes and reliability improvements"）
> 部署前请先看第一节的兼容性要求，以及第二节的**破坏性变更**。

| 文件 | 说明 |
|---|---|
| `claude-offline-2.1.351-linux-x86_64.tar.gz` | 完整离线包（**157 MB**，解包后 312 MB） |
| `claude-offline-2.1.351-linux-x86_64.tar.gz.sha256` | 校验和 |
| `README.md` | 本文件（**含兼容性分析与完整更新说明**） |

```
sha256 = c7eb32049b34aa268133bd7c5f68244c1348ea53d1dc346f2f7c086cbb2a32a5
```

---

# 第一部分：兼容性与环境要求（部署前必读）

## 一、硬性要求（逐项实测）

| 项 | 要求 | 依据 / 实测 |
|---|---|---|
| 架构 | **x86-64** | ELF `Machine: x86-64` |
| **CPU 指令集** | **SSE4.1 及以上**（Pentyn/Nehalem，2008+）；**不需要 AVX/AVX2** | 反汇编采样 |
| **内核** | **≥ 3.2.0** | ELF ABI tag |
| glibc | 最高只需 `GLIBC_2.26`（随身运行时 2.31 足够） | `readelf -V` |
| libstdc++ | 二进制**不依赖** | `readelf -d` |
| **栈** | **`ulimit -s` ≥ 540 KB** | 512 → `RangeError`；540 → 通过（339~351 均复检） |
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

## 五、上线前自检

```bash
ulimit -s                                    # 需 ≥ 540
cat /proc/sys/vm/overcommit_memory            # 应为 0 或 1
uname -r                                      # 需 ≥ 3.2
grep -o 'sse4_1' /proc/cpuinfo | head -1      # 应输出 sse4_1

./claude-offline/runtime/ld-linux-x86-64.so.2 \
  --library-path ./claude-offline/runtime \
  ./claude-offline/claude-code/claude-2.1.351-linux-x64 --version
# 期望: 2.1.351 (Claude Code)
```

---

# 第二部分：更新说明（2.1.348 → 2.1.351，89 条）

> ⚠️ **版本结构**：**2.1.349 是实质版本**（以下全部条目）；**2.1.350 / 2.1.351 只有 "Bug fixes and reliability improvements"** 一行，无逐条说明。
> 本包直接取 **2.1.351**，包含 349→350→351 的全部修复。

## ⚠️ 行为变更（与本机环境最相关）

| # | 变更 |
|---|---|
| 1 | **沙箱会话（macOS/Linux）改为在空文件夹中运行 shell 启动文件**：只属于项目的 alias/函数不再加载，Claude Desktop 里的变量也不加载（**需在 settings 里设 `env`**） |
| 2 | **沙箱中，若 shell 每条命令都会读 `.zshenv` 这类启动文件，设置环境变量的 Bash 命令在沙箱外运行前会询问**（`claude -p` 里直接拒绝） |
| 3 | **沙箱网络提示变了**：访问未允许的站点现在**立即失败**，回合结束后弹卡片询问（`Ctrl+X O` 本会话允许、`Ctrl+X Y` 总是允许） |
| 4 | **Claude 的 `git status` / `diff` / `log` 改为先询问**（auto 模式除外）—— 只信任仓库内的文件夹；要信任顶层文件夹，或用 `--add-dir ~`（家目录是仓库时） |
| 5 | **同会话并发子代理上限 20 → 64**（内存 ≤4GB 时 32）；`CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 可改 |
| 6 | **带长 `sleep` 的命令改为运行而非被阻断**（各提供商一致）；到超时会转后台，或你发消息时转后台 |
| 7 | **`PostToolUse` 钩子对转后台的 `sleep` 命令只拿到很少/没有输出**；`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 可避免但会关掉所有后台任务 |
| 8 | **交互会话不再从项目的 `enabledPlugins` 加载未安装的插件**（当它的 `extraKnownMarketplaces` 已配置）；需 `claude plugin install` 或 `/reload-plugins` |
| 9 | **启动时不再下载你自己 `enabledPlugins` 里的插件**（若只有项目声明了市场或项目设了自定义环境变量）→ 需 `claude plugin install` |
| 10 | **沙箱路径末尾有空格**：`allowRead`/`allowWrite` 只匹配确切名字，请去掉多余空格 |
| 11 | Windows：Cygwin/MSYS2 的 git 时 auto 模式假定你有未提交改动（把 Git for Windows 放 PATH 前面可恢复检查） |
| 12 | **已移除** `/design-login`、`/design consent`、`/design revoke`（独立版 Claude Design 已关闭） |

## ⭐⭐ 修复（Linux / NFS / MCP / 压缩 / 网关）

| # | 修复 |
|---|---|
| 1 | **Linux：修「Claude Code 用光系统 file watches，导致开发服务器和其他程序报 "No space left on device"」** |
| 2 | **Linux：修「`pgrep -f X` 循环永不结束、`kill $(pgrep -f X)` 把 Claude Code 自己杀掉」**（`pgrep` 有 `--ignore-ancestors` 的系统） |
| 3 | **修「沙箱开着时，双引号 shell alias 里的 `$PWD` 展开成 `/`」**（现为空文件夹；要当前目录用单引号）—— 2.1.348 回归 |
| 4 | **修「超过 10,000 字符的 Bash 命令因引号 heredoc 里提到 deny/ask 规则里的命令而被拦/被问」** —— 2.1.347 回归 |
| 5 | **修「MCP 服务器在某个工具格式非法时丢失全部工具」**（Bedrock/Vertex/Foundry、API key、最新 MCP 协议） |
| 6 | **修「MCP 登录不请求服务器声明的 scope，导致服务器拒绝令牌」** |
| 7 | **修「沙箱的 Monitor 工具命令在 `sandbox.autoAllowBashIfSandboxed` 开着时总是被问」** → 现在遵循 Bash 的权限规则 |
| 8 | **修「Claude Code 被杀/崩溃在回复中途后，恢复的会话有时重复执行命令或编辑」** → 现在会告知 Claude 可能已执行过 |
| 9 | **修「关闭空闲压缩后，回来时长对话被摘要替换」** |
| 10 | **修「`claude -p` 与 SDK 会话在一个 `PreToolUse` 钩子延迟多个工具调用时丢失工具调用」** |
| 11 | **修「MCP 服务器的 `.mcpb`/`.dxt` 服务器在 manifest 缺 `args` 时启动失败」** |
| 12 | **修「没有 Opus 可用且 `deniedModels` 屏蔽了 Sonnet 时，Bedrock 与 Agent Platform 消息失败」** —— 2.1.348 回归 |
| 13 | **修「写下的 unicode 转义（如 `\u00e9`）在文件、编辑和命令中被转成字符」** |
| 14 | **修「auto 模式与计划模式在 `permissions.blockReadsOutsideWorkingDirectories` 开着时询问普通 shell 命令」** → 分类器决定；`Read` 仍拒绝工作目录外的文件 |
| 15 | **改进「auto 模式（直连 Anthropic 时）在子代理结束后也会就子代理里被拦截的命令问你一次」** |
| 16 | **改进「云 / `-p` / Agent SDK 会话：后台命令到 2 小时上限时，Claude 可以继续等待长任务或恢复它」** |
| 17 | **改进「因内存低被停的后台命令：Claude 可以重新启动它继续等待或恢复任务」** |
| 18 | **修「子代理无法停止自己启动的后台代理」**；修「子代理把同时抓取的网页事实混淆」 |
| 19 | **修「子代理的很大起始提示被自动压缩丢失」**；修「`/login` 到别的账号把 400K 自动压缩窗口重置成 1M」 |
| 20 | **修「`Ctrl+C` 在空闲提示处永久停止后台代理」** → 现在可让 Claude 恢复（含 `claude --resume` 之后） |
| 21 | **修「`--fork-session` 副本操作原会话的 `/goal`」** → 目标留在原会话，副本可另设 |
| 22 | **修「`context: fork` 的技能有时返回 "Skill execution completed" 而非最后文本」（`-p`/SDK/VS Code/桌面/云）** |
| 23 | **修「`permissions.additionalDirectories` 里受信任文件夹的技能与代理不加载」**（`.claude/settings.local.json`） |
| 24 | **修「`claude -p --resume` 执行被钩子延迟的工具调用，却给 Claude 错误而不是结果」** |
| 25 | **修「`/web-setup` 上传会过期的 GitHub CLI 令牌」** → 现在打开网页连 GitHub |
| 26 | **修「`/code-review` 不提示拼错的 flag（如 `--fixx`）」** → 现在会点名并列出有效值 |
| 27 | **修「`claude plugin test` 丢失长报告末尾，可能隐藏总数或把通过显示成失败」** |
| 28 | **修「插件清单里 `hooks` 是文件路径或数组时不警告」**（这类写法永远不加载） |
| 29 | **修「Team/Enterprise 成员欠费、计划结束或无 Claude Code 席位时被告知"组织已禁用"」** |

## 一、新增

| 项 | 说明 |
|---|---|
| **订阅 MCP 服务器事件**（Pro/Max/Ultra 的 opt-in beta） | 见官方 MCP 文档 |
| **Claude Platform 内置插件** | 在交互式终端会话里边开发边查 Claude API 文档（Pro/Max/Ultra），可在 `/plugin` 关掉 |
| **MCP 服务器/连接器在工具调用中要求认证时的登录提示** | |
| **`CLAUDE_CODE_WEB_SEARCH_MODEL`** | 选择运行 web 搜索并汇总结果的模型 |

## 二、其他修复与改进（摘要）

- 修「缺行」（非全屏时重试回复、或 `Ctrl+O`/`/status` 面板打开时到达）
- 修「rewind 菜单打开时输入的文字丢失或移动选中项」→ 现在关闭菜单并进提示框
- 修「粘贴到 Claude 问题回答里的多行显示成一行并在中间出现 `�`」
- 修「MCP 服务器在后台重载时，IDE 打开的文件/选中行从提示里消失」
- 修「Claude 有时把排队请求应用到你在它之后于 IDE 打开的文件」
- 修「粘贴以引号行结尾的邮件后忽略紧随其后的请求」（桌面/VS Code）
- 修「子代理启动的代理被停后无法恢复」等
- 修「云会话重启后后台代理保持停止（若你之前跟 Claude 说过话）」；嵌套代理与 fork 技能从头开始
- 修「`-p`/SDK 里 `PreToolUse` 延迟多个工具调用时只保留第一个」
- 修「MCP 表单在登录/重连后被取消」「HTTP 工具调用在表单打开时 60 秒超时」
- 修「OpenTelemetry：`api_request` 事件缺失（停止/重试、计费的 auto 模式检查、后台请求、启动检查）；`cost_usd` 含之前重试 → 现在每次尝试单独事件，需累加；`llm_request` span 缺重试/失败/停止的 token」
- 修「Claude Desktop 部分会话发送遥测时缺 `OTEL_RESOURCE_ATTRIBUTES`」
- macOS：修「2.1.347 回归：管理 Mac 上关于 `rm` 的重复权限对话框」；修「合盖的 MacBook 每次短暂唤醒重复发同一长请求，把用量耗光并让回合失败」
- Remote Control：修「从 web/移动端在你工作时发的斜杠命令被当纯文本，而不是在回合结束后执行」
- Windows：改进「电脑重启后 Claude Code 启动速度（x64）」
- VSCode：约 15 项修复与改进（`claudeCode.transcriptWidth` 的 `full` 选项、`CLAUDE_CONFIG_DIR` 提示、粘贴后点击丢失文本、侧栏聊天空白等）

---

# 第三部分：安装与验证

## 一、装了什么

| 组件 | 版本 | 来源与校验 |
|---|---|---|
| **Claude Code** | 2.1.351（原生二进制，**302.2 MB**，AOT 预编译） | 官方 CDN 产物，sha256 `cfd667c3…0850` **与官方 manifest 完全一致** |
| **随身运行时** | glibc 2.31 + libstdc++ 10.2.1 + libgcc_s（5.9 MB） | Debian 11 同源三件套 |

```
Claude Code sha256 = cfd667c3c11e5d8678bc2230a69553bd3941332fb163b201dca7187584440850
            size   = 316,924,672 bytes
```

> **下载方式**：从国内镜像下载（首次成功），再**按官方 manifest 逐字节校验通过**，并随包附带官方 `manifest.json`（2,101 B）。

## 二、安装（3 步）

```bash
# 1) 校验
sha256sum -c claude-offline-2.1.351-linux-x86_64.tar.gz.sha256

# 2) 解包（顶层单目录 claude-offline/）
tar -xzf claude-offline-2.1.351-linux-x86_64.tar.gz
cd claude-offline

# 3) 安装
bash install-offline.sh
```

```bash
source ~/.bashrc
claude --version      # 期望：2.1.351 (Claude Code)
```

## 三、常用参数

```bash
bash install-offline.sh --link           # 省 302MB（符号链接，但离线包不能删）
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
    "ANTHROPIC_MODEL": "模型名"
  }
}
EOF
chmod 600 ~/.claude/settings.json      # 内含密钥，收紧权限
```

- 网关需要短期令牌时可用 `customHeadersHelper`（2.1.341 起）。
- **网关拒收新增 beta 头（403）**：`"CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS": "1"`。
- 首次响应等待固定 5 分钟；要更久提高 `"CLAUDE_STREAM_IDLE_TIMEOUT_MS"`。
- 自定义模型名默认按 1M 上下文估算；想回 200K 加 `"CLAUDE_CODE_DISABLE_1M_CONTEXT": "1"`。
- 网关输出上限较小：加 `"CLAUDE_CODE_MAX_OUTPUT_TOKENS": "<数值>"`。
- 代理会截断压缩响应时：加 `"CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION": "1"`。
- 网关改写 API 错误导致卡住时：加 `"CLAUDE_CODE_DISABLE_REPLAYED_THINKING_PROBE": "1"`。
- **2.1.345 起 `sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱 Bash**，无人值守需用显式规则。
- **本版起沙箱会话在空文件夹里跑 shell 启动文件** → 需要变量的请在 settings 里设 `"env"`。

> **离线安装 ≠ 离线调用模型**。

## 五、安装位置（全部在 $HOME 下）

```
~/.local/share/claude/versions/2.1.351   # 二进制 302.2 MB
~/.local/share/claude/runtime/           # 随身运行时（5.9 MB）
~/.local/bin/claude                      # 启动器（#!/bin/sh）
~/.claude.json                           # installMethod=native, autoUpdates=false
~/.claude/settings.json                  # 模型端点与 Key（需自行创建）
```

安装后实测占用：**309 MB**（含 5.9 MB 运行时）。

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
6. **本版起沙箱的 shell 启动文件在空目录跑**，且**`git status`/`diff`/`log` 改为先询问**（auto 模式除外）。

## 八、分批传输

```bash
# 发送端
split -b 90M -d claude-offline-2.1.351-linux-x86_64.tar.gz cc.part.
# 接收端
cat cc.part.* > claude-offline-2.1.351-linux-x86_64.tar.gz
sha256sum -c claude-offline-2.1.351-linux-x86_64.tar.gz.sha256
```

---

**详细文档**（依赖审计表、逐项验证记录、常见问题、重建步骤）在归档内 `claude-offline/README.md`。
